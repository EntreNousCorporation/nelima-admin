<script setup lang="ts">
import { PLAN_LABELS, PLAN_TONES, type SubscriptionPlan } from '~/composables/useSubscriptions';
import { fm } from '~/composables/useMoney';

type Establishment = {
    id: string;
    name: string;
    webSite?: string;
    city?: string;
    active?: boolean;
    /** Logo déposé par l'école, s'il y en a un. */
    logo?: string | null;
    /** Antennes rattachées. L'établissement principal compte pour un site, elles s'y ajoutent. */
    subsidiaries?: unknown[];
};

/** Agrégats servis par la console : effectif, encaissements du mois, impayés. */
type SchoolRow = {
    subscriptionPlan?: SubscriptionPlan;
    subscribedAt?: string;
    subscriptionAmount?: number;
    id: string;
    studentCount: number;
    collectedThisMonth: number;
    commissionThisMonth: number;
    overdueAmount: number;
    overdueCount: number;
    expectedThisMonth: number;
    collectedPreviousMonth: number;
};

const api = useApi();
const subscriptions = useSubscriptions();

const stats = ref<Record<string, SchoolRow>>({});
const plans = ref<{ plan: SubscriptionPlan; label: string; price: number; maxStudents: number | null }[]>([]);

/** Progression de configuration de chaque école, pour la colonne de la liste. */
const setupProgress = ref<Record<string, { progress: number; done: number; total: number }>>({});

function statOf(id: string) {
    return stats.value[id] ?? {
        id, studentCount: 0, collectedThisMonth: 0, commissionThisMonth: 0,
        overdueAmount: 0, overdueCount: 0, expectedThisMonth: 0, collectedPreviousMonth: 0,
    };
}

/**
 * Recouvrement de l'école : encaissé du mois rapporté à ce que l'échéancier prévoyait.
 *
 * <p>Nul quand rien n'était attendu — une école sans échéance ce mois n'est ni bonne ni mauvaise
 * élève, et lui donner 100 % la ferait passer devant celles qui recouvrent vraiment.
 */
function recoveryOf(id: string) {
    const expected = Number(statOf(id).expectedThisMonth ?? 0);
    if (!expected) return null;
    return (Number(statOf(id).collectedThisMonth ?? 0) / expected) * 100;
}
/** Un établissement principal est un site ; ses antennes s'y ajoutent. */
function sites(row: Establishment) {
    return 1 + (row.subsidiaries?.length ?? 0);
}

function sitesLabel(row: Establishment) {
    const count = sites(row);
    return `${count} site${count > 1 ? 's' : ''}`;
}

/**
 * Ligne d'identité sous le nom : ville, sites, ancienneté du client.
 *
 * <p>Ce que porte la maquette, dans cet ordre. La ville tombe quand elle n'est pas renseignée
 * plutôt que d'afficher un tiret : une école sans ville n'a pas un défaut à signaler.
 *
 * <p>L'ancienneté s'écrit au mois et non au jour : sur un contrat annuel, savoir qu'une école est
 * cliente depuis septembre 2022 suffit — le quantième n'apprend rien et allonge la ligne.
 */
function rowSub(row: Establishment) {
    const parts = [row.city, sitesLabel(row)].filter(Boolean);
    const since = statOf(row.id).subscribedAt;
    parts.push(since ? `client depuis ${month(since)}` : 'sans abonnement');
    return parts.join(' · ');
}

function month(iso: string) {
    return new Date(iso).toLocaleDateString('fr-FR', { month: 'short', year: 'numeric' });
}

const rows = ref<Establishment[]>([]);
const allInvoices = ref<{ establishmentId: string; status: string }[]>([]);
const loading = ref(true);
const error = ref('');
const keyword = ref('');

const showForm = ref(false);
const saving = ref(false);
const formError = ref('');
const created = ref('');

