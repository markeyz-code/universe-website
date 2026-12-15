<template>
  <div class="space-y-6 pb-10">
    <section class="relative overflow-hidden rounded-2xl bg-brand text-white shadow-card">
      <div class="absolute inset-0 brand-grid-light opacity-20"></div>
      <div class="relative z-10 flex flex-col gap-6 p-6 sm:flex-row sm:items-center sm:justify-between lg:p-8">
        <div class="flex items-center gap-5">
          <div class="flex h-20 w-20 shrink-0 items-center justify-center rounded-2xl border border-white/25 bg-white/10 text-2xl font-bold">
            {{ initials }}
          </div>
          <div>
            <p class="text-[10px] font-extrabold uppercase tracking-[0.18em] text-white/70">My UniVerse</p>
            <h1 class="mt-2 font-display text-2xl font-bold sm:text-3xl">{{ fullName }}</h1>
            <p class="mt-1 text-sm text-white/75">{{ roleLabel }} · {{ user?.email || 'Member' }}</p>
            <span class="mt-3 inline-flex items-center gap-1.5 rounded-full border border-white/25 bg-white/10 px-3 py-1 text-[10px] font-bold uppercase tracking-wider">
              <ShieldCheck class="h-3.5 w-3.5" /> {{ verificationLabel }}
            </span>
          </div>
        </div>
        <div class="flex flex-wrap gap-2">
          <NuxtLink to="/dashboard/pricing" class="btn-light !px-5 !py-2.5 !text-xs">Subscription</NuxtLink>
          <button type="button" class="rounded-full border border-white/25 px-5 py-2.5 text-xs font-bold text-white hover:bg-white/10" @click="contactSupport">Get support</button>
        </div>
      </div>
    </section>

    <div class="grid gap-6 lg:grid-cols-3">
      <section class="rounded-2xl border border-navy-100 bg-white p-6 lg:col-span-2">
        <div class="flex items-center justify-between gap-4">
          <div>
            <p class="section-label">About me</p>
            <h2 class="mt-2 font-display text-xl font-bold text-navy-950">Member profile</h2>
          </div>
          <NuxtLink to="/contact" class="text-xs font-bold text-brand hover:underline">Request an update</NuxtLink>
        </div>
        <div class="mt-6 grid gap-4 sm:grid-cols-2">
          <div class="rounded-xl bg-[#F7FAFC] p-4">
            <p class="text-[10px] font-extrabold uppercase tracking-[0.12em] text-navy-400">University</p>
            <p class="mt-1 text-sm font-bold text-navy-900">{{ universityName || 'Not linked yet' }}</p>
          </div>
          <div class="rounded-xl bg-[#F7FAFC] p-4">
            <p class="text-[10px] font-extrabold uppercase tracking-[0.12em] text-navy-400">Programme</p>
            <p class="mt-1 text-sm font-bold text-navy-900">{{ programmeName || 'Medical Laboratory Science' }}</p>
          </div>
          <div class="rounded-xl bg-[#F7FAFC] p-4">
            <p class="text-[10px] font-extrabold uppercase tracking-[0.12em] text-navy-400">Member since</p>
            <p class="mt-1 text-sm font-bold text-navy-900">{{ memberSince }}</p>
          </div>
          <div class="rounded-xl bg-[#F7FAFC] p-4">
            <p class="text-[10px] font-extrabold uppercase tracking-[0.12em] text-navy-400">Verification document</p>
            <p class="mt-1 text-sm font-bold text-navy-900">{{ documentLabel }}</p>
          </div>
        </div>
        <p class="mt-4 text-xs leading-relaxed text-navy-400">Your profile connects your Vault activity, mentorship, career interests and events in one place.</p>
      </section>

      <section class="relative overflow-hidden rounded-3xl bg-navy-950 p-6 text-white shadow-card">
        <div class="absolute inset-0 brand-grid-light opacity-20"></div>
        <div class="relative z-10 flex h-full flex-col">
          <div class="flex items-center gap-2">
            <BrandLogo variant="white" class="h-8" />
            <PlatformLogo variant="white" class="h-4" />
          </div>
          <p class="mt-8 text-[10px] font-extrabold uppercase tracking-[0.18em] text-white/65">Verified member</p>
          <h3 class="mt-2 font-display text-xl font-bold">{{ fullName }}</h3>
          <p class="mt-1 text-xs text-white/70">{{ universityName || 'Medical Laboratory Science' }}</p>
          <div class="mt-8 flex items-end justify-between gap-3">
            <div>
              <p class="text-[9px] font-bold uppercase tracking-widest text-white/50">Member ID</p>
              <p class="mt-1 font-mono text-xs font-bold">{{ memberId }}</p>
            </div>
            <BadgeCheck class="h-8 w-8 text-white/80" />
          </div>
          <p class="mt-5 text-[10px] leading-relaxed text-white/50">This is your digital member card. Keep your verification details current with the community team.</p>
        </div>
      </section>
    </div>

    <section>
      <div class="flex items-center justify-between">
        <div>
          <p class="section-label">My activity</p>
          <h2 class="mt-1 font-display text-2xl font-bold text-navy-950">Your recent activity</h2>
        </div>
        <NuxtLink to="/dashboard/overview" class="text-xs font-bold text-brand hover:underline">View dashboard</NuxtLink>
      </div>
      <div class="mt-5 grid gap-4 sm:grid-cols-3">
        <NuxtLink to="/dashboard/vault" class="rounded-2xl border border-navy-100 bg-white p-5 transition hover:border-brand/40">
          <FolderOpen class="h-5 w-5 text-brand" />
          <p class="mt-4 text-2xl font-bold text-navy-950">{{ stats.documentsUploaded }}</p>
          <p class="mt-1 text-xs font-semibold text-navy-400">Resources uploaded</p>
        </NuxtLink>
        <NuxtLink to="/dashboard/mentorship" class="rounded-2xl border border-navy-100 bg-white p-5 transition hover:border-brand/40">
          <Users class="h-5 w-5 text-brand" />
          <p class="mt-4 text-2xl font-bold text-navy-950">{{ stats.mentorshipSessions }}</p>
          <p class="mt-1 text-xs font-semibold text-navy-400">Mentorship sessions</p>
        </NuxtLink>
        <NuxtLink to="/dashboard/career" class="rounded-2xl border border-navy-100 bg-white p-5 transition hover:border-brand/40">
          <Briefcase class="h-5 w-5 text-brand" />
          <p class="mt-4 text-2xl font-bold text-navy-950">{{ stats.jobsApplied }}</p>
          <p class="mt-1 text-xs font-semibold text-navy-400">Opportunities applied</p>
        </NuxtLink>
      </div>
    </section>

    <div class="grid gap-6 lg:grid-cols-2">
      <section class="rounded-2xl border border-navy-100 bg-white p-6">
        <p class="section-label">Career</p>
        <h2 class="mt-1 font-display text-xl font-bold text-navy-950">Keep your next move visible</h2>
        <p class="mt-2 text-sm leading-relaxed text-navy-500">Saved opportunities, placement interests and application activity live in the Career Hub.</p>
        <div class="mt-5 flex flex-wrap gap-3">
          <NuxtLink to="/dashboard/career" class="btn-primary !px-5 !py-2.5 !text-xs">Open Career Hub</NuxtLink>
          <NuxtLink to="/career" class="btn-soft !px-5 !py-2.5 !text-xs">Browse placements</NuxtLink>
        </div>
      </section>
      <section class="rounded-2xl border border-navy-100 bg-white p-6">
        <p class="section-label">Account settings</p>
        <h2 class="mt-1 font-display text-xl font-bold text-navy-950">Manage your membership</h2>
        <div class="mt-4 grid gap-2">
          <NuxtLink to="/dashboard/pricing" class="flex items-center justify-between rounded-xl bg-[#F7FAFC] px-4 py-3 text-sm font-semibold text-navy-700 hover:bg-brand-50"><span>Subscription plan</span><ArrowRight class="h-4 w-4 text-brand" /></NuxtLink>
          <NuxtLink to="/dashboard/notifications" class="flex items-center justify-between rounded-xl bg-[#F7FAFC] px-4 py-3 text-sm font-semibold text-navy-700 hover:bg-brand-50"><span>Notifications</span><ArrowRight class="h-4 w-4 text-brand" /></NuxtLink>
          <NuxtLink to="/privacy" class="flex items-center justify-between rounded-xl bg-[#F7FAFC] px-4 py-3 text-sm font-semibold text-navy-700 hover:bg-brand-50"><span>Privacy policy</span><ArrowRight class="h-4 w-4 text-brand" /></NuxtLink>
        </div>
      </section>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed, onMounted } from 'vue';
