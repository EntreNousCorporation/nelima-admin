<script setup lang="ts">
import {
    PLAN_LABELS, PLAN_TONES, invoiceStatusLabel, invoiceStatusTone,
    type InvoiceStatus, type SubscriptionPlan,
} from '~/composables/useSubscriptions';
import { fm, fmc } from '~/composables/useMoney';

/**
 * Page d'une école cliente : tout ce que la console sait d'elle, sur une page à part entière.
 *
 * <p>Elle remplace la fiche en tiroir, trop étroite pour ce qu'on vient y chercher : qui dirige,
 * qui a accès au portail, qui compose le personnel, où en est la configuration, comment les
 * classes se remplissent. Les onglets séparent ces lectures ; l'onglet ouvert vit dans l'adresse,
 * pour qu'un lien partagé ouvre la même vue.
 */

type Contact = { id?: string; type: string; value: string; isPrimary?: boolean };

type EstablishmentDetail = {
    id: string;
    name: string;
    shortName?: string;
    accreditationNumber?: string;
    webSite?: string;
    city?: string;
    logo?: string | null;
    active?: boolean;
    /** L'`id` du contact est indispensable : c'est par lui que le PUT met à jour l'existant au lieu
     *  d'en créer un doublon (contrainte d'unicité applicative sur le contact). */
    contacts?: Contact[];
    principal?: { id?: string; firstName?: string; lastName?: string };
};

/** Agrégats servis par la console : effectif, encaissements du mois, impayés. */
type SchoolRow = {
    id: string;
    subscriptionPlan?: SubscriptionPlan;
    subscribedAt?: string;
    subscriptionAmount?: number;
    studentCount: number;
    collectedThisMonth: number;
    commissionThisMonth: number;
    overdueAmount: number;
    overdueCount: number;
    expectedThisMonth: number;
    collectedPreviousMonth: number;
};

interface SetupStep { key: string; label: string; hint: string; detail: string | null; done: boolean; count: number }
interface EstablishmentSetup {
    progress: number; done: number; total: number; academicYear: string | null;
    steps: SetupStep[]; modules: SetupStep[];
}

interface Account {
    id: string; firstName?: string; lastName?: string; email?: string; phone?: string; role?: string;
    principal: boolean; activated: boolean; lastLogin?: string; enabled: boolean; locked: boolean; groupWide: boolean;
}
interface StaffMember {
    id: string; firstName: string; lastName: string; role: string; jobTitle?: string; phone?: string;
    email?: string; contractType?: string; hiredAt?: string; active: boolean; portalAccess: boolean;
    mainTeacherOf: string[];
}
interface SchoolClass { id: string; name: string; capacity?: number; room?: string; mainTeacher?: string; students: number }
interface Level { code?: string; label: string; cycle?: string; students: number; classes: SchoolClass[] }
interface Overview { accounts: Account[]; staff: StaffMember[]; levels: Level[]; studentsWithoutClass: number }

type Invoice = { number: string; amount: number; periodStart: string; status: string };
type Plan = { plan: SubscriptionPlan; label: string; price: number; maxStudents: number | null };

const route = useRoute();
const router = useRouter();
const api = useApi();
const subscriptions = useSubscriptions();

const id = computed(() => String(route.params.id));

const detail = ref<EstablishmentDetail | null>(null);
const sites = ref(1);
const stat = ref<SchoolRow | null>(null);
const plans = ref<Plan[]>([]);
const invoices = ref<Invoice[]>([]);
const setup = ref<EstablishmentSetup | null>(null);
const overview = ref<Overview | null>(null);

const loading = ref(true);
const notFound = ref(false);
/** Chaque bloc se charge à part : l'échec de l'un se dit à sa place, sans vider la page. */
const failed = reactive({ setup: false, overview: false, invoices: false });
const error = ref('');
const notice = ref('');

/* ---------------- Onglets ---------------- */

const TABS = [
    { key: 'apercu', label: 'Aperçu' },
    { key: 'personnes', label: 'Personnes' },
    { key: 'classes', label: 'Classes' },
    { key: 'abonnement', label: 'Abonnement' },
    { key: 'informations', label: 'Informations' },
] as const;
type Tab = typeof TABS[number]['key'];

const tab = computed<Tab>(() => {
    const wanted = String(route.query.onglet ?? '');
    return (TABS.find((entry) => entry.key === wanted)?.key ?? 'apercu') as Tab;
});

function go(next: Tab) {
    router.replace({ query: { ...route.query, onglet: next === 'apercu' ? undefined : next } });
}

/* ---------------- Chargement ---------------- */

async function load() {
    loading.value = true;
    notFound.value = false;
    failed.setup = false;
    failed.overview = false;
    failed.invoices = false;
    const schoolId = id.value;

    const [one, list, platform, grid, bills, progress, composition] = await Promise.allSettled([
        api<EstablishmentDetail>(`/establishments/${schoolId}`),
        api<{ content: { id: string; subsidiaries?: unknown[] }[] }>('/establishments', { query: { size: 100 } }),
        api<{ schools: SchoolRow[] }>('/dashboard/platform'),
        subscriptions.plans(),
        subscriptions.invoicesOf(schoolId),
        api<EstablishmentSetup>(`/admin/establishments/${schoolId}/setup`),
        api<Overview>(`/admin/establishments/${schoolId}/overview`),
    ]);
    // L'adresse a pu changer pendant le chargement : on n'affiche pas une autre école.
    if (schoolId !== id.value) return;

    if (one.status === 'rejected') {
        notFound.value = true;
        loading.value = false;
        return;
    }
    detail.value = one.value;
    if (list.status === 'fulfilled') {
        const row = list.value.content?.find((entry) => entry.id === schoolId);
        sites.value = 1 + (row?.subsidiaries?.length ?? 0);
    }
    stat.value = platform.status === 'fulfilled'
        ? platform.value.schools?.find((row) => row.id === schoolId) ?? null : null;
    plans.value = grid.status === 'fulfilled' ? grid.value : [];
    if (bills.status === 'fulfilled') invoices.value = bills.value;
    else failed.invoices = true;
    if (progress.status === 'fulfilled') setup.value = progress.value;
    else failed.setup = true;
    if (composition.status === 'fulfilled') overview.value = composition.value;
    else failed.overview = true;

    resetDrafts();
    loading.value = false;
}

watch(id, load);
onMounted(load);

/* ---------------- Lectures dérivées ---------------- */

function primaryContact(type: 'EMAIL' | 'PHONE_NUMBER') {
    const contacts = detail.value?.contacts ?? [];
    return contacts.find((contact) => contact.type === type && contact.isPrimary)
        ?? contacts.find((contact) => contact.type === type);
}
const contactEmail = computed(() => primaryContact('EMAIL')?.value);
const contactPhone = computed(() => primaryContact('PHONE_NUMBER')?.value);

const currentPlan = computed(() => plans.value.find((entry) => entry.plan === stat.value?.subscriptionPlan) ?? null);
const lastInvoice = computed(() => invoices.value[0] ?? null);
const studentCount = computed(() => Number(stat.value?.studentCount ?? 0));

const principalAccount = computed(() => overview.value?.accounts.find((account) => account.principal) ?? null);
const otherAccounts = computed(() => overview.value?.accounts.filter((account) => !account.principal) ?? []);
const activeStaff = computed(() => overview.value?.staff.filter((member) => member.active) ?? []);
const classCount = computed(() => overview.value?.levels.reduce((total, level) => total + level.classes.length, 0) ?? 0);

const usedModules = computed(() => setup.value?.modules.filter((module) => module.done) ?? []);
const unusedModules = computed(() => setup.value?.modules.filter((module) => !module.done) ?? []);

/** Recouvrement du mois : nul quand rien n'était attendu, une école sans échéance n'a pas de note. */
const recovery = computed(() => {
    const expected = Number(stat.value?.expectedThisMonth ?? 0);
    if (!expected) return null;
    return (Number(stat.value?.collectedThisMonth ?? 0) / expected) * 100;
});

/** Tendance d'un mois sur l'autre ; muette quand le mois précédent est à zéro ou l'écart nul. */
const collectedTrend = computed(() => {
    const before = Number(stat.value?.collectedPreviousMonth ?? 0);
    if (!before) return null;
    const delta = Math.round(((Number(stat.value?.collectedThisMonth ?? 0) - before) / before) * 1000) / 10;
    return delta === 0 ? null : delta;
});

/** Consommation du palier souscrit ; Enterprise n'a pas de plafond, donc pas de barre. */
const palier = computed(() => {
    const cap = currentPlan.value?.maxStudents;
    if (!cap) return null;
    return { cap, used: (studentCount.value / cap) * 100 };
});

/**
 * Prochaine facture : tant que la période ouverte n'a pas la sienne, c'est elle, « à émettre ».
 * Les périodes courent de douze mois à compter de la souscription.
 */
const nextInvoice = computed(() => {
    const since = stat.value?.subscribedAt;
    if (!since || !currentPlan.value) return '—';
    const start = new Date(since);
    const today = new Date();
    while (new Date(start.getFullYear() + 1, start.getMonth(), start.getDate()) <= today) {
        start.setFullYear(start.getFullYear() + 1);
    }
    const periodStart = start.toISOString().slice(0, 10);
    if (!invoices.value.some((invoice) => invoice.periodStart === periodStart && invoice.status !== 'CANCELLED')) {
        return 'à émettre';
    }
    start.setFullYear(start.getFullYear() + 1);
    return start.toLocaleDateString('fr-FR');
});

const subLine = computed(() => {
    const parts = [detail.value?.city, `${sites.value} site${sites.value > 1 ? 's' : ''}`].filter(Boolean);
    parts.push(stat.value?.subscribedAt ? `client depuis ${month(stat.value.subscribedAt)}` : 'sans abonnement');
    return parts.join(' · ');
});

const shortMonth = new Date().toLocaleDateString('fr-FR', { month: 'long' });

const STAFF_ROLES: Record<string, string> = {
    TEACHER: 'Enseignant',
    ADMINISTRATION: 'Administration',
    DIRECTION: 'Direction',
};
const CONTRACTS: Record<string, string> = {
    CDI: 'CDI', CDD: 'CDD', VACATAIRE: 'Vacataire', STAGE: 'Stage', BENEVOLE: 'Bénévole',
};
const staffFilter = ref<'all' | 'TEACHER' | 'ADMINISTRATION' | 'DIRECTION' | 'inactive'>('all');
const shownStaff = computed(() => (overview.value?.staff ?? []).filter((member) => {
    if (staffFilter.value === 'inactive') return !member.active;
    if (staffFilter.value === 'all') return true;
    return member.active && member.role === staffFilter.value;
}));
function staffCount(role: string) {
    return activeStaff.value.filter((member) => member.role === role).length;
}

function fullName(person?: { firstName?: string; lastName?: string } | null) {
    return [person?.firstName, person?.lastName].filter(Boolean).join(' ') || '—';
}
function month(iso: string) {
    return new Date(iso).toLocaleDateString('fr-FR', { month: 'short', year: 'numeric' });
}
function day(iso?: string | null) {
    return iso ? new Date(iso).toLocaleDateString('fr-FR') : '—';
}
/** « il y a 3 j » plutôt qu'une date : c'est la fraîcheur qui intéresse, pas le quantième. */
function since(iso?: string | null) {
    if (!iso) return 'jamais';
    const minutes = Math.round((Date.now() - new Date(iso).getTime()) / 60000);
    if (minutes < 60) return minutes <= 1 ? "à l'instant" : `il y a ${minutes} min`;
    const hours = Math.round(minutes / 60);
    if (hours < 24) return `il y a ${hours} h`;
    const days = Math.round(hours / 24);
    if (days < 31) return `il y a ${days} j`;
    return `le ${day(iso)}`;
}
/** État d'un compte du portail, du plus bloquant au plus anodin. */
function accountState(account: Account): { tone: 'ok' | 'warn' | 'late' | 'mute'; label: string } {
    if (account.locked) return { tone: 'late', label: 'Verrouillé' };
    if (!account.enabled) return { tone: 'mute', label: 'Désactivé' };
    if (!account.activated) return { tone: 'warn', label: 'Lien non utilisé' };
    return { tone: 'ok', label: 'Actif' };
}
/** Une couleur par cycle : on reconnaît la maternelle du lycée avant d'avoir lu un libellé. */
const CYCLE_TONES: Record<string, string> = {
    KINDERGARTEN: '#D63F8C',
    PRIMARY: '#0F9D6B',
    MIDDLE_SCHOOL: '#0061FF',
    HIGH_SCHOOL: '#6B3FD4',
};

const CYCLES: Record<string, string> = {
    KINDERGARTEN: 'Maternelle',
    PRIMARY: 'Primaire',
    MIDDLE_SCHOOL: 'Collège',
    HIGH_SCHOOL: 'Lycée',
};

/**
 * Les niveaux regroupés par cycle, dans l'ordre du cursus : c'est le premier étage de la lecture,
 * avant le niveau puis ses classes. Un niveau sans cycle connu se range sous « Autres niveaux ».
 */
const cycles = computed(() => {
    const groups: { key: string; label: string; students: number; levels: Level[] }[] = [];
    for (const level of overview.value?.levels ?? []) {
        const key = level.cycle ?? 'OTHER';
        let group = groups.find((entry) => entry.key === key);
        if (!group) {
            group = { key, label: CYCLES[key] ?? 'Autres niveaux', students: 0, levels: [] };
            groups.push(group);
        }
        group.levels.push(level);
        group.students += level.students;
    }
    return groups;
});