const form = reactive({
    firstName: '',
    lastName: '',
    userEmail: '',
    name: '',
    city: '',
    webSite: '',
    contactEmail: '',
});

const complete = computed(() => Boolean(form.firstName && form.lastName && form.userEmail
    && form.name && form.city && form.contactEmail));

/**
 * Filtres du tableau.
 *
 * <p>La maquette proposait « en essai » et « suspendues » : ni l'un ni l'autre n'existe — aucune
 * période d'essai n'a été actée, et rien ne permet de suspendre un établissement. Restent les
 * états qui appellent une action : une école sans contrat, une école qui accumule des impayés,
 * une école qui décroche sur son recouvrement.
 */
const state = ref<'all' | 'noplan' | 'late' | 'overdue' | 'watch'>('all');
const planFilter = ref<SubscriptionPlan | 'all'>('all');

const filtered = computed(() => {
    const q = keyword.value.trim().toLowerCase();
    return rows.value.filter((row) => {
        const stat = statOf(row.id);
        if (planFilter.value !== 'all' && stat.subscriptionPlan !== planFilter.value) return false;
        if (state.value === 'noplan' && stat.subscriptionPlan) return false;
        if (state.value === 'late' && !lateSchools.value.has(row.id)) return false;
        if (state.value === 'overdue' && !(Number(stat.overdueAmount ?? 0) > 0)) return false;
        if (state.value === 'watch') {
            const rate = recoveryOf(row.id);
            if (rate === null || rate >= 70) return false;
        }
        return !q || row.name.toLowerCase().includes(q);
    });
});

/**
 * Écoles en défaut sur leur abonnement.
 *
 * <p>« En retard » se déduit côté serveur de l'échéance et du règlement : la console n'a qu'à
 * relever les factures qui portent ce statut, sans le recalculer et risquer de diverger.
 */
const lateSchools = computed(() => new Set(allInvoices.value
    .filter((invoice) => invoice.status === 'LATE')
    .map((invoice) => invoice.establishmentId)));

/** Valeur annuelle du portefeuille affiché : c'est ce que le pied de tableau totalise. */
const shownValue = computed(() => filtered.value
    .reduce((total, row) => total + Number(statOf(row.id).subscriptionAmount ?? 0), 0));

async function load() {
    loading.value = true;
    error.value = '';
    try {
        const [result, platform, grid, invoices, setup] = await Promise.all([
            api<{ content: Establishment[] }>('/establishments', { query: { size: 100 } }),
            api<{ schools: SchoolRow[] }>('/dashboard/platform'),
            subscriptions.plans(),
            // Le filtre « en défaut » en dépend, la liste doit rester lisible sans.
            subscriptions.invoices().catch(() => []),
            // La colonne Configuration complète la liste ; son échec ne doit pas la vider.
            api<{ establishmentId: string; progress: number; done: number; total: number }[]>(
                '/admin/establishments/setup').catch(() => []),
        ]);
        rows.value = result.content ?? [];
        stats.value = Object.fromEntries((platform.schools ?? []).map((row) => [row.id, row]));
        plans.value = grid;
        allInvoices.value = invoices;
        setupProgress.value = Object.fromEntries(setup.map(({ establishmentId, ...rest }) => [establishmentId, rest]));
    } catch {
        error.value = "La liste des établissements n'a pas pu être chargée.";
    } finally {
        loading.value = false;
    }
}

async function submit() {
    formError.value = '';
    created.value = '';
    saving.value = true;
    try {
        // Un seul appel crée l'établissement et son utilisateur racine, et déclenche l'email
        // de bienvenue avec le lien de définition du mot de passe.
        await api('/establishments', {
            method: 'POST',
            body: {
                firstName: form.firstName,
                lastName: form.lastName,
                contacts: [{ value: form.userEmail, type: 'EMAIL', isPrimary: true }],
                establishment: {
                    name: form.name,
                    city: form.city || undefined,
                    webSite: form.webSite || undefined,
                    // Un partenaire créé ici est un établissement principal. Les antennes d'un
                    // même réseau se créeront rattachées à lui par `parent`. La liste filtre par
                    // défaut sur les principaux : un partenaire marqué non principal
                    // n'apparaîtrait nulle part.
                    isPrimary: true,
                    contacts: [{ value: form.contactEmail, type: 'EMAIL', isPrimary: true }],
                },
            },
        });
        created.value = `${form.name} créé. Un email de bienvenue a été envoyé à ${form.userEmail}.`;
        Object.assign(form, {
            firstName: '', lastName: '', userEmail: '', name: '', city: '', webSite: '', contactEmail: '',
        });
        showForm.value = false;
        await load();
    } catch (e: any) {
        formError.value = e?.response?.status === 409
            ? 'Un établissement porte déjà ce nom, ou cet email est déjà utilisé.'
            : "L'établissement n'a pas pu être créé.";
    } finally {
        saving.value = false;
    }
}

/** La fiche d'une école est une page à part entière : son adresse se partage entre administrateurs. */
function openSchool(row: Establishment) {
    return navigateTo(`/app/etablissements/${row.id}`);
}

/**
 * Anciens liens `?ecole=<id>`, du temps où la fiche s'ouvrait en tiroir : ils mènent à la page.
 */
const route = useRoute();

onMounted(async () => {
    const wanted = String(route.query.ecole ?? '');
    if (wanted) {
        await navigateTo(`/app/etablissements/${wanted}`, { replace: true });
        return;
    }
    await load();
});
</script>

