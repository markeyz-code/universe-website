<template>
  <div>
    <!-- Hero Section -->
    <section class="brand-mesh py-24 relative overflow-hidden">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10 text-center">
        <h3 class="text-sm font-semibold text-brand tracking-wider uppercase mb-3">Community</h3>
        <h1 class="text-4xl md:text-5xl font-bold text-navy-950 mb-6">Build your network</h1>
        <p class="text-xl text-navy-500 max-w-2xl mx-auto mb-10">
          Connect with peers, search for mentors, and give or seek advice.
        </p>
        <div class="flex justify-center gap-4">
          <NuxtLink to="/register" class="bg-brand hover:bg-brand-700 text-white px-8 py-3 rounded-lg font-medium transition-colors">
            Join
          </NuxtLink>
          <NuxtLink to="/login" class="bg-white border border-navy-200 text-navy-700 hover:bg-[#F6F8FB] px-8 py-3 rounded-lg font-medium transition-colors">
            Explore
          </NuxtLink>
        </div>
      </div>
    </section>

    <!-- Alternating Features -->
    <section id="discussions" class="py-24 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-32">
        <!-- Feature 1 -->
        <div class="flex flex-col lg:flex-row items-center gap-16">
          <div class="lg:w-1/2">
            <span class="text-sm font-semibold text-navy-400 uppercase tracking-wider mb-2 block">01 Discussions</span>
            <h2 class="text-3xl font-bold text-navy-950 mb-4">Where ideas meet real experience</h2>
            <p class="text-lg text-navy-500 mb-8">
              Post questions, start debates, and learn from those further down their academic path. See what experts in Medical Laboratory science are talking about.
            </p>
            <NuxtLink to="/register" class="text-brand font-medium hover:text-brand-700 flex items-center gap-2">
              Browse <ArrowRight class="w-4 h-4" />
            </NuxtLink>
          </div>
          <div class="lg:w-1/2">
            <img src="/community_network.jpg" alt="Networking professionals" class="rounded-2xl shadow-xl w-full h-[400px] object-cover" />
          </div>
        </div>

        <!-- Feature 2 -->
        <div class="flex flex-col lg:flex-row-reverse items-center gap-16">
          <div class="lg:w-1/2">
            <span class="text-sm font-semibold text-navy-400 uppercase tracking-wider mb-2 block">02 Resources</span>
            <h2 class="text-3xl font-bold text-navy-950 mb-4">Access what others have built</h2>
            <p class="text-lg text-navy-500 mb-8">
              Find the guides and insider tips shared by the community. Build the path you want without reinventing the wheel.
            </p>
            <NuxtLink to="/register" class="text-brand font-medium hover:text-brand-700 flex items-center gap-2">
              Explore <ArrowRight class="w-4 h-4" />
            </NuxtLink>
          </div>
          <div class="lg:w-1/2">
            <img src="/documents_verify.jpg" alt="Resources and Guides" class="rounded-2xl shadow-xl w-full h-[400px] object-cover" />
          </div>
        </div>
      </div>
    </section>

    <!-- Announcements -->
    <section id="announcements" class="py-24 bg-white border-t border-navy-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="max-w-2xl mb-12">
          <span class="text-sm font-semibold text-brand tracking-wider uppercase">Announcements</span>
          <h2 class="text-3xl font-bold text-navy-950 mt-2">What’s happening in UniVerse</h2>
          <p class="text-navy-500 mt-3">Important community updates, application windows and new opportunities.</p>
        </div>
        <div class="grid gap-6 md:grid-cols-3">
          <NuxtLink to="/mentor-apply" class="group rounded-2xl border border-navy-100 bg-[#F7FAFC] p-6 transition hover:border-brand/40 hover:bg-white">
            <span class="text-[10px] font-extrabold uppercase tracking-[0.16em] text-brand">Mentors</span>
            <h3 class="mt-3 text-xl font-bold text-navy-950">Mentor applications are open</h3>
            <p class="mt-2 text-sm leading-relaxed text-navy-500">Experienced laboratory professionals and senior students can now apply to mentor the next generation.</p>
            <span class="mt-5 inline-flex items-center gap-1.5 text-sm font-bold text-brand">Apply to mentor <ArrowRight class="h-4 w-4" /></span>
          </NuxtLink>
          <NuxtLink to="/register" class="group rounded-2xl border border-navy-100 bg-[#F7FAFC] p-6 transition hover:border-brand/40 hover:bg-white">
            <span class="text-[10px] font-extrabold uppercase tracking-[0.16em] text-brand">Catalogue</span>
            <h3 class="mt-3 text-xl font-bold text-navy-950">300+ universities, one programme list</h3>
            <p class="mt-2 text-sm leading-relaxed text-navy-500">The university picker is searchable and Medical Laboratory Science now applies across every listed school.</p>
            <span class="mt-5 inline-flex items-center gap-1.5 text-sm font-bold text-brand">Search schools <ArrowRight class="h-4 w-4" /></span>
          </NuxtLink>
          <NuxtLink to="/register" class="group rounded-2xl border border-navy-100 bg-[#F7FAFC] p-6 transition hover:border-brand/40 hover:bg-white">
            <span class="text-[10px] font-extrabold uppercase tracking-[0.16em] text-brand">Verification</span>
            <h3 class="mt-3 text-xl font-bold text-navy-950">Plan-after-approval is live</h3>
            <p class="mt-2 text-sm leading-relaxed text-navy-500">Submit your school document first. Payment is only requested after the team approves your application.</p>
            <span class="mt-5 inline-flex items-center gap-1.5 text-sm font-bold text-brand">Apply now <ArrowRight class="h-4 w-4" /></span>
          </NuxtLink>
        </div>
      </div>
    </section>

    <!-- Events Section -->
    <section id="events" class="py-24 bg-[#F6F8FB]">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center mb-16">
          <span class="text-sm font-semibold text-brand tracking-wider uppercase">Community archive</span>
          <h2 class="text-3xl font-bold text-navy-950 mt-2">Past events &amp; highlights</h2>
          <p class="text-navy-500 mt-4">Recaps and recordings from recent UniVerse activities.</p>
        </div>

        <div class="grid md:grid-cols-3 gap-8">
          <!-- Event Card 1 -->
          <div class="bg-white rounded-xl shadow-sm border border-navy-100 overflow-hidden hover:shadow-md transition-shadow">
            <div class="h-48 bg-navy-100">
              <img src="/community_network.jpg" alt="Event" class="w-full h-full object-cover" />
            </div>
            <div class="p-6">
              <div class="flex items-center text-xs text-navy-400 mb-3 space-x-4">
                <span class="flex items-center"><Calendar class="w-4 h-4 mr-1"/> Oct 24, 2026</span>
                <span class="flex items-center"><Video class="w-4 h-4 mr-1"/> Virtual</span>
              </div>
              <h3 class="font-bold text-navy-950 mb-2">Market analysis masterclass</h3>
              <p class="text-sm text-navy-500 mb-4">Learn how the best trends are shifting and adapt your resume.</p>
              <NuxtLink to="/register" class="text-brand text-sm font-medium">RSVP &rarr;</NuxtLink>
            </div>
          </div>
          
          <!-- Event Card 2 -->
          <div class="bg-white rounded-xl shadow-sm border border-navy-100 overflow-hidden hover:shadow-md transition-shadow">
            <div class="h-48 bg-navy-100">
              <img src="/documents_verify.jpg" alt="Event" class="w-full h-full object-cover" />
            </div>
            <div class="p-6">
              <div class="flex items-center text-xs text-navy-400 mb-3 space-x-4">
                <span class="flex items-center"><Calendar class="w-4 h-4 mr-1"/> Nov 02, 2026</span>
                <span class="flex items-center"><MapPin class="w-4 h-4 mr-1"/> Abuja</span>
              </div>
              <h3 class="font-bold text-navy-950 mb-2">Speed networking session</h3>
              <p class="text-sm text-navy-500 mb-4">Connect with 20 experts across the country in one evening.</p>
              <NuxtLink to="/register" class="text-brand text-sm font-medium">RSVP &rarr;</NuxtLink>
            </div>
          </div>

          <!-- Event Card 3 -->
          <div class="bg-white rounded-xl shadow-sm border border-navy-100 overflow-hidden hover:shadow-md transition-shadow">
            <div class="h-48 bg-navy-100 bg-brand/10"></div>
            <div class="p-6">
              <div class="flex items-center text-xs text-navy-400 mb-3 space-x-4">
                <span class="flex items-center"><Calendar class="w-4 h-4 mr-1"/> Nov 15, 2026</span>
                <span class="flex items-center"><Video class="w-4 h-4 mr-1"/> Virtual</span>
              </div>
              <h3 class="font-bold text-navy-950 mb-2">Find your summer mentor</h3>
              <p class="text-sm text-navy-500 mb-4">Hear how top labs select their student groups and what they look for.</p>
              <NuxtLink to="/register" class="text-brand text-sm font-medium">RSVP &rarr;</NuxtLink>
            </div>
          </div>
        </div>
        
        <div class="text-center mt-10">
          <NuxtLink to="/dashboard/events" class="px-6 py-2 border border-navy-200 rounded-lg text-sm font-medium text-navy-700 hover:bg-navy-50">View events hub</NuxtLink>
        </div>
      </div>
    </section>

    <!-- Community Leaders -->
    <section class="py-24 bg-white border-t border-navy-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
        <span class="text-sm font-semibold text-brand tracking-wider uppercase">Leadership & Preceptors</span>
        <h2 class="text-3xl font-bold text-navy-950 mt-2 mb-16">Ecosystem Leadership Team</h2>
        
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8">
          <!-- Leader 1 -->
          <div class="bg-[#F6F8FB] rounded-2xl p-6 border border-navy-100 flex flex-col items-center hover:shadow-md transition-shadow">
            <div class="w-20 h-20 rounded-full bg-gradient-to-tr from-brand to-brand-500 text-white mb-4 flex items-center justify-center font-bold text-xl shadow-md border-2 border-white">
              MQ
            </div>
            <h4 class="font-bold text-navy-950 text-base">Marquis</h4>
            <p class="text-xs text-brand font-semibold mb-2">Platform & Community Lead</p>
            <p class="text-xs text-navy-500 leading-relaxed text-center">Architecting digital infrastructure and academic initiatives for MLS scholars across the federation.</p>
          </div>
          <!-- Leader 2 -->
          <div class="bg-[#F6F8FB] rounded-2xl p-6 border border-navy-100 flex flex-col items-center hover:shadow-md transition-shadow">
            <div class="w-20 h-20 rounded-full bg-gradient-to-tr from-brand to-brand-700 text-white mb-4 flex items-center justify-center font-bold text-xl shadow-md border-2 border-white">
              OM
            </div>
            <h4 class="font-bold text-navy-950 text-base">Oluwamuyiwa</h4>
            <p class="text-xs text-brand font-semibold mb-2">Clinical Operations & Preceptors</p>
            <p class="text-xs text-navy-500 leading-relaxed text-center">Coordinates clinical rotation partnerships, hospital preceptor standards, and mock oral examinations.</p>
          </div>
          <!-- Leader 3 -->
          <div class="bg-[#F6F8FB] rounded-2xl p-6 border border-navy-100 flex flex-col items-center hover:shadow-md transition-shadow">
            <div class="w-20 h-20 rounded-full bg-gradient-to-tr from-brand-700 to-brand text-white mb-4 flex items-center justify-center font-bold text-xl shadow-md border-2 border-white">
              MR
            </div>
            <h4 class="font-bold text-navy-950 text-base">Miracle</h4>
            <p class="text-xs text-brand font-semibold mb-2">Student Engagement Director</p>
            <p class="text-xs text-navy-500 leading-relaxed text-center">Curates interactive study webinars, campus ambassador chapters, and community study halls.</p>
          </div>
          <!-- Leader 4 -->
          <div class="bg-[#F6F8FB] rounded-2xl p-6 border border-navy-100 flex flex-col items-center hover:shadow-md transition-shadow">
            <div class="w-20 h-20 rounded-full bg-gradient-to-tr from-brand-600 to-brand text-white mb-4 flex items-center justify-center font-bold text-xl shadow-md border-2 border-white">
              OY
            </div>
            <h4 class="font-bold text-navy-950 text-base">Oyindamola</h4>
            <p class="text-xs text-brand font-semibold mb-2">Academic & Mentorship Lead</p>
            <p class="text-xs text-navy-500 leading-relaxed text-center">Oversees The Vault syllabus archives, practical bench guidelines, and 1-on-1 mentor pairings.</p>
          </div>
        </div>

        <div class="mt-16 bg-brand-50/60 rounded-2xl p-8 max-w-2xl mx-auto border border-brand-100">
          <h3 class="text-xl font-bold text-navy-950 mb-2">Contribute to UniVerse</h3>
          <p class="text-navy-500 text-xs mb-6 leading-relaxed">Are you a high-achieving MLS student, researcher, or senior scientist? Help mentor the next generation or become a campus coordinator.</p>
          <NuxtLink to="/contact" class="px-6 py-2.5 bg-brand text-white rounded-lg text-xs font-bold hover:bg-brand-700 transition-colors inline-block shadow-sm">Get in Touch with Leadership</NuxtLink>
        </div>
      </div>
    </section>

    <!-- Bottom CTA CTA -->
    <section class="bg-navy-950 py-24 relative overflow-hidden">
      <div class="max-w-4xl mx-auto px-4 text-center relative z-10">
        <h2 class="text-3xl md:text-5xl font-bold text-white mb-6">Ready to find your people?</h2>
        <p class="text-xl text-navy-300 mb-10">Join thousands of students building their studies today.</p>
        <NuxtLink to="/register" class="bg-white text-navy-950 px-8 py-4 rounded-lg font-bold hover:bg-navy-50 transition-colors inline-block">
          Join Now
        </NuxtLink>
      </div>
      <img src="/community_network.jpg" alt="Background" class="absolute inset-0 w-full h-full object-cover opacity-20 mix-blend-overlay" />
    </section>
  </div>
</template>

<script setup lang="ts">
import { useSeoMeta, useHead } from '#imports';
import { ArrowRight, Calendar, Video, MapPin } from 'lucide-vue-next';

useSeoMeta({ title: 'Community | UniVerse Ecosystem' });
useHead({ title: 'Community | UniVerse Ecosystem' });
</script>