import { BadgeCheck, ArrowRight, Briefcase, FolderOpen, ShieldCheck, Users } from 'lucide-vue-next';
import { useAuth } from '@/composables/core/useAuth';
import { useDashboardStats } from '@/composables/modules/dashboard/useDashboardStats';

definePageMeta({ layout: 'dashboard' });

const { user, fetchUserProfile } = useAuth();
const { stats, fetchStats } = useDashboardStats();

const fullName = computed(() => `${user.value?.firstName || ''} ${user.value?.lastName || ''}`.trim() || 'UniVerse member');
const initials = computed(() => fullName.value.split(' ').filter(Boolean).map((part: string) => part[0]).slice(0, 2).join('').toUpperCase() || 'U');
const roleMap: Record<string, string> = {
  INTERN_MEMBER: 'Intern member',
  ALUMNI_MEMBER: 'Alumni member',
  MENTOR: 'Mentor',
  ADMIN: 'Administrator',
  SUPER_ADMIN: 'Super administrator',
  MODERATOR: 'Moderator',
  DEPARTMENT_HEAD: 'Department head',
};
const roleLabel = computed(() => roleMap[String(user.value?.role || '')] || 'Member');
const verificationLabel = computed(() => user.value?.status === 'APPROVED' ? 'Verified member' : user.value?.status === 'PENDING' ? 'Verification pending' : 'Verification under review');
const universityName = computed(() => {
  const value = user.value?.universityId;
  return typeof value === 'object' && value ? value.name : user.value?.universityName || '';
});
const programmeName = computed(() => {
  const value = user.value?.programmeId;
  return typeof value === 'object' && value ? value.name : user.value?.programmeName || '';
});
const memberSince = computed(() => user.value?.createdAt ? new Date(user.value.createdAt).toLocaleDateString(undefined, { month: 'long', year: 'numeric' }) : '—');
const memberId = computed(() => String(user.value?._id || user.value?.id || '').slice(-8).toUpperCase() || 'UNIVERSE');
const documentLabel = computed(() => String(user.value?.verificationDocumentType || 'Not specified').replace(/_/g, ' ').toLowerCase().replace(/^\w/, (c: string) => c.toUpperCase()));

const contactSupport = () => {
  window.location.href = 'mailto:support@medlabconvo.com?subject=UniVerse%20profile%20update';
};

onMounted(async () => {
  await fetchUserProfile();
  fetchStats();
});
</script>