<template>
    <div>
        <PageHead
            title="Écoles clientes"
            :sub="`${rows.length} établissement${rows.length > 1 ? 's' : ''} · ${fm(
                Object.values(stats).reduce((sum, row) => sum + Number(row.studentCount ?? 0), 0),
            )} élèves gérés`"
        >
            <template #actions>
                <button class="btn-primary" @click="showForm = !showForm">
                    <BoIcon :name="showForm ? 'close' : 'plus'" :size="16" />
                    {{ showForm ? 'Annuler' : 'Ajouter une école' }}
                </button>
            </template>
        </PageHead>

        <p v-if="created" class="alert-success mb-3.5">{{ created }}</p>

        <UiCard
            v-if="showForm" class="mb-3.5"
            title="Nouvel établissement partenaire"
            sub="L'établissement et son compte de direction sont créés ensemble"
        >
            <form @submit.prevent="submit">
                <p class="sec">Établissement</p>
                <div class="grid gap-3.5 sm:grid-cols-2">
                    <div>
                        <label class="field-label" for="name">Nom</label>
                        <input
                            id="name" v-model="form.name" type="text" required
                            placeholder="Groupe Scolaire…" class="input"
                        />
                    </div>
                    <div>
                        <label class="field-label field-label--required" for="newCity">Ville</label>
                        <CitySelect id="newCity" v-model="form.city" required />
                    </div>
                    <div>
                        <label class="field-label" for="contactEmail">Email de contact</label>
                        <input id="contactEmail" v-model="form.contactEmail" type="email" required class="input" />
                    </div>
                    <div>
                        <label class="field-label" for="webSite">Site web (facultatif)</label>
                        <input id="webSite" v-model="form.webSite" type="url" placeholder="https://…" class="input" />
                    </div>
                </div>

                <p class="sec mt-5">Compte de direction</p>
                <div class="grid gap-3.5 sm:grid-cols-3">
                    <div>
                        <label class="field-label" for="firstName">Prénom</label>
                        <input id="firstName" v-model="form.firstName" type="text" required class="input" />
                    </div>
                    <div>
                        <label class="field-label" for="lastName">Nom</label>
                        <input id="lastName" v-model="form.lastName" type="text" required class="input" />
                    </div>
                    <div>
                        <label class="field-label" for="userEmail">Email de connexion</label>
                        <input id="userEmail" v-model="form.userEmail" type="email" required class="input" />
                    </div>
                </div>

                <!-- Le mot de passe n'est jamais saisi ici : le compte le définit lui-même depuis
                     le lien reçu par email. -->
                <p class="text-[12px] mt-3" style="color: var(--text-faint)">
                    Un email de bienvenue part à l'adresse de connexion, avec le lien de définition
                    du mot de passe. La direction se connecte ensuite sur le portail établissement.
                </p>

                <p v-if="formError" class="alert-danger mt-4" role="alert">{{ formError }}</p>

                <button type="submit" :disabled="saving || !complete" class="btn-primary mt-4">
                    {{ saving ? 'Création…' : 'Créer le partenaire' }}
                </button>
            </form>
        </UiCard>

        <p v-if="error" class="alert-danger mb-3.5" role="alert">{{ error }}</p>

        <UiCard :pad="false">
            <div class="tbar">
                <label class="inp" style="flex: 0 1 280px">
                    <BoIcon name="search" :size="16" />
                    <input
                        v-model="keyword" type="search" class="w-full"
                        placeholder="Rechercher une école…" aria-label="Rechercher une école"
                    />
                </label>
                <button class="chip" :aria-pressed="state === 'all'" @click="state = 'all'">
                    Toutes
                </button>
                <button class="chip" :aria-pressed="state === 'noplan'" @click="state = 'noplan'">
                    Sans formule
                </button>
                <button class="chip" :aria-pressed="state === 'late'" @click="state = 'late'">
                    En défaut
                </button>
                <button class="chip" :aria-pressed="state === 'overdue'" @click="state = 'overdue'">
                    Avec impayés
                </button>
                <button class="chip" :aria-pressed="state === 'watch'" @click="state = 'watch'">
                    À surveiller
                </button>
                <div class="flex-1" />
                <select v-model="planFilter" class="select" style="flex: 0 0 auto; width: auto"
                        aria-label="Filtrer par formule">
                    <option value="all">Toutes les formules</option>
                    <option v-for="plan in plans" :key="plan.plan" :value="plan.plan">
                        {{ plan.label }}
                    </option>
                </select>
            </div>

            <div class="table-wrap" style="border: 0; box-shadow: none; border-radius: 0">
                <table class="table">
                    <thead>
                        <tr>
                            <th>Établissement</th>
                            <th>Formule</th>
                            <th class="r">Élèves</th>
                            <th>Configuration</th>
                            <th class="r">Abonnement</th>
                            <th class="r">Scolarités du mois</th>
                            <th class="r">Recouvrement</th>
                            <th class="r">Impayés</th>
                            <th>État</th>
                            <th></th>
                        </tr>
                    </thead>
                    <tbody>
                        <TableSkeleton v-if="loading" :columns="10" />
                        <tr v-for="row in filtered" v-else :key="row.id" class="cl" @click="openSchool(row)">
                            <td>
                                <div class="flex items-center gap-2.5">
                                    <AvatarBadge :name="row.name" :src="row.logo" :size="30" />
                                    <div class="nm min-w-0">
                                        <b>{{ row.name }}</b>
                                        <span>{{ rowSub(row) }}</span>
                                    </div>
                                </div>
                            </td>
                            <td>
                                <span
                                    v-if="statOf(row.id).subscriptionPlan" class="tag"
                                    :style="{ color: PLAN_TONES[statOf(row.id).subscriptionPlan] }"
                                >{{ PLAN_LABELS[statOf(row.id).subscriptionPlan!] }}</span>
                                <!-- Sans formule, l'école ne peut pas être facturée : le dire ici
                                     évite de chercher pourquoi elle n'apparaît jamais à facturer. -->
                                <span v-else class="text-[12px]" style="color: var(--warning)">
                                    à définir
                                </span>
                            </td>
                            <td class="num">{{ statOf(row.id).studentCount }}</td>
                            <td>
                                <div
                                    v-if="setupProgress[row.id]" class="flex items-center gap-2.5"
                                    :title="`${setupProgress[row.id].done} étape(s) sur ${setupProgress[row.id].total}`"
                                >
                                    <div class="h-1.5 w-14 rounded-full overflow-hidden"
                                         style="background: var(--surface-sunken)">
                                        <div
                                            class="h-full rounded-full"
                                            :style="{ width: `${setupProgress[row.id].progress}%`,
                                                      background: setupProgress[row.id].progress === 100
                                                          ? 'var(--success-solid)' : 'var(--brand-600)' }"
                                        />
                                    </div>
                                    <b class="nu text-[12px]" style="color: var(--text-muted)">
                                        {{ setupProgress[row.id].progress }} %
                                    </b>
                                </div>
                                <span v-else class="text-[12px]" style="color: var(--text-faint)">—</span>
                            </td>
                            <td class="num">
                                {{ statOf(row.id).subscriptionAmount
                                    ? `${fm(statOf(row.id).subscriptionAmount)} F` : '—' }}
                            </td>
                            <td class="num">{{ fm(statOf(row.id).collectedThisMonth) }} F</td>
                            <td class="r">
                                <div v-if="recoveryOf(row.id) !== null"
                                     class="flex items-center gap-2.5 justify-end">
                                    <div class="h-1.5 w-14 rounded-full overflow-hidden"
                                         style="background: var(--surface-sunken)">
                                        <div
                                            class="h-full rounded-full"
                                            :style="{ width: `${Math.min(100, recoveryOf(row.id)!)}%`,
                                                      background: recoveryOf(row.id)! < 70
                                                          ? 'var(--warning-solid)' : 'var(--success-solid)' }"
                                        />
                                    </div>
                                    <b class="nu text-[12px]"
                                       :style="{ color: recoveryOf(row.id)! < 70
                                           ? 'var(--warning)' : 'var(--text-muted)' }">
                                        {{ recoveryOf(row.id)!.toFixed(0) }} %
                                    </b>
                                </div>
                                <span v-else class="text-[12px]" style="color: var(--text-faint)">—</span>
                            </td>
                            <td
                                class="num"
                                :style="Number(statOf(row.id).overdueAmount) > 0
                                    ? 'color: var(--danger)' : 'color: var(--text-faint)'"
                            >
                                {{ Number(statOf(row.id).overdueAmount) > 0
                                    ? `${fm(statOf(row.id).overdueAmount)} F` : '—' }}
                            </td>
                            <td>
                                <UiPill :tone="row.active === false ? 'mute' : 'ok'">
                                    {{ row.active === false ? 'Désactivée' : 'Active' }}
                                </UiPill>
                            </td>
                            <td class="text-right">
                                <BoIcon name="chevron-right" :size="16" style="color: var(--text-faint)" />
                            </td>
                        </tr>
                    </tbody>
                </table>
            </div>

            <EmptyState
                v-if="!loading && !filtered.length && (keyword || state !== 'all' || planFilter !== 'all')"
                title="Aucune école"
                text="Modifiez les filtres pour retrouver un établissement."
            />
            <EmptyState
                v-else-if="!loading && !filtered.length"
                title="Aucun établissement partenaire"
                text="Créez le premier : son compte de direction est généré et invité par email dans la foulée."
            />

            <template #footer>
                <span class="text-[12px]" style="color: var(--text-faint)">
                    <b class="nu" style="color: var(--navy)">{{ filtered.length }}</b>
                    établissement{{ filtered.length > 1 ? 's' : '' }} affiché{{ filtered.length > 1 ? 's' : '' }}
                </span>
                <span class="text-[12px]" style="color: var(--text-faint)">
                    Valeur annuelle
                    <b class="nu" style="color: var(--navy)">{{ fm(shownValue) }} FCFA</b>
                </span>
            </template>
        </UiCard>
    </div>
</template>
