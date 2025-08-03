<template>
  <div class="p-6 space-y-8 bg-gray-50 min-h-screen">
    <!-- Dashboard Widgets Grid -->
    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-8">
      <!-- Total Leads -->
      <div class="bg-white border border-gray-200 rounded-lg shadow-md p-6 flex flex-col">
        <div class="flex items-center gap-3 mb-3">
          <i class="fas fa-user-plus text-green-600 text-3xl"></i>
          <h5 class="text-2xl font-semibold text-gray-900">Total Leads</h5>
        </div>
        <p class="text-4xl font-extrabold text-gray-800">{{ dashboard.totalLeads }}</p>
      </div>

      <!-- Unique Referrers -->
      <div class="bg-white border border-gray-200 rounded-lg shadow-md p-6 flex flex-col">
        <div class="flex items-center gap-3 mb-3">
          <i class="fas fa-users text-blue-600 text-3xl"></i>
          <h5 class="text-2xl font-semibold text-gray-900">Unique Referrers</h5>
        </div>
        <p class="text-4xl font-extrabold text-gray-800">{{ dashboard.totalReferrers }}</p>
      </div>

      <!-- Top Performing Page -->
      <div class="bg-white border border-gray-200 rounded-lg shadow-md p-6 flex flex-col">
        <div class="flex items-center gap-3 mb-3">
          <i class="fas fa-chart-line text-yellow-600 text-3xl"></i>
          <h5 class="text-2xl font-semibold text-gray-900">Top Performing Page</h5>
        </div>
        <p class="text-lg text-gray-700 font-medium">{{ dashboard.topPage }}</p>
      </div>

      <!-- Most Recent Lead -->
      <div class="bg-white border border-gray-200 rounded-lg shadow-md p-6 flex flex-col">
        <div class="flex items-center gap-3 mb-3">
          <i class="fas fa-clock text-purple-600 text-3xl"></i>
          <h5 class="text-2xl font-semibold text-gray-900">Latest Lead</h5>
        </div>
        <div class="space-y-1 text-gray-700 text-sm">
          <p><span class="font-semibold">Name:</span> {{ dashboard.recentLead?.name }}</p>
          <p><span class="font-semibold">Referrer:</span> {{ dashboard.recentLead?.ref }}</p>
          <p><span class="font-semibold">Page:</span> {{ dashboard.recentLead?.page }}</p>
        </div>
      </div>
    </div>

    <!-- Activity Feed -->
    <div class="bg-white border border-gray-200 rounded-lg shadow-md">
      <div class="flex items-center justify-between px-6 py-4 border-b border-gray-100">
        <h2 class="text-xl font-semibold text-gray-900 flex items-center gap-2">
          <i class="fas fa-bolt text-orange-500"></i> Recent Activity
        </h2>
        <button 
          class="text-sm font-medium text-blue-600 hover:text-blue-800 transition"
          @click="refreshFeed"
          aria-label="Refresh Activity Feed"
        >
          Refresh
        </button>
      </div>
 <ul class="max-h-96 overflow-y-auto divide-y divide-gray-100 px-6 py-4">
  <li v-for="(activity, index) in dashboard.recentActivity" :key="index" class="py-4 flex items-start gap-4">
    <!-- Placeholder Circle Icon -->
    <div class="flex-shrink-0 w-10 h-10 rounded-full bg-gray-200 flex items-center justify-center text-gray-700 font-bold text-lg shadow-inner">
      {{ activity.name?.charAt(0).toUpperCase() || '?' }}
    </div>

    <div class="flex-1">
      <p class="text-gray-800 mb-1">
        <span class="font-semibold">{{ activity.name }}</span>
        joined via
        <span class="font-medium text-blue-600">{{ activity.page }}</span>
        using ref
        <span class="text-green-600 font-semibold">{{ activity.ref }}</span>
      </p>
      <p class="text-gray-500 text-xs mb-3">{{ activity.timestamp }}</p>

      <!-- Action Buttons -->
      <div class="flex flex-wrap gap-3 text-sm">
        <button
          @click="viewLead(activity)"
          class="text-blue-600 hover:underline flex items-center gap-1"
          type="button"
        >
          <i class="fas fa-eye"></i> View Lead
        </button>

        <a
          :href="`https://wa.me/${formatPhone(activity.whatsapp)}`"
          target="_blank"
          rel="noopener"
          class="text-green-600 hover:underline flex items-center gap-1"
        >
          <i class="fab fa-whatsapp"></i> WhatsApp
        </a>

        <a
          :href="`mailto:${activity.email}`"
          class="text-purple-600 hover:underline flex items-center gap-1"
        >
          <i class="fas fa-envelope"></i> Email
        </a>

        <button
          @click="copyReferralLink(activity)"
          class="text-gray-600 hover:underline flex items-center gap-1"
          type="button"
        >
          <i class="fas fa-copy"></i> Copy Link
        </button>
      </div>
    </div>
  </li>

  <li v-if="!dashboard.recentActivity.length" class="text-center text-gray-400 py-8">
    No recent activity
  </li>
</ul>

    </div>

    <Classes />
  </div>
</template>


<script setup>
import { onMounted, ref } from 'vue';
import api from '../api';

const dashboard = ref({
  totalLeads: 0,
  totalReferrers: 0,
  topPage: 'page2 (AI Tools)',
  recentLead: {
    name: 'Puleng D.',
    ref: 'thabo',
    page: 'page2'
  },
  recentActivity: [
    {
      name: 'Puleng D.',
      ref: 'thabo',
      page: 'page2 (AI Tools)',
      timestamp: 'July 26, 2025 - 2:45 PM'
    },
    {
      name: 'James K.',
      ref: 'zanele',
      page: 'page1 (General Opportunity)',
      timestamp: 'July 26, 2025 - 1:10 PM'
    },
    {
      name: 'Aisha N.',
      ref: 'musa',
      page: 'page4 (Networkers Help)',
      timestamp: 'July 25, 2025 - 5:23 PM'
    }
  ]
});

async function fetchDashboard() {
  try {
    const dashboardres = await api.get(`/admin/get-dashboard`);
    dashboard.value = dashboardres?.data || dashboard.value; // fallback to dummy if null
    console.log(dashboardres, "dashboardres.value");
  } catch (error) {
    console.error('Failed to load dashboard data:', error);
  }
}

function refreshFeed() {
  fetchDashboard();
}

function viewLead(activity) {
  alert(`Viewing details for lead: ${activity.name}`);
  // TODO: Replace with modal or navigation to lead detail page
}

function formatPhone(phone) {
  // Simple cleanup: remove non-digits for WhatsApp URL
  return phone ? phone.replace(/\D/g, '') : '';
}

function copyReferralLink(activity) {
  const link = `https://www.MyTeamFunnel.com/${activity.page}?ref=${activity.ref}&join=YOUR_JOIN_LINK`;
  navigator.clipboard.writeText(link)
    .then(() => alert('Referral link copied to clipboard!'))
    .catch(() => alert('Failed to copy link.'));
}


onMounted(() => {
  fetchDashboard();
});
</script>


  