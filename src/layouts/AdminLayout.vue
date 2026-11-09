<template>
  <div class="h-screen bg-slate-100 flex flex-col md:flex-row overflow-hidden">
    <!-- Sidebar Navegación Lateral Fija -->
    <aside class="w-full md:w-64 md:h-screen bg-slate-900 text-slate-200 flex flex-col justify-between shrink-0 border-r border-slate-800 md:sticky md:top-0 z-30">
      <div class="p-5 border-b border-slate-800 flex items-center justify-between shrink-0">
        <div class="flex items-center space-x-3">
          <div class="w-9 h-9 rounded-lg bg-sky-500 flex items-center justify-center text-white font-bold text-lg shadow-md shadow-sky-500/20">
            FT
          </div>
          <div>
            <h1 class="text-base font-bold text-white tracking-tight">FleetTech</h1>
            <p class="text-xs text-sky-400 font-medium">Panel Administrativo</p>
          </div>
        </div>
      </div>

      <!-- Menú de Enlaces con scroll independiente si es necesario -->
      <nav class="p-4 space-y-1.5 flex-1 overflow-y-auto">
        <router-link
          to="/admin/dashboard"
          class="flex items-center space-x-3 px-3.5 py-2.5 rounded-lg text-sm font-medium transition-colors"
          :class="route.name === 'AdminDashboard' ? 'bg-sky-600 text-white shadow-sm' : 'text-slate-300 hover:bg-slate-800 hover:text-white'"
        >
          <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z" />
          </svg>
          <span>Actividad del Día</span>
        </router-link>

        <router-link
          to="/admin/operators"
          class="flex items-center space-x-3 px-3.5 py-2.5 rounded-lg text-sm font-medium transition-colors"
          :class="route.name === 'AdminOperators' ? 'bg-sky-600 text-white shadow-sm' : 'text-slate-300 hover:bg-slate-800 hover:text-white'"
        >
          <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4.354a4 4 0 110 5.292M15 21H3v-1a6 6 0 0112 0v1zm0 0h6v-1a6 6 0 00-9-5.197M13 7a4 4 0 11-8 0 4 4 0 018 0z" />
          </svg>
          <span>Personal de Patio</span>
        </router-link>

        <router-link
          to="/admin/fleet"
          class="flex items-center space-x-3 px-3.5 py-2.5 rounded-lg text-sm font-medium transition-colors"
          :class="route.name === 'AdminFleet' ? 'bg-sky-600 text-white shadow-sm' : 'text-slate-300 hover:bg-slate-800 hover:text-white'"
        >
          <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7h12m0 0l-4-4m4 4l-4 4m0 6H4m0 0l4 4m-4-4l4-4" />
          </svg>
          <span>Flota Vehicular (Patio)</span>
        </router-link>

        <router-link
          to="/admin/defects"
          class="flex items-center space-x-3 px-3.5 py-2.5 rounded-lg text-sm font-medium transition-colors"
          :class="route.name === 'AdminDefects' ? 'bg-sky-600 text-white shadow-sm' : 'text-slate-300 hover:bg-slate-800 hover:text-white'"
        >
          <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z" />
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
          </svg>
          <div class="flex items-center justify-between flex-1">
            <span>Defectos y Taller</span>
            <span class="w-2 h-2 rounded-full bg-rose-500"></span>
          </div>
        </router-link>

        <router-link
          to="/admin/telematics"
          class="flex items-center space-x-3 px-3.5 py-2.5 rounded-lg text-sm font-medium transition-colors"
          :class="route.name === 'AdminTelematics' ? 'bg-teal-600 text-white shadow-sm' : 'text-slate-300 hover:bg-slate-800 hover:text-white'"
        >
          <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 3v2m6-2v2M9 19v2m6-2v2M5 9H3m2 6H3m18-6h-2m2 6h-2M7 19h10a2 2 0 002-2V7a2 2 0 00-2-2H7a2 2 0 00-2 2v10a2 2 0 002 2zM9 9h6v6H9V9z" />
          </svg>
          <div class="flex items-center justify-between flex-1">
            <span>Hardware Telemático</span>
            <span class="w-2 h-2 rounded-full bg-teal-400"></span>
          </div>
        </router-link>

        <router-link
          to="/admin/tools"
          class="flex items-center space-x-3 px-3.5 py-2.5 rounded-lg text-sm font-medium transition-colors"
          :class="route.name === 'AdminTools' ? 'bg-amber-600 text-white shadow-sm' : 'text-slate-300 hover:bg-slate-800 hover:text-white'"
        >
          <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10" />
          </svg>
          <div class="flex items-center justify-between flex-1">
            <span>Kits y Herramientas</span>
            <span class="w-2 h-2 rounded-full bg-amber-400"></span>
          </div>
        </router-link>
      </nav>

      <!-- Perfil y Botón de Salir SIEMPRE VISIBLE Y FIJO ABAJO -->
      <div class="p-3.5 border-t border-slate-800/80 bg-slate-950/80 shrink-0">
        <div class="flex items-center justify-between gap-2 p-2 rounded-xl bg-slate-900/90 border border-slate-800 shadow-2xs">
          <div class="flex items-center space-x-2.5 min-w-0">
            <div class="w-8 h-8 rounded-lg bg-sky-500/20 text-sky-400 font-bold flex items-center justify-center text-xs shrink-0 border border-sky-400/30">
              AD
            </div>
            <div class="min-w-0">
              <p class="text-xs font-bold text-white truncate">{{ authStore.user?.name || 'Administrador' }}</p>
              <span class="inline-block px-1.5 py-0.2 rounded text-[9px] font-bold bg-sky-950 text-sky-400 border border-sky-800">
                ADMIN CENTRAL
              </span>
            </div>
          </div>
          <button
            @click="handleLogout"
            title="Cerrar sesión del sistema"
            class="px-2.5 py-1.5 text-xs font-bold text-rose-400 hover:text-white bg-rose-500/10 hover:bg-rose-600 rounded-lg transition-all flex items-center space-x-1 shrink-0 border border-rose-500/20 shadow-xs"
          >
            <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 16l4-4m0 0l-4-4m4 4H7m6 4v1a3 3 0 01-3 3H6a3 3 0 01-3-3V7a3 3 0 013-3h4a3 3 0 013 3v1" />
            </svg>
            <span>Salir</span>
          </button>
        </div>
      </div>
    </aside>

    <!-- Área de Contenido Principal con Scroll Independiente -->
    <div class="flex-1 flex flex-col min-w-0 h-screen overflow-hidden">
      <!-- Barra Superior Fija -->
      <header class="bg-white border-b border-slate-200 px-6 py-3.5 flex items-center justify-between shadow-xs shrink-0">
        <div>
          <span class="text-xs font-semibold uppercase tracking-wider text-slate-400">Portal de Control</span>
          <h2 class="text-base font-bold text-slate-800">{{ currentTitle }}</h2>
        </div>
        <div class="flex items-center space-x-3">
          <div class="text-right hidden sm:block">
            <p class="text-xs font-medium text-slate-700">{{ authStore.user?.company?.name || 'TransAndina Logistics S.A.C.' }}</p>
            <p class="text-[11px] text-slate-400">RUC: {{ authStore.user?.company?.tax_id || '20601234567' }}</p>
          </div>
        </div>
      </header>

      <!-- Vista de Rutas Hijas con Scroll Vertical Fluido -->
      <main class="flex-1 p-6 overflow-y-auto">
        <router-view />
      </main>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { useAuthStore } from '../stores/auth'

const route = useRoute()
const router = useRouter()
const authStore = useAuthStore()

const currentTitle = computed(() => {
  switch (route.name) {
    case 'AdminDashboard':
      return 'Bitácora & Resumen Operativo Diario'
    case 'AdminOperators':
      return 'Directorio y Registro de Operadores'
    case 'AdminFleet':
      return 'Monitoreo de Flota en Patio'
    case 'AdminDefects':
      return 'Triage de Defectos y Taller Mecánico'
    case 'AdminTelematics':
      return 'Hardware Telemático & Dispositivos de Flota'
    case 'AdminTools':
      return 'Kits de Herramientas & Relevo de Guardia Técnica'
    default:
      return 'Panel de Administración'
  }
})

const handleLogout = () => {
  authStore.logout()
  router.push({ name: 'Login' })
}
</script>