/** Remplissage du niveau : ses élèves rapportés à la capacité cumulée de ses classes. */
function levelFill(level: Level) {
    const sized = level.classes.filter((schoolClass) => schoolClass.capacity);
    if (!sized.length) return null;
    const capacity = sized.reduce((total, schoolClass) => total + (schoolClass.capacity ?? 0), 0);
    const students = level.classes.reduce((total, schoolClass) => total + schoolClass.students, 0);
    return { students, capacity, percent: (students / capacity) * 100 };
}

/** Salle et professeur principal, quand ils sont connus : une mention « sans » sur chaque ligne noyait l'information. */
function classLine(schoolClass: SchoolClass) {
    return [schoolClass.mainTeacher, schoolClass.room ? `salle ${schoolClass.room}` : null].filter(Boolean).join(' · ');
}
/**
 * Remplissage d'une classe. Une classe pleine est la norme, pas une alerte : seul le dépassement
 * de la capacité se signale.
 */
function fill(schoolClass: SchoolClass) {
    if (!schoolClass.capacity) return null;
    return (schoolClass.students / schoolClass.capacity) * 100;
}

/* ---------------- Renvoi du lien de bienvenue ---------------- */

const resending = ref(false);
const resendMessage = ref('');

/**
 * Renvoi du courriel de bienvenue au directeur. Le premier se perd — anti-pourriel, adresse mal
 * saisie, lien expiré — et sans ce bouton la seule issue était de recréer l'école.
 */
async function resendActivation() {
    const userId = principalAccount.value?.id ?? detail.value?.principal?.id;
    if (!userId) return;
    resending.value = true;
    resendMessage.value = '';
    try {
        await api(`/establishments/${id.value}/users/${userId}/resend-activation`, { method: 'POST' });
        resendMessage.value = 'Lien renvoyé. Le précédent ne vaut plus.';
    } catch {
        resendMessage.value = 'Le renvoi a échoué. Réessayez dans un instant.';
    } finally {
        resending.value = false;
    }
}

/* ---------------- Abonnement ---------------- */

const editingPlan = ref(false);
const planDraft = ref<SubscriptionPlan | ''>('');
const subscribedAtDraft = ref('');
const savingPlan = ref(false);

async function savePlan() {
    if (!planDraft.value) return;
    savingPlan.value = true;
    error.value = '';
    try {
        await subscriptions.subscribe(id.value, {
            plan: planDraft.value,
            subscribedAt: subscribedAtDraft.value || undefined,
        });
        notice.value = "L'abonnement est enregistré.";
        editingPlan.value = false;
        await load();
    } catch (e: any) {
        error.value = e?.data?.debugMessage ?? "La formule n'a pas pu être enregistrée.";
    } finally {
        savingPlan.value = false;
    }
}

/* ---------------- Identité ---------------- */

const editingSchool = ref(false);
const savingSchool = ref(false);
const draft = reactive({
    name: '', shortName: '', accreditation: '', city: '', webSite: '', phone: '', email: '',
});

/** Les brouillons repartent toujours de l'état enregistré : une saisie abandonnée ne survit pas. */
function resetDrafts() {
    planDraft.value = stat.value?.subscriptionPlan ?? '';
    subscribedAtDraft.value = stat.value?.subscribedAt ?? new Date().toISOString().slice(0, 10);
    Object.assign(draft, {
        name: detail.value?.name ?? '',
        shortName: detail.value?.shortName ?? '',
        accreditation: detail.value?.accreditationNumber ?? '',
        city: detail.value?.city ?? '',
        webSite: detail.value?.webSite ?? '',
        phone: contactPhone.value ?? '',
        email: contactEmail.value ?? '',
    });
}

function cancelSchool() {
    editingSchool.value = false;
    resetDrafts();
}

function editSchool() {
    editingSchool.value = true;
    go('informations');
}

/**
 * Enregistrement de l'identité. Le PUT est un patch : un champ vide n'est pas envoyé, rien ne
 * s'efface par omission. Les contacts repartent avec l'`id` existant, pour être mis à jour plutôt
 * que dupliqués, et gardent leur `isPrimary`.
 */
async function saveSchool() {
    savingSchool.value = true;
    error.value = '';
    try {
        const contacts: Contact[] = [];
        const phone = primaryContact('PHONE_NUMBER');
        const email = primaryContact('EMAIL');
        if (draft.phone.trim()) {
            contacts.push({ id: phone?.id, value: draft.phone.trim(), type: 'PHONE_NUMBER', isPrimary: phone?.isPrimary ?? true });
        }
        if (draft.email.trim()) {
            contacts.push({ id: email?.id, value: draft.email.trim(), type: 'EMAIL', isPrimary: email?.isPrimary ?? true });
        }
        await api(`/establishments/${id.value}`, {
            method: 'PUT',
            body: {
                name: draft.name.trim() || undefined,
                shortName: draft.shortName.trim() || undefined,
                accreditationNumber: draft.accreditation.trim() || undefined,
                city: draft.city.trim() || undefined,
                webSite: draft.webSite.trim() || undefined,
                contacts: contacts.length ? contacts : undefined,
            },
        });
        notice.value = "Les informations de l'école sont enregistrées.";
        editingSchool.value = false;
        await load();
    } catch (e: any) {
        error.value = e?.data?.debugMessage ?? "Les informations de l'école n'ont pas pu être enregistrées.";
    } finally {
        savingSchool.value = false;
    }
}

useHead(() => ({ title: detail.value ? `${detail.value.name} — Nelima` : 'École — Nelima' }));
</script>

