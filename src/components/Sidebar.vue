<template>
  <aside :class="[
    'bg-white shadow-md z-40 md:relative md:translate-x-0 md:flex md:flex-col md:w-64',
    sidebarOpen ? 'fixed inset-y-0 left-0 w-64' : 'hidden md:block'
  ]">
    <!-- Logo -->
    <div class="p-5 border-b border-gray-200 flex items-center justify-center">
      <img src="/duplicationhublogo.jpeg" class="w-28 h-auto object-contain" />
    </div>

    <nav class="flex-1 px-4 py-6 space-y-2 overflow-y-auto">
  <!-- Dashboard -->
  <router-link to="/dashboard" class="flex items-center gap-3 px-4 py-2 rounded-md" :class="navLinkClass('/dashboard')">
    <i class="fas fa-home w-5"></i>
    <span>Dashboard</span>
  </router-link>

  <!-- Platforms -->
  <!-- <div>
    <button @click="toggleMenu('classes')" class="flex items-center justify-between w-full px-4 py-2 rounded-md" :class="menuButtonClass('classes')">
      <span class="flex items-center gap-3">
        <i class="fas fa-chalkboard-teacher w-5"></i> Platforms
      </span>
      <i :class="openMenu === 'classes' ? 'fas fa-chevron-up' : 'fas fa-chevron-down'"></i>
    </button>
    <div v-if="openMenu === 'classes'" class="pl-6 space-y-1 mt-1">
      <router-link to="/classes" class="flex items-center gap-2 px-2 py-1 rounded-md" :class="navLinkClass('/classes')">
        <i class="fas fa-list w-4"></i> Platforms List
      </router-link>
    </div>
  </div> -->
   <!-- Pages Manager -->
   <router-link to="/pages" class="flex items-center gap-3 px-4 py-2 rounded-md" :class="navLinkClass('/pages')">
    <i class="fas fa-copy w-5"></i>
    <span>Pages Manager</span>
  </router-link>

  <!-- Leads -->
  <router-link to="/leads" class="flex items-center gap-3 px-4 py-2 rounded-md" :class="navLinkClass('/leads')">
    <i class="fas fa-address-book w-5"></i>
    <span>Leads</span>
  </router-link>

  <!-- Referrers -->
  <router-link to="/referrers" class="flex items-center gap-3 px-4 py-2 rounded-md" :class="navLinkClass('/referrers')">
    <i class="fas fa-users w-5"></i>
    <span>Referrers</span>
  </router-link>

 

  <!-- Settings -->
  <router-link to="/settings" class="flex items-center gap-3 px-4 py-2 rounded-md" :class="navLinkClass('/settings')">
    <i class="fas fa-cogs w-5"></i>
    <span>Settings</span>
  </router-link>
</nav>

  </aside>
</template>

<script setup>
import { ref, watch } from 'vue'
import { useRoute } from 'vue-router'

defineProps({ sidebarOpen: Boolean })

const route = useRoute()
const openMenu = ref(null)

const toggleMenu = (menu) => {
  openMenu.value = openMenu.value === menu ? null : menu
}

watch(() => route.path, (path) => {
  if (path.startsWith('/classes')) {
    openMenu.value = 'classes'
  } else if (path.startsWith('/set-exam') || path.startsWith('/exams')) {
    openMenu.value = 'exams'
  } else if (path.startsWith('/teachers') || path.startsWith('/nurses')) {
    openMenu.value = 'staff'
  } else if (path.startsWith('/parents')) {
    openMenu.value = 'parent'
  } else if (path.startsWith('/new-admission')) {
    openMenu.value = 'admissions'
  } else if (path.startsWith('/students-medical')) {
    openMenu.value = 'medical'
  } else if (path.startsWith('/parents-events') || path.startsWith('/student-event-parent-consent')) {
    openMenu.value = 'notice-board'
  } else {
    openMenu.value = null
  }
}, { immediate: true })

const navLinkClass = (path) => {
  return route.path === path || route.path.startsWith(path)
    ? 'bg-green-600 text-white font-medium shadow-sm'
    : 'text-gray-700 hover:bg-green-100 hover:text-green-700 transition-colors duration-150'
}

const menuButtonClass = (menu) => {
  return openMenu.value === menu
    ? 'bg-green-100 text-green-700 font-medium'
    : 'text-gray-700 hover:bg-green-100 hover:text-green-700 transition-colors duration-150'
}
</script>