<template>
    <div>
        <NuxtLink to="/app/etablissements" class="back">
            <BoIcon name="chevron-left" :size="16" />Écoles clientes
        </NuxtLink>

        <EmptyState
            v-if="notFound"
            title="École introuvable"
            text="Elle a peut-être été supprimée, ou le lien est incomplet."
        />

        <template v-else>
            <!-- ============ En-tête ============ -->
            <header class="school-head">
                <AvatarBadge v-if="detail" :name="detail.name" :src="detail.logo" :size="56" />
                <i v-else class="sk" style="width: 56px; height: 56px; border-radius: 14px" />
                <div class="min-w-0 flex-1">
                    <h1 v-if="detail" class="school-title">{{ detail.name }}</h1>
                    <i v-else class="sk h-6 w-64" />
                    <p class="school-sub">{{ detail ? subLine : '' }}</p>
                    <div v-if="detail" class="flex gap-2 flex-wrap mt-2">
                        <UiPill :tone="detail.active === false ? 'mute' : 'ok'">
                            {{ detail.active === false ? 'Désactivée' : 'Active' }}
                        </UiPill>
                        <span
                            v-if="stat?.subscriptionPlan" class="tag"
                            :style="{ color: PLAN_TONES[stat.subscriptionPlan] }"
                        >{{ PLAN_LABELS[stat.subscriptionPlan] }}</span>
                        <UiPill v-else tone="warn">Sans formule</UiPill>
                        <UiPill v-if="lastInvoice" :tone="invoiceStatusTone(lastInvoice.status as InvoiceStatus)">
                            Facture {{ invoiceStatusLabel(lastInvoice.status as InvoiceStatus).toLowerCase() }}
                        </UiPill>
                    </div>
                </div>
                <div class="flex gap-2 shrink-0 flex-wrap">
                    <a v-if="contactEmail" :href="`mailto:${contactEmail}`" class="btn-secondary">
                        <BoIcon name="mail" :size="16" />Contacter
                    </a>
                    <button class="btn-primary" :disabled="!detail" @click="editSchool">
                        <BoIcon name="edit" :size="16" />Modifier l'école
                    </button>
                </div>
            </header>

            <p v-if="error" class="alert-danger mb-3.5" role="alert">{{ error }}</p>
            <p v-if="notice" class="alert-success mb-3.5" role="status">{{ notice }}</p>

            <!-- ============ Indicateurs ============ -->
            <div class="grid-12 mb-4">
                <KpiCard
                    class="c3" label="Configuration" icon="check"
                    :value="setup ? String(setup.progress) : '—'" :unit="setup ? '%' : undefined"
                    :foot="setup ? `${setup.done} étape${setup.done > 1 ? 's' : ''} sur ${setup.total}` : 'en cours de chargement'"
                />
                <KpiCard
                    class="c3" label="Élèves" icon="students"
                    :value="fm(studentCount)"
                    :foot="overview?.studentsWithoutClass
                        ? `${fm(overview.studentsWithoutClass)} sans classe`
                        : `${classCount} classe${classCount > 1 ? 's' : ''}`"
                />
                <KpiCard
                    class="c3" label="Personnel actif" icon="briefcase"
                    :value="overview ? String(activeStaff.length) : '—'"
                    :foot="overview ? `${overview.accounts.length} compte${overview.accounts.length > 1 ? 's' : ''} portail` : ''"
                />
                <KpiCard
                    class="c3" :label="`Encaissé (${shortMonth})`" icon="cash"
                    :value="fmc(stat?.collectedThisMonth ?? 0).value"
                    :unit="fmc(stat?.collectedThisMonth ?? 0).unit"
                    :delta="collectedTrend"
                    :foot="recovery === null ? 'aucune échéance ce mois' : `recouvrement ${recovery.toFixed(0)} %`"
                />
            </div>

            <!-- ============ Onglets ============ -->
            <nav class="sub-nav" aria-label="Sections de la fiche école">
                <button
                    v-for="entry in TABS" :key="entry.key" type="button"
                    :aria-current="tab === entry.key ? 'page' : undefined" @click="go(entry.key)"
                >
                    {{ entry.label }}
                    <span v-if="entry.key === 'personnes' && overview" class="count">
                        {{ overview.accounts.length + overview.staff.length }}
                    </span>
                    <span v-if="entry.key === 'classes' && overview" class="count">{{ classCount }}</span>
                </button>
            </nav>

            <!-- ---------------- Aperçu ---------------- -->
            <div v-if="tab === 'apercu'" class="grid-12 top">
                <UiCard
                    class="c8" title="Configuration de l'école"
                    :sub="setup?.academicYear ? `Année ${setup.academicYear}` : 'Aucune année scolaire en cours'"
                    tip="Chaque étape se déduit des données de l'école, jamais d'une case cochée."
                >
                    <template v-if="setup">
                        <div class="flex items-baseline justify-between mb-1.5">
                            <b class="nu text-[22px]" style="color: var(--navy)">{{ setup.progress }} %</b>
                            <span class="text-[12px]" style="color: var(--text-faint)">
                                {{ setup.done }} étape{{ setup.done > 1 ? 's' : '' }} sur {{ setup.total }}
                            </span>
                        </div>
                        <div class="bar mb-4">
                            <div :style="{ width: `${setup.progress}%`,
                                           background: setup.progress === 100 ? 'var(--success)' : 'var(--brand-600)' }" />
                        </div>
                        <div class="steps">
                            <div v-for="step in setup.steps" :key="step.key" class="step" :class="{ done: step.done }">
                                <div class="step-ic">
                                    <BoIcon :name="step.done ? 'check' : 'clock'" :size="14" :stroke-width="2" />
                                </div>
                                <div class="nm flex-1 min-w-0">
                                    <b>{{ step.label }}</b>
                                    <span>{{ step.detail ?? step.hint }}</span>
                                </div>
                            </div>
                        </div>

                        <p class="sec mt-5">Modules complémentaires <span class="font-normal">— hors progression</span></p>
                        <div class="flex flex-wrap gap-2">
                            <span v-for="module in usedModules" :key="module.key" class="module on" :title="module.detail ?? ''">
                                <BoIcon name="check" :size="13" :stroke-width="2" />{{ module.label }}
                                <small v-if="module.detail">{{ module.detail }}</small>
                            </span>
                            <span v-for="module in unusedModules" :key="module.key" class="module">
                                {{ module.label }}
                            </span>
                        </div>
                    </template>
                    <p v-else-if="failed.setup" class="faint">L'avancement de la configuration n'a pas pu être chargé.</p>
                    <div v-else><i class="sk h-3 w-24" /><i class="sk h-2 w-full mt-3" /></div>
                </UiCard>

                <div class="c4 flex flex-col gap-3.5 min-w-0">
                    <UiCard title="Direction">
                        <template v-if="principalAccount">
                            <div class="flex items-center gap-3 mb-3">
                                <AvatarBadge :name="fullName(principalAccount)" :size="40" />
                                <div class="nm min-w-0">
                                    <b>{{ fullName(principalAccount) }}</b>
                                    <span>{{ principalAccount.role ?? 'Compte de direction' }}</span>
                                </div>
                            </div>
                            <dl class="kv">
                                <dt>Compte</dt>
                                <dd>
                                    <UiPill :tone="accountState(principalAccount).tone">
                                        {{ accountState(principalAccount).label }}
                                    </UiPill>
                                </dd>
                                <dt>Connexion</dt>
                                <dd>{{ since(principalAccount.lastLogin) }}</dd>
                                <dt>Email</dt>
                                <dd>
                                    <a v-if="principalAccount.email" :href="`mailto:${principalAccount.email}`">{{ principalAccount.email }}</a>
                                    <span v-else class="faint">—</span>
                                </dd>
                                <dt>Téléphone</dt>
                                <dd>
                                    <a v-if="principalAccount.phone" :href="`tel:${principalAccount.phone}`">{{ principalAccount.phone }}</a>
                                    <span v-else class="faint">—</span>
                                </dd>
                            </dl>
                            <button
                                v-if="!principalAccount.activated || !principalAccount.lastLogin"
                                type="button" class="btn-secondary btn-sm mt-3"
                                :disabled="resending" @click="resendActivation"
                            >
                                <BoIcon name="mail" :size="14" />{{ resending ? 'Envoi…' : 'Renvoyer le lien de bienvenue' }}
                            </button>
                            <p v-if="resendMessage" class="faint text-xs mt-1.5">{{ resendMessage }}</p>
                        </template>
                        <p v-else-if="overview" class="faint">Aucun directeur désigné.</p>
                        <p v-else-if="failed.overview" class="faint">La direction n'a pas pu être chargée.</p>
                        <div v-else><i class="sk h-3 w-40" /><i class="sk h-3 w-32 mt-2" /></div>
                    </UiCard>

                    <UiCard title="Contact de l'école">
                        <dl class="kv">
                            <dt>Téléphone</dt>
                            <dd>
                                <a v-if="contactPhone" :href="`tel:${contactPhone}`">{{ contactPhone }}</a>
                                <span v-else class="faint">—</span>
                            </dd>
                            <dt>Email</dt>
                            <dd>
                                <a v-if="contactEmail" :href="`mailto:${contactEmail}`">{{ contactEmail }}</a>
                                <span v-else class="faint">—</span>
                            </dd>
                            <dt>Ville</dt>
                            <dd>{{ detail?.city ?? '—' }}</dd>
                            <dt>Site web</dt>
                            <dd>
                                <a v-if="detail?.webSite" :href="detail.webSite" target="_blank" rel="noreferrer">{{ detail.webSite }}</a>
                                <span v-else class="faint">—</span>
                            </dd>
                        </dl>
                    </UiCard>

                    <UiCard v-if="overview" title="Équipe" sub="Personnel actif par fonction">
                        <dl class="kv">
                            <dt>Direction</dt><dd class="nu">{{ staffCount('DIRECTION') }}</dd>
                            <dt>Administration</dt><dd class="nu">{{ staffCount('ADMINISTRATION') }}</dd>
                            <dt>Enseignants</dt><dd class="nu">{{ staffCount('TEACHER') }}</dd>
                        </dl>
                        <button type="button" class="link mt-3" @click="go('personnes')">Voir les personnes →</button>
                    </UiCard>
                </div>
            </div>

            <!-- ---------------- Personnes ---------------- -->
            <div v-else-if="tab === 'personnes'" class="flex flex-col gap-3.5">
                <p v-if="failed.overview" class="alert-danger" role="alert">Les comptes et le personnel n'ont pas pu être chargés.</p>

                <UiCard
                    title="Comptes du portail"
                    :sub="overview ? `${overview.accounts.length} compte${overview.accounts.length > 1 ? 's' : ''} de connexion` : undefined"
                    tip="Les personnes qui se connectent au portail de l'école. Les familles utilisent l'application mobile."
                    :pad="false"
                >
                    <div class="table-wrap flat">
                        <table class="table">
                            <thead>
                                <tr>
                                    <th>Nom</th><th>Rôle</th><th>Email</th><th>Téléphone</th>
                                    <th>État</th><th>Dernière connexion</th><th></th>
                                </tr>
                            </thead>
                            <tbody>
                                <TableSkeleton v-if="!overview && !failed.overview" :columns="7" />
                                <tr v-for="account in overview?.accounts ?? []" :key="account.id">
                                    <td>
                                        <div class="flex items-center gap-2.5">
                                            <AvatarBadge :name="fullName(account)" :size="28" />
                                            <div class="nm min-w-0">
                                                <b>{{ fullName(account) }}</b>
                                                <span v-if="account.principal">Directeur · compte racine</span>
                                                <span v-else-if="account.groupWide">Compte de groupe</span>
                                            </div>
                                        </div>
                                    </td>
                                    <td>{{ account.role ?? '—' }}</td>
                                    <td>
                                        <a v-if="account.email" :href="`mailto:${account.email}`">{{ account.email }}</a>
                                        <span v-else class="faint">—</span>
                                    </td>
                                    <td>{{ account.phone ?? '—' }}</td>
                                    <td><UiPill :tone="accountState(account).tone">{{ accountState(account).label }}</UiPill></td>
                                    <td :title="account.lastLogin ? new Date(account.lastLogin).toLocaleString('fr-FR') : ''">
                                        {{ since(account.lastLogin) }}
                                    </td>
                                    <td class="text-right">
                                        <button
                                            v-if="account.principal && !account.activated"
                                            type="button" class="btn-ghost btn-sm"
                                            :disabled="resending" @click="resendActivation"
                                        >{{ resending ? 'Envoi…' : 'Renvoyer le lien' }}</button>
                                    </td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                    <EmptyState
                        v-if="overview && !overview.accounts.length"
                        title="Aucun compte" text="L'école n'a encore aucun compte de connexion au portail."
                    />
                    <p v-if="resendMessage" class="faint text-xs px-4 pb-3">{{ resendMessage }}</p>
                </UiCard>

                <UiCard
                    title="Personnel"
                    :sub="overview ? `${activeStaff.length} actif${activeStaff.length > 1 ? 's' : ''} sur ${overview.staff.length}` : undefined"
                    tip="Les fiches du personnel saisies par l'école. Les salaires ne sont pas affichés dans la console."
                    :pad="false"
                >
                    <div class="tbar">
                        <button class="chip" :aria-pressed="staffFilter === 'all'" @click="staffFilter = 'all'">Tous</button>
                        <button class="chip" :aria-pressed="staffFilter === 'DIRECTION'" @click="staffFilter = 'DIRECTION'">
                            Direction · {{ staffCount('DIRECTION') }}
                        </button>
                        <button class="chip" :aria-pressed="staffFilter === 'ADMINISTRATION'" @click="staffFilter = 'ADMINISTRATION'">
                            Administration · {{ staffCount('ADMINISTRATION') }}
                        </button>
                        <button class="chip" :aria-pressed="staffFilter === 'TEACHER'" @click="staffFilter = 'TEACHER'">
                            Enseignants · {{ staffCount('TEACHER') }}
                        </button>
                        <button class="chip" :aria-pressed="staffFilter === 'inactive'" @click="staffFilter = 'inactive'">
                            Inactifs
                        </button>
                    </div>
                    <div class="table-wrap flat">
                        <table class="table">
                            <thead>
                                <tr>
                                    <th>Nom</th><th>Fonction</th><th>Contact</th><th>Contrat</th>
                                    <th>Professeur principal</th><th>Portail</th><th>État</th>
                                </tr>
                            </thead>
                            <tbody>
                                <TableSkeleton v-if="!overview && !failed.overview" :columns="7" />
                                <tr v-for="member in shownStaff" :key="member.id">
                                    <td>
                                        <div class="nm min-w-0">
                                            <b>{{ fullName(member) }}</b>
                                            <span>{{ STAFF_ROLES[member.role] ?? member.role }}</span>
                                        </div>
                                    </td>
                                    <td>{{ member.jobTitle ?? '—' }}</td>
                                    <td>
                                        <div class="nm min-w-0">
                                            <span v-if="member.phone">{{ member.phone }}</span>
                                            <span v-if="member.email">{{ member.email }}</span>
                                            <span v-if="!member.phone && !member.email">—</span>
                                        </div>
                                    </td>
                                    <td>
                                        <div class="nm">
                                            <span>{{ member.contractType ? (CONTRACTS[member.contractType] ?? member.contractType) : '—' }}</span>
                                            <span v-if="member.hiredAt">depuis le {{ day(member.hiredAt) }}</span>
                                        </div>
                                    </td>
                                    <td>{{ member.mainTeacherOf.length ? member.mainTeacherOf.join(', ') : '—' }}</td>
                                    <td>
                                        <UiPill :tone="member.portalAccess ? 'ok' : 'mute'">
                                            {{ member.portalAccess ? 'Accès' : 'Sans accès' }}
                                        </UiPill>
                                    </td>
                                    <td>
                                        <UiPill :tone="member.active ? 'ok' : 'mute'">{{ member.active ? 'Actif' : 'Inactif' }}</UiPill>
                                    </td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                    <EmptyState
                        v-if="overview && !shownStaff.length"
                        :title="overview.staff.length ? 'Personne dans ce filtre' : 'Aucun membre du personnel'"
                        :text="overview.staff.length ? 'Changez de filtre pour voir les autres fiches.'
                            : 'L\'école n\'a pas encore saisi son personnel.'"
                    />
                </UiCard>
            </div>

            <!-- ---------------- Classes ---------------- -->
            <div v-else-if="tab === 'classes'" class="flex flex-col gap-3.5">
                <p v-if="failed.overview" class="alert-danger" role="alert">Les niveaux et les classes n'ont pas pu être chargés.</p>
                <p v-if="overview?.studentsWithoutClass" class="alert-warning" role="status">
                    {{ fm(overview.studentsWithoutClass) }} élève{{ overview.studentsWithoutClass > 1 ? 's' : '' }}
                    sans classe : l'école doit les répartir depuis son écran Élèves.
                </p>
                <div v-if="!overview && !failed.overview" class="card card-b"><i class="sk h-4 w-48" /><i class="sk h-3 w-full mt-3" /></div>
                <EmptyState
                    v-else-if="overview && !overview.levels.length"
                    title="Aucun niveau déclaré"
                    text="L'école doit déclarer ses niveaux avant de créer ses classes et d'importer ses élèves."
                />
                <template v-else-if="overview">
                <section
                    v-for="cycle in cycles" :key="cycle.key" class="cycle"
                    :style="{ '--cy': CYCLE_TONES[cycle.key] ?? 'var(--text-muted)' }"
                >
                    <h2 class="cycle-h">
                        <i class="cycle-dot" />{{ cycle.label }}
                        <span>
                            {{ cycle.levels.length }} niveau{{ cycle.levels.length > 1 ? 'x' : '' }}
                            · {{ fm(cycle.students) }} élève{{ cycle.students > 1 ? 's' : '' }}
                        </span>
                    </h2>
                    <div class="levels">
                        <article v-for="level in cycle.levels" :key="level.code ?? level.label" class="level card">
                            <!-- Le niveau : pastille, effectif, et sa propre jauge, somme de ses classes. -->
                            <header class="level-h">
                                <span class="level-badge">{{ level.label }}</span>
                                <div class="min-w-0 flex-1">
                                    <b class="level-name">{{ fm(level.students) }} élève{{ level.students > 1 ? 's' : '' }}</b>
                                    <span class="level-sub">
                                        {{ level.classes.length }} classe{{ level.classes.length > 1 ? 's' : '' }}<template
                                            v-if="levelFill(level)"> · {{ levelFill(level)!.capacity }} places</template>
                                    </span>
                                </div>
                                <div v-if="levelFill(level)" class="fill">
                                    <b class="nu">{{ levelFill(level)!.students }} / {{ levelFill(level)!.capacity }}</b>
                                    <div class="bar md">
                                        <div :style="{ width: `${Math.min(100, levelFill(level)!.percent)}%`,
                                                       background: levelFill(level)!.percent > 100 ? 'var(--danger)' : 'var(--brand-600)' }" />
                                    </div>
                                </div>
                            </header>

                            <!-- Ses classes : en retrait, sur fond plus clair, rattachées par un trait. -->
                            <ul v-if="level.classes.length" class="class-tree">
                                <li v-for="schoolClass in level.classes" :key="schoolClass.id" class="class-row">
                                    <div class="nm min-w-0 flex-1">
                                        <b>{{ schoolClass.name }}</b>
                                        <span v-if="classLine(schoolClass)" :title="classLine(schoolClass)">{{ classLine(schoolClass) }}</span>
                                    </div>
                                    <div class="fill">
                                        <b class="nu">
                                            {{ schoolClass.students }}<template v-if="schoolClass.capacity"> / {{ schoolClass.capacity }}</template>
                                        </b>
                                        <div v-if="fill(schoolClass) !== null" class="bar sm">
                                            <div :style="{ width: `${Math.min(100, fill(schoolClass)!)}%`,
                                                           background: fill(schoolClass)! > 100 ? 'var(--danger)' : 'var(--brand-600)' }" />
                                        </div>
                                    </div>
                                </li>
                            </ul>
                            <p v-else class="faint class-empty">Aucune classe pour ce niveau.</p>
                        </article>
                    </div>
                </section>
                </template>
            </div>

            <!-- ---------------- Abonnement ---------------- -->
            <div v-else-if="tab === 'abonnement'" class="grid-12 top">
                <UiCard class="c7" title="Abonnement Nelima">
                    <template #action>
                        <button v-if="!editingPlan" type="button" class="btn-secondary btn-sm" @click="editingPlan = true">
                            <BoIcon name="edit" :size="14" />{{ currentPlan ? 'Changer de formule' : 'Définir la formule' }}
                        </button>
                    </template>

                    <template v-if="!editingPlan">
                        <dl class="kv">
                            <dt>Formule</dt>
                            <dd>
                                <template v-if="currentPlan">
                                    {{ currentPlan.label }} — {{ currentPlan.maxStudents
                                        ? `jusqu'à ${fm(currentPlan.maxStudents)} élèves`
                                        : 'au-delà de 1 000 élèves, sur devis' }}
                                </template>
                                <span v-else style="color: var(--warning)">à définir</span>
                            </dd>
                            <dt>Facturation</dt>
                            <dd class="nu">{{ currentPlan ? `${fm(currentPlan.price)} FCFA / an` : '—' }}</dd>
                            <dt>Élèves facturés</dt>
                            <dd class="nu">
                                {{ fm(studentCount) }}{{ currentPlan?.maxStudents ? ` sur ${fm(currentPlan.maxStudents)} inclus` : '' }}
                            </dd>
                            <dt>Souscrit le</dt>
                            <dd>{{ day(stat?.subscribedAt) }}</dd>
                            <dt>Prochaine facture</dt>
                            <dd>{{ nextInvoice }}</dd>
                        </dl>
                        <div v-if="palier" class="mt-4">
                            <div class="bar">
                                <div :style="{ width: `${Math.min(100, palier.used)}%`,
                                               background: palier.used > 92 ? 'var(--warning-solid)' : 'var(--brand-600)' }" />
                            </div>
                            <p class="faint text-[12px] mt-1">
                                {{ palier.used > 100
                                    ? 'Le palier est dépassé : la formule supérieure est à négocier.'
                                    : 'Le dépassement n\'arrête rien : il appelle une renégociation, pas un blocage.' }}
                            </p>
                        </div>
                    </template>

                    <div v-else class="flex flex-col gap-3.5">
                        <div>
                            <label class="field-label" for="plan">Formule</label>
                            <select id="plan" v-model="planDraft" class="select">
                                <option value="" disabled>Choisir…</option>
                                <option v-for="plan in plans" :key="plan.plan" :value="plan.plan">
                                    {{ plan.label }} — {{ fm(plan.price) }} FCFA / an
                                </option>
                            </select>
                            <p class="faint text-[12px] mt-1">
                                {{ fm(studentCount) }} élève(s) inscrits. Le palier se propose d'après l'effectif ; la formule retenue prime.
                            </p>
                        </div>
                        <div>
                            <label class="field-label" for="subscribedAt">Date de souscription</label>
                            <input id="subscribedAt" v-model="subscribedAtDraft" type="date" class="input" :disabled="invoices.length > 0" />
                            <p class="faint text-[12px] mt-1">
                                Elle ancre les périodes de facturation, de douze mois. Elle ne change plus dès qu'une facture s'appuie dessus.
                            </p>
                        </div>
                        <div class="flex gap-2">
                            <button class="btn-primary" :disabled="savingPlan || !planDraft" @click="savePlan">
                                <BoIcon name="check" :size="16" />{{ savingPlan ? 'Enregistrement…' : "Enregistrer l'abonnement" }}
                            </button>
                            <button class="btn-secondary" :disabled="savingPlan" @click="editingPlan = false; resetDrafts()">Annuler</button>
                        </div>
                    </div>
                </UiCard>

                <UiCard class="c5" title="Scolarités encaissées via Nelima" :sub="`Mois de ${shortMonth}`">
                    <dl class="kv">
                        <dt>Encaissé</dt>
                        <dd class="nu">{{ fm(stat?.collectedThisMonth ?? 0) }} FCFA</dd>
                        <dt>Attendu</dt>
                        <dd class="nu">{{ fm(stat?.expectedThisMonth ?? 0) }} FCFA</dd>
                        <dt>Recouvrement</dt>
                        <dd class="nu" :style="recovery !== null && recovery < 70 ? 'color: var(--warning)' : ''">
                            {{ recovery === null ? '—' : `${recovery.toFixed(0)} %` }}
                        </dd>
                        <dt>Commission Nelima</dt>
                        <dd class="nu">{{ fm(stat?.commissionThisMonth ?? 0) }} FCFA</dd>
                        <dt>Impayés des familles</dt>
                        <dd class="nu" :style="Number(stat?.overdueAmount ?? 0) > 0 ? 'color: var(--danger)' : ''">
                            {{ fm(stat?.overdueAmount ?? 0) }} FCFA ({{ stat?.overdueCount ?? 0 }})
                        </dd>
                    </dl>
                </UiCard>

                <UiCard class="c12" title="Factures d'abonnement" :pad="false">
                    <div v-if="invoices.length" class="table-wrap flat">
                        <table class="table">
                            <thead><tr><th>Numéro</th><th>Période du</th><th class="r">Montant</th><th>État</th></tr></thead>
                            <tbody>
                                <tr v-for="invoice in invoices" :key="invoice.number">
                                    <td><b>{{ invoice.number }}</b></td>
                                    <td>{{ day(invoice.periodStart) }}</td>
                                    <td class="num">{{ fm(invoice.amount) }} F</td>
                                    <td>
                                        <UiPill :tone="invoiceStatusTone(invoice.status as InvoiceStatus)">
                                            {{ invoiceStatusLabel(invoice.status as InvoiceStatus) }}
                                        </UiPill>
                                    </td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                    <p v-else-if="failed.invoices" class="faint px-4 py-3.5">Les factures n'ont pas pu être chargées.</p>
                    <EmptyState
                        v-else title="Aucune facture"
                        text="Renseignez la formule : la période ouverte apparaîtra ensuite dans Facturation."
                    />
                </UiCard>
            </div>

            <!-- ---------------- Informations ---------------- -->
            <div v-else-if="tab === 'informations'" class="grid-12 top">
                <UiCard class="c8" title="Identité de l'école">
                    <template #action>
                        <button v-if="!editingSchool" type="button" class="btn-secondary btn-sm" @click="editingSchool = true">
                            <BoIcon name="edit" :size="14" />Modifier
                        </button>
                    </template>

                    <dl v-if="!editingSchool" class="kv">
                        <dt>Nom</dt><dd>{{ detail?.name ?? '—' }}</dd>
                        <dt>Nom court</dt><dd>{{ detail?.shortName || '—' }}</dd>
                        <dt>Numéro d'agrément</dt><dd>{{ detail?.accreditationNumber || '—' }}</dd>
                        <dt>Ville</dt><dd>{{ detail?.city || '—' }}</dd>
                        <dt>Téléphone</dt><dd>{{ contactPhone ?? '—' }}</dd>
                        <dt>Email de contact</dt><dd>{{ contactEmail ?? '—' }}</dd>
                        <dt>Site web</dt><dd>{{ detail?.webSite || '—' }}</dd>
                        <dt>Sites ouverts</dt><dd class="nu">{{ sites }}</dd>
                    </dl>

                    <form v-else class="form-grid" @submit.prevent="saveSchool">
                        <div class="span-2">
                            <label class="field-label" for="schoolName">Nom</label>
                            <input id="schoolName" v-model="draft.name" type="text" class="input" placeholder="Groupe Scolaire…" />
                        </div>
                        <div>
                            <label class="field-label" for="schoolShortName">Nom court</label>
                            <input id="schoolShortName" v-model="draft.shortName" type="text" class="input" placeholder="Sigle affiché dans les listes" />
                        </div>
                        <div>
                            <label class="field-label" for="schoolAccreditation">Numéro d'agrément</label>
                            <input id="schoolAccreditation" v-model="draft.accreditation" type="text" class="input" placeholder="Agrément du ministère" />
                        </div>
                        <div>
                            <label class="field-label" for="schoolCity">Ville</label>
                            <CitySelect id="schoolCity" v-model="draft.city" />
                        </div>
                        <div>
                            <label class="field-label" for="schoolPhone">Téléphone</label>
                            <input id="schoolPhone" v-model="draft.phone" type="tel" class="input" placeholder="+225…" />
                        </div>
                        <div>
                            <label class="field-label" for="schoolEmail">Email de contact</label>
                            <input id="schoolEmail" v-model="draft.email" type="email" class="input" placeholder="contact@ecole.ci" />
                        </div>
                        <div>
                            <label class="field-label" for="schoolWebSite">Site web (facultatif)</label>
                            <input id="schoolWebSite" v-model="draft.webSite" type="url" class="input" placeholder="https://…" />
                        </div>
                        <div class="span-2 flex gap-2">
                            <button type="submit" class="btn-primary" :disabled="savingSchool">
                                <BoIcon name="check" :size="16" />{{ savingSchool ? 'Enregistrement…' : 'Enregistrer les informations' }}
                            </button>
                            <button type="button" class="btn-secondary" :disabled="savingSchool" @click="cancelSchool">Annuler</button>
                        </div>
                    </form>
                </UiCard>

                <UiCard class="c4" title="Ce qui se modifie ici">
                    <p class="faint text-[12.5px] leading-relaxed">
                        L'identité et les contacts de l'école. Les classes, le personnel et les frais se
                        règlent par l'école elle-même, depuis son portail : la console les montre pour
                        accompagner la configuration, sans les modifier à sa place.
                    </p>
                </UiCard>
            </div>
        </template>
    </div>
</template>

<style scoped>
.back {
    display: inline-flex; align-items: center; gap: 4px; margin-bottom: 14px;
    font-size: 12.5px; font-weight: 700; color: var(--text-muted);
}
.back:hover { color: var(--navy); }

.school-head {
    display: flex; align-items: flex-start; gap: 16px; flex-wrap: wrap; margin-bottom: 18px;
}
.school-title { font-size: 22px; font-weight: 800; line-height: 1.2; color: var(--navy); letter-spacing: -0.01em; }
.school-sub { margin-top: 3px; font-size: 12.5px; color: var(--text-faint); min-height: 1em; }

.faint { color: var(--text-faint); }
.alert-warning {
    padding: 8px 12px; border-radius: var(--radius); font-size: 14px;
    background: var(--warning-soft); color: var(--warning);
}
.link { font-size: 12.5px; font-weight: 700; color: var(--brand-600); }

.sub-nav .count {
    margin-left: 6px; padding: 0 6px; border-radius: 999px; font-size: 11px; line-height: 18px;
    background: var(--surface-sunken); color: var(--text-muted);
}

.bar { height: 8px; border-radius: 999px; overflow: hidden; background: var(--surface-sunken); }
.bar.sm { height: 5px; width: 72px; }
.bar > div { height: 100%; border-radius: 999px; }

.steps { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 10px 18px; }
.step { display: flex; align-items: center; gap: 10px; min-width: 0; }
.step-ic {
    width: 26px; height: 26px; border-radius: 8px; display: grid; place-items: center; flex-shrink: 0;
    background: var(--surface-sunken); color: var(--text-faint);
}
.step.done .step-ic { background: var(--success-soft); color: var(--success); }
.step:not(.done) .nm b { color: var(--text-muted); }

.module {
    display: inline-flex; align-items: center; gap: 5px; padding: 5px 10px; border-radius: 8px;
    font-size: 12px; font-weight: 600; border: 1px dashed var(--border-strong); color: var(--text-faint);
}
.module.on { border: 1px solid transparent; background: var(--brand-50); color: var(--brand-600); }
.module small { font-weight: 500; color: var(--text-muted); }

.grid-12.top { align-items: start; }
.class-row .nm span { white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }

.table-wrap.flat { border: 0; box-shadow: none; border-radius: 0; }

.cycle {
    padding: 14px; border-radius: 16px;
    background: color-mix(in srgb, var(--cy) 5%, transparent);
    border: 1px solid color-mix(in srgb, var(--cy) 16%, transparent);
}
.cycle + .cycle { margin-top: 6px; }
.cycle-h {
    display: flex; align-items: center; gap: 8px; margin: 0 0 12px;
    font-size: 12px; font-weight: 800; letter-spacing: .08em; text-transform: uppercase; color: var(--cy);
}
.cycle-h span { font-size: 12px; font-weight: 500; letter-spacing: 0; text-transform: none; color: var(--text-faint); }
.cycle-dot { width: 10px; height: 10px; border-radius: 3px; background: var(--cy); }

.levels { display: grid; grid-template-columns: repeat(auto-fill, minmax(340px, 1fr)); gap: 14px; align-items: start; }
.level { overflow: hidden; border-left: 4px solid var(--cy); }
.level-h { display: flex; align-items: center; gap: 12px; padding: 14px 16px; }
.level-badge {
    display: grid; place-items: center; min-width: 42px; height: 40px; padding: 0 9px; border-radius: 10px;
    font-size: 12.5px; font-weight: 700; white-space: nowrap;
    background: color-mix(in srgb, var(--cy) 9%, transparent); color: var(--cy);
    border: 1px solid color-mix(in srgb, var(--cy) 18%, transparent);
}
.level-name { display: block; font-size: 15.5px; font-weight: 800; color: var(--navy); line-height: 1.2; }
.level-sub { display: block; margin-top: 2px; font-size: 12px; color: var(--text-faint); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }

.class-tree {
    position: relative; margin: 0; padding: 6px 16px 10px 40px; list-style: none;
    background: var(--surface-sunken); border-top: 1px solid var(--border);
}
/* Le trait qui rattache les classes à leur niveau. */
.class-tree::before {
    content: ''; position: absolute; left: 22px; top: 0; bottom: 22px; width: 2px; border-radius: 2px;
    background: var(--border-strong);
}
.class-row { position: relative; display: flex; align-items: center; gap: 12px; padding: 8px 0; }
.class-row::before {
    content: ''; position: absolute; left: -18px; top: 50%; width: 12px; height: 2px; border-radius: 2px;
    background: var(--border-strong);
}
.class-row + .class-row { border-top: 1px dashed var(--border); }
.class-row .nm b { font-size: 13px; font-weight: 700; }
.class-empty { padding: 12px 16px; border-top: 1px solid var(--border); background: var(--surface-sunken); font-size: 12.5px; }

.fill { display: flex; flex-direction: column; align-items: flex-end; gap: 4px; }
.fill b { font-size: 12.5px; color: var(--navy); }
.bar.md { height: 6px; width: 96px; }

.form-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 14px; }
.form-grid .span-2 { grid-column: span 2; }

@media (max-width: 760px) {
    .steps, .form-grid { grid-template-columns: 1fr; }
    .form-grid .span-2 { grid-column: auto; }
}
</style>
