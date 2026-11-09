<template>
  <div class="space-y-6">
    <!-- Encabezado de Sección -->
    <div class="bg-white p-5 rounded-xl border border-slate-200 shadow-xs flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4">
      <div>
        <h2 class="text-xl font-bold text-slate-800">Dotación de Herramientas y Relevo Técnico</h2>
        <p class="text-xs text-slate-500 mt-0.5">
          Control de kits de trabajo entregados a técnicos de soporte, asignación individual y auditoría de actas de relevo
        </p>
      </div>

      <div class="flex items-center space-x-2.5">
        <button
          @click="openAddToolModal"
          class="px-3.5 py-2 text-xs font-bold text-white bg-amber-600 hover:bg-amber-500 active:bg-amber-700 rounded-lg transition-colors shadow-xs flex items-center space-x-1.5"
        >
          <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4" />
          </svg>
          <span>Nueva Herramienta</span>
        </button>

        <span class="inline-flex items-center px-2.5 py-1 rounded-md text-xs font-medium bg-emerald-50 text-emerald-700 border border-emerald-200">
          <span class="w-1.5 h-1.5 rounded-full bg-emerald-500 mr-1.5 animate-pulse"></span>
          En Vivo (WebSocket Reverb)
        </span>
      </div>
    </div>

    <!-- Banner Toast de Notificación -->
    <div
      v-if="toastMsg"
      class="p-4 bg-emerald-50 border border-emerald-200 rounded-xl text-emerald-800 text-xs flex items-center justify-between shadow-xs"
    >
      <div class="flex items-center space-x-2">
        <svg class="w-4 h-4 text-emerald-600 shrink-0" fill="currentColor" viewBox="0 0 20 20">
          <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd" />
        </svg>
        <span class="font-medium">{{ toastMsg }}</span>
      </div>
      <button @click="toastMsg = ''" class="text-emerald-600 hover:text-emerald-800 font-bold">✕</button>
    </div>

    <!-- Métricas del Parque de Herramientas -->
    <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4">
      <div class="bg-white p-4 rounded-xl border border-slate-200 shadow-xs">
        <p class="text-[11px] font-bold text-slate-400 uppercase tracking-wider">Total Herramientas</p>
        <h4 class="text-2xl font-black text-slate-800 mt-1">{{ metrics.total }}</h4>
        <p class="text-[11px] text-slate-400 mt-0.5">Equipos de dotación activa</p>
      </div>

      <div class="bg-white p-4 rounded-xl border border-blue-100 shadow-xs">
        <div class="flex items-center justify-between">
          <p class="text-[11px] font-bold text-blue-600 uppercase tracking-wider">Asignadas en Patio</p>
          <span class="w-2 h-2 rounded-full bg-blue-500"></span>
        </div>
        <h4 class="text-2xl font-black text-blue-700 mt-1">{{ metrics.assigned }}</h4>
        <p class="text-[11px] text-blue-500 mt-0.5">En kits de técnicos de soporte</p>
      </div>

      <div class="bg-white p-4 rounded-xl border border-emerald-100 shadow-xs">
        <div class="flex items-center justify-between">
          <p class="text-[11px] font-bold text-emerald-600 uppercase tracking-wider">Disponibles en Bodega</p>
          <span class="w-2 h-2 rounded-full bg-emerald-500"></span>
        </div>
        <h4 class="text-2xl font-black text-emerald-700 mt-1">{{ metrics.available }}</h4>
        <p class="text-[11px] text-emerald-600 mt-0.5">Listas para asignación</p>
      </div>

      <div class="bg-white p-4 rounded-xl border border-rose-100 shadow-xs">
        <div class="flex items-center justify-between">
          <p class="text-[11px] font-bold text-rose-600 uppercase tracking-wider">Observadas / Taller</p>
          <span class="w-2 h-2 rounded-full bg-rose-500"></span>
        </div>
        <h4 class="text-2xl font-black text-rose-700 mt-1">{{ metrics.maintenance + metrics.lost }}</h4>
        <p class="text-[11px] text-rose-500 mt-0.5">{{ metrics.maintenance }} en mant. / {{ metrics.lost }} perdidas</p>
      </div>
    </div>

    <!-- Pestañas Principales: Inventario vs Actas de Relevo -->
    <div class="flex items-center space-x-2 border-b border-slate-200 pb-2">
      <button
        @click="activeTab = 'inventory'"
        class="px-4 py-2 text-xs font-bold rounded-lg transition-all flex items-center space-x-2"
        :class="activeTab === 'inventory' ? 'bg-amber-600 text-white shadow-xs' : 'text-slate-600 hover:bg-slate-100'"
      >
        <span>🧰 Inventario y Asignaciones ({{ toolsList.length }})</span>
      </button>

      <button
        @click="activeTab = 'handovers'"
        class="px-4 py-2 text-xs font-bold rounded-lg transition-all flex items-center space-x-2"
        :class="activeTab === 'handovers' ? 'bg-amber-600 text-white shadow-xs' : 'text-slate-600 hover:bg-slate-100'"
      >
        <span>📋 Actas de Relevo de Guardia ({{ handoversList.length }})</span>
      </button>
    </div>

    <!-- PESTAÑA 1: INVENTARIO DE HERRAMIENTAS -->
    <div v-if="activeTab === 'inventory'" class="space-y-4">
      <!-- Buscador y Filtros -->
      <div class="bg-white p-3.5 rounded-xl border border-slate-200 shadow-2xs flex flex-col sm:flex-row items-center justify-between gap-3">
        <div class="flex items-center gap-3 w-full sm:w-auto">
          <div class="relative w-full sm:w-80">
            <input
              v-model="searchTerm"
              type="text"
              placeholder="Buscar por código, nombre, serie o técnico..."
              class="w-full pl-9 pr-3.5 py-2 text-xs bg-slate-50 border border-slate-200 rounded-lg text-slate-800 placeholder-slate-400 focus:outline-none focus:border-amber-500 focus:bg-white transition-colors"
            />
            <svg class="w-4 h-4 text-slate-400 absolute left-3 top-2.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
            </svg>
          </div>

          <!-- Selector de Registros por Página -->
          <div class="flex items-center space-x-1.5 text-xs text-slate-500 shrink-0">
            <span class="hidden md:inline">Mostrar:</span>
            <select
              v-model.number="perPage"
              class="px-2 py-1.5 bg-slate-50 border border-slate-200 rounded-lg text-slate-700 font-semibold focus:outline-none focus:border-amber-500"
            >
              <option :value="10">10 / pág</option>
              <option :value="20">20 / pág</option>
              <option :value="30">30 / pág</option>
            </select>
          </div>
        </div>

        <!-- Filtro por Categoría -->
        <div class="flex items-center space-x-1.5 w-full sm:w-auto overflow-x-auto text-xs">
          <button
            @click="categoryFilter = 'all'"
            class="px-2.5 py-1 rounded-md font-semibold transition-colors shrink-0"
            :class="categoryFilter === 'all' ? 'bg-slate-900 text-white' : 'text-slate-600 hover:bg-slate-100'"
          >
            Todas
          </button>
          <button
            @click="categoryFilter = 'Diagnóstico'"
            class="px-2.5 py-1 rounded-md font-semibold transition-colors shrink-0"
            :class="categoryFilter === 'Diagnóstico' ? 'bg-indigo-600 text-white' : 'text-slate-600 hover:bg-slate-100'"
          >
            Diagnóstico
          </button>
          <button
            @click="categoryFilter = 'Eléctrica'"
            class="px-2.5 py-1 rounded-md font-semibold transition-colors shrink-0"
            :class="categoryFilter === 'Eléctrica' ? 'bg-amber-600 text-white' : 'text-slate-600 hover:bg-slate-100'"
          >
            Eléctrica
          </button>
          <button
            @click="categoryFilter = 'Mecánica'"
            class="px-2.5 py-1 rounded-md font-semibold transition-colors shrink-0"
            :class="categoryFilter === 'Mecánica' ? 'bg-sky-600 text-white' : 'text-slate-600 hover:bg-slate-100'"
          >
            Mecánica
          </button>
          <button
            @click="categoryFilter = 'Seguridad'"
            class="px-2.5 py-1 rounded-md font-semibold transition-colors shrink-0"
            :class="categoryFilter === 'Seguridad' ? 'bg-emerald-600 text-white' : 'text-slate-600 hover:bg-slate-100'"
          >
            Seguridad
          </button>
        </div>
      </div>

      <!-- Tabla de Herramientas -->
      <div class="bg-white rounded-xl border border-slate-200 shadow-2xs overflow-hidden">
        <div class="overflow-x-auto">
          <table class="w-full text-left text-xs">
            <thead class="bg-slate-50 border-b border-slate-200 text-slate-500 font-bold uppercase tracking-wider text-[10px]">
              <tr>
                <th class="py-3 px-4">Código</th>
                <th class="py-3 px-4">Herramienta / Marca & Modelo</th>
                <th class="py-3 px-4">Categoría</th>
                <th class="py-3 px-4">N° Serie</th>
                <th class="py-3 px-4">Asignación / Estado</th>
                <th class="py-3 px-4 text-right">Acción</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-slate-100">
              <tr v-if="paginatedTools.length === 0">
                <td colspan="6" class="py-8 text-center text-slate-400 italic">
                  No se encontraron herramientas con los filtros seleccionados.
                </td>
              </tr>
              <tr
                v-for="tool in paginatedTools"
                :key="tool.id"
                class="hover:bg-slate-50/80 transition-colors"
              >
                <!-- Código -->
                <td class="py-3 px-4 font-mono font-bold text-slate-800">
                  <span class="bg-slate-100 px-2 py-0.5 rounded border border-slate-200">
                    {{ tool.code }}
                  </span>
                </td>

                <!-- Nombre y Modelo -->
                <td class="py-3 px-4">
                  <div class="font-bold text-slate-800">{{ tool.name }}</div>
                  <div class="text-[10px] text-slate-400">{{ tool.brand_model || 'Genérico' }}</div>
                </td>

                <!-- Categoría -->
                <td class="py-3 px-4">
                  <span
                    class="px-2 py-0.5 rounded-full text-[10px] font-bold"
                    :class="getCategoryBadgeClass(tool.category)"
                  >
                    {{ tool.category }}
                  </span>
                </td>

                <!-- Serie -->
                <td class="py-3 px-4 font-mono text-[11px] text-slate-600">
                  {{ tool.serial_number || 'S/N' }}
                </td>

                <!-- Estado / Asignación -->
                <td class="py-3 px-4">
                  <div v-if="tool.status === 'assigned' && tool.active_assignment?.user" class="flex items-center space-x-1.5">
                    <span class="w-2 h-2 rounded-full bg-blue-500 shrink-0"></span>
                    <span class="font-bold text-blue-700">{{ tool.active_assignment.user.name }}</span>
                    <span class="text-[10px] text-slate-400">(Kit Técnico)</span>
                  </div>
                  <div v-else-if="tool.status === 'available'" class="flex items-center space-x-1.5">
                    <span class="w-2 h-2 rounded-full bg-emerald-500 shrink-0"></span>
                    <span class="font-semibold text-emerald-700">Disponible en Bodega</span>
                  </div>
                  <div v-else-if="tool.status === 'maintenance'" class="flex items-center space-x-1.5">
                    <span class="w-2 h-2 rounded-full bg-amber-500 shrink-0"></span>
                    <span class="font-semibold text-amber-700">En Reparación / Mantenimiento</span>
                  </div>
                  <div v-else class="flex items-center space-x-1.5">
                    <span class="w-2 h-2 rounded-full bg-rose-500 shrink-0"></span>
                    <span class="font-semibold text-rose-700">Faltante / Extraviada</span>
                  </div>
                </td>

                <!-- Acción -->
                <td class="py-3 px-4 text-right">
                  <button
                    @click="openAssignModal(tool)"
                    class="px-2.5 py-1 text-[11px] font-semibold text-amber-800 bg-amber-50 hover:bg-amber-100 rounded-md transition-colors border border-amber-200"
                  >
                    {{ tool.status === 'assigned' ? 'Reasignar →' : 'Asignar a Técnico +' }}
                  </button>
                </td>
              </tr>
            </tbody>
          </table>
        </div>

        <!-- Paginación de DataTable -->
        <div class="px-4 py-3 bg-slate-50 border-t border-slate-200 flex flex-col sm:flex-row items-center justify-between gap-3 text-xs text-slate-600">
          <div>
            Mostrando <strong>{{ toolStartIndex }}</strong> a <strong>{{ toolEndIndex }}</strong> de <strong>{{ filteredTools.length }}</strong> herramientas
          </div>

          <div class="flex items-center space-x-1">
            <button
              @click="currentPage = 1"
              :disabled="currentPage === 1"
              class="px-2.5 py-1 rounded border border-slate-200 bg-white font-semibold hover:bg-slate-100 disabled:opacity-40 disabled:cursor-not-allowed"
            >
              «
            </button>
            <button
              @click="currentPage--"
              :disabled="currentPage === 1"
              class="px-2.5 py-1 rounded border border-slate-200 bg-white font-semibold hover:bg-slate-100 disabled:opacity-40 disabled:cursor-not-allowed"
            >
              ‹
            </button>
            <span class="px-3 py-1 font-bold text-amber-700 bg-amber-50 rounded border border-amber-200">
              Página {{ currentPage }} de {{ totalPages }}
            </span>
            <button
              @click="currentPage++"
              :disabled="currentPage === totalPages"
              class="px-2.5 py-1 rounded border border-slate-200 bg-white font-semibold hover:bg-slate-100 disabled:opacity-40 disabled:cursor-not-allowed"
            >
              ›
            </button>
            <button
              @click="currentPage = totalPages"
              :disabled="currentPage === totalPages"
              class="px-2.5 py-1 rounded border border-slate-200 bg-white font-semibold hover:bg-slate-100 disabled:opacity-40 disabled:cursor-not-allowed"
            >
              »
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- PESTAÑA 2: HISTORIAL DE ACTAS DE RELEVO DE GUARDIA -->
    <div v-if="activeTab === 'handovers'" class="space-y-4">
      <div v-if="handoversList.length === 0" class="bg-white p-8 rounded-xl border border-slate-200 text-center text-slate-400 italic text-xs">
        No se han registrado actas de relevo de herramientas aún. Los técnicos de soporte las generan desde la app móvil al culminar su turno.
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
        <div
          v-for="h in handoversList"
          :key="h.id"
          class="bg-white rounded-xl border border-slate-200 p-4 shadow-xs space-y-3"
        >
          <div class="flex items-center justify-between">
            <div class="flex items-center space-x-2">
              <span class="w-8 h-8 rounded-lg bg-amber-100 text-amber-800 font-bold flex items-center justify-center text-xs">
                ACT-{{ h.id }}
              </span>
              <div>
                <p class="font-bold text-slate-800 text-xs">Relevo de Guardia • Turno {{ formatShift(h.shift) }}</p>
                <p class="text-[10px] text-slate-400">{{ formatDate(h.created_at) }}</p>
              </div>
            </div>

            <span
              class="px-2 py-0.5 rounded-full text-[10px] font-bold"
              :class="h.status === 'conforme' ? 'bg-emerald-100 text-emerald-800' : 'bg-rose-100 text-rose-800'"
            >
              {{ h.status === 'conforme' ? '✓ CONFORME' : '⚠️ OBSERVADO' }}
            </span>
          </div>

          <!-- Técnicos involucrados -->
          <div class="grid grid-cols-2 gap-2 text-[11px] bg-slate-50 p-2.5 rounded-lg border border-slate-100">
            <div>
              <p class="text-[10px] text-slate-400 uppercase font-semibold">Técnico Saliente</p>
              <p class="font-bold text-slate-800">{{ h.technician?.name || 'Técnico de Patio' }}</p>
            </div>
            <div>
              <p class="text-[10px] text-slate-400 uppercase font-semibold">Receptor / Supervisor</p>
              <p class="font-bold text-slate-800">{{ h.receiver?.name || 'Supervisor de Guardia' }}</p>
            </div>
          </div>

          <!-- Resumen de Herramientas -->
          <div class="flex items-center justify-between text-xs pt-1 border-t border-slate-100">
            <span class="text-slate-500 font-medium">Dotación revisada: <strong>{{ h.total_tools }} herramientas</strong></span>
            <div class="flex items-center space-x-2 text-[11px]">
              <span v-if="h.missing_count > 0" class="text-rose-600 font-bold">{{ h.missing_count }} Faltantes</span>
              <span v-if="h.damaged_count > 0" class="text-amber-600 font-bold">{{ h.damaged_count }} Dañadas</span>
              <span v-if="h.missing_count === 0 && h.damaged_count === 0" class="text-emerald-600 font-bold">100% Operativas</span>
            </div>
          </div>

          <!-- Notas -->
          <p v-if="h.notes" class="text-[11px] text-slate-600 italic bg-amber-50/50 p-2 rounded border border-amber-100">
            "{{ h.notes }}"
          </p>

          <!-- Botón Ver Firmas -->
          <div class="pt-2 flex justify-end">
            <button
              @click="openSignatureModal(h)"
              class="px-3 py-1.5 text-xs font-bold text-slate-700 bg-slate-100 hover:bg-slate-200 rounded-lg transition-colors flex items-center space-x-1"
            >
              <span>✍️ Ver Firmas Digitales</span>
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- MODAL 1: REGISTRAR NUEVA HERRAMIENTA -->
    <div
      v-if="isAddModalOpen"
      class="fixed inset-0 bg-slate-900/60 backdrop-blur-xs flex items-center justify-center p-4 z-50 animate-fade-in"
    >
      <div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-2xl border border-slate-100 space-y-4">
        <div class="flex items-center justify-between pb-3 border-b border-slate-100">
          <h3 class="font-bold text-slate-800 text-sm">Registrar Herramienta en Bodega</h3>
          <button @click="isAddModalOpen = false" class="text-slate-400 hover:text-slate-600 font-bold">✕</button>
        </div>

        <form @submit.prevent="submitAddTool" class="space-y-3 text-xs">
          <div>
            <label class="block font-semibold text-slate-700 mb-1">Código de Activo / Dotación *</label>
            <input
              v-model="newToolForm.code"
              type="text"
              required
              placeholder="Ej. HER-011"
              class="w-full px-3 py-2 bg-slate-50 border border-slate-200 rounded-lg text-slate-800 font-mono font-bold uppercase focus:outline-none focus:border-amber-500"
            />
          </div>

          <div>
            <label class="block font-semibold text-slate-700 mb-1">Nombre de la Herramienta *</label>
            <input
              v-model="newToolForm.name"
              type="text"
              required
              placeholder="Ej. Escáner de Baterías Digital"
              class="w-full px-3 py-2 bg-slate-50 border border-slate-200 rounded-lg text-slate-800 focus:outline-none focus:border-amber-500"
            />
          </div>

          <div class="grid grid-cols-2 gap-3">
            <div>
              <label class="block font-semibold text-slate-700 mb-1">Categoría *</label>
              <select
                v-model="newToolForm.category"
                class="w-full px-3 py-2 bg-slate-50 border border-slate-200 rounded-lg text-slate-800 font-semibold focus:outline-none focus:border-amber-500"
              >
                <option value="Diagnóstico">Diagnóstico</option>
                <option value="Eléctrica">Eléctrica</option>
                <option value="Mecánica">Mecánica</option>
                <option value="Seguridad">Seguridad</option>
                <option value="General">General</option>
              </select>
            </div>

            <div>
              <label class="block font-semibold text-slate-700 mb-1">N° de Serie</label>
              <input
                v-model="newToolForm.serial_number"
                type="text"
                placeholder="Ej. SN-88201"
                class="w-full px-3 py-2 bg-slate-50 border border-slate-200 rounded-lg text-slate-800 font-mono focus:outline-none focus:border-amber-500"
              />
            </div>
          </div>

          <div>
            <label class="block font-semibold text-slate-700 mb-1">Marca & Modelo</label>
            <input
              v-model="newToolForm.brand_model"
              type="text"
              placeholder="Ej. Fluke 115 True-RMS"
              class="w-full px-3 py-2 bg-slate-50 border border-slate-200 rounded-lg text-slate-800 focus:outline-none focus:border-amber-500"
            />
          </div>

          <div class="pt-3 flex items-center justify-end space-x-2">
            <button
              type="button"
              @click="isAddModalOpen = false"
              class="px-4 py-2 bg-slate-100 hover:bg-slate-200 text-slate-700 font-semibold rounded-lg transition-colors"
            >
              Cancelar
            </button>
            <button
              type="submit"
              :disabled="isSubmitting"
              class="px-4 py-2 bg-amber-600 hover:bg-amber-500 text-white font-bold rounded-lg transition-colors shadow-xs"
            >
              {{ isSubmitting ? 'Guardando...' : 'Guardar Herramienta' }}
            </button>
          </div>
        </form>
      </div>
    </div>

    <!-- MODAL 2: ASIGNAR HERRAMIENTA A TÉCNICO -->
    <div
      v-if="isAssignModalOpen"
      class="fixed inset-0 bg-slate-900/60 backdrop-blur-xs flex items-center justify-center p-4 z-50 animate-fade-in"
    >
      <div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-2xl border border-slate-100 space-y-4">
        <div class="flex items-center justify-between pb-3 border-b border-slate-100">
          <div>
            <h3 class="font-bold text-slate-800 text-sm">Asignar Dotación a Técnico</h3>
            <p class="text-[11px] text-slate-400">{{ selectedTool?.code }} - {{ selectedTool?.name }}</p>
          </div>
          <button @click="isAssignModalOpen = false" class="text-slate-400 hover:text-slate-600 font-bold">✕</button>
        </div>

        <form @submit.prevent="submitAssignTool" class="space-y-3 text-xs">
          <div>
            <label class="block font-semibold text-slate-700 mb-1">Colaborador / Técnico Responsable *</label>
            <select
              v-model="assignForm.user_id"
              required
              class="w-full px-3 py-2 bg-slate-50 border border-slate-200 rounded-lg text-slate-800 font-semibold focus:outline-none focus:border-amber-500"
            >
              <option value="" disabled>Seleccione un técnico...</option>
              <option v-for="user in techniciansList" :key="user.id" :value="user.id">
                {{ user.name }} ({{ user.role }})
              </option>
            </select>
          </div>

          <div>
            <label class="block font-semibold text-slate-700 mb-1">Observación o Número de Maletín</label>
            <input
              v-model="assignForm.notes"
              type="text"
              placeholder="Ej. Maletín N° 02 de soporte telemático"
              class="w-full px-3 py-2 bg-slate-50 border border-slate-200 rounded-lg text-slate-800 focus:outline-none focus:border-amber-500"
            />
          </div>

          <div class="pt-3 flex items-center justify-end space-x-2">
            <button
              type="button"
              @click="isAssignModalOpen = false"
              class="px-4 py-2 bg-slate-100 hover:bg-slate-200 text-slate-700 font-semibold rounded-lg transition-colors"
            >
              Cancelar
            </button>
            <button
              type="submit"
              :disabled="isSubmitting"
              class="px-4 py-2 bg-amber-600 hover:bg-amber-500 text-white font-bold rounded-lg transition-colors shadow-xs"
            >
              {{ isSubmitting ? 'Asignando...' : 'Confirmar Asignación' }}
            </button>
          </div>
        </form>
      </div>
    </div>

    <!-- MODAL 3: VISOR DE FIRMAS DIGITALES -->
    <div
      v-if="isSignatureModalOpen"
      class="fixed inset-0 bg-slate-900/60 backdrop-blur-xs flex items-center justify-center p-4 z-50 animate-fade-in"
    >
      <div class="bg-white rounded-2xl max-w-lg w-full p-6 shadow-2xl border border-slate-100 space-y-4">
        <div class="flex items-center justify-between pb-3 border-b border-slate-100">
          <div>
            <h3 class="font-bold text-slate-800 text-sm">Acta de Relevo Digital N° {{ selectedHandover?.id }}</h3>
            <p class="text-[11px] text-slate-400">Firmas biométricas registradas en patio</p>
          </div>
          <button @click="isSignatureModalOpen = false" class="text-slate-400 hover:text-slate-600 font-bold">✕</button>
        </div>

        <div class="grid grid-cols-2 gap-4">
          <!-- Firma Técnico Saliente -->
          <div class="border border-slate-200 rounded-xl p-3 bg-slate-50 text-center space-y-2">
            <p class="text-[10px] font-bold text-slate-500 uppercase tracking-wider">Firma Técnico Saliente</p>
            <div class="h-28 bg-white border border-slate-200 rounded-lg flex items-center justify-center overflow-hidden p-1">
              <img
                v-if="selectedHandover?.technician_signature_path"
                :src="selectedHandover.technician_signature_path"
                alt="Firma Técnico"
                class="max-h-full max-w-full object-contain"
              />
              <span v-else class="text-slate-400 italic text-[10px]">Sin firma gráfica</span>
            </div>
            <p class="font-bold text-slate-800 text-xs truncate">{{ selectedHandover?.technician?.name }}</p>
          </div>

          <!-- Firma Receptor -->
          <div class="border border-slate-200 rounded-xl p-3 bg-slate-50 text-center space-y-2">
            <p class="text-[10px] font-bold text-slate-500 uppercase tracking-wider">Firma Receptor / Supervisor</p>
            <div class="h-28 bg-white border border-slate-200 rounded-lg flex items-center justify-center overflow-hidden p-1">
              <img
                v-if="selectedHandover?.receiver_signature_path"
                :src="selectedHandover.receiver_signature_path"
                alt="Firma Receptor"
                class="max-h-full max-w-full object-contain"
              />
              <span v-else class="text-slate-400 italic text-[10px]">Sin firma gráfica</span>
            </div>
            <p class="font-bold text-slate-800 text-xs truncate">{{ selectedHandover?.receiver?.name || 'Supervisor' }}</p>
          </div>
        </div>

        <div class="pt-3 flex justify-end">
          <button
            @click="isSignatureModalOpen = false"
            class="px-4 py-2 bg-slate-800 hover:bg-slate-900 text-white font-bold rounded-lg text-xs"
          >
            Cerrar Visor
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted, watch } from 'vue'
import axios from 'axios'
import echo from '../../services/echo'

const activeTab = ref('inventory') // 'inventory' | 'handovers'
const toastMsg = ref('')
const searchTerm = ref('')
const categoryFilter = ref('all')
const perPage = ref(20)
const currentPage = ref(1)

const isAddModalOpen = ref(false)
const isAssignModalOpen = ref(false)
const isSignatureModalOpen = ref(false)
const isSubmitting = ref(false)

const selectedTool = ref(null)
const selectedHandover = ref(null)

const toolsList = ref([])
const handoversList = ref([])
const techniciansList = ref([])

const metrics = ref({
  total: 0,
  assigned: 0,
  available: 0,
  maintenance: 0,
  lost: 0,
})

const newToolForm = ref({
  code: '',
  name: '',
  category: 'Diagnóstico',
  brand_model: '',
  serial_number: '',
  notes: '',
})

const assignForm = ref({
  user_id: '',
  notes: '',
})

const fetchTools = async () => {
  try {
    const res = await axios.get('/api/v1/tools', { params: { per_page: 100 } })
    if (res.data.success) {
      toolsList.value = res.data.data
      if (res.data.metrics) metrics.value = res.data.metrics
    }
  } catch (err) {
    console.error('Error al cargar herramientas:', err)
  }
}

const fetchHandovers = async () => {
  try {
    const res = await axios.get('/api/v1/tools/handovers')
    if (res.data.success) {
      handoversList.value = res.data.data
    }
  } catch (err) {
    console.error('Error al cargar actas de relevo:', err)
  }
}

const fetchTechnicians = async () => {
  try {
    const res = await axios.get('/api/v1/admin/operators')
    if (res.data.success) {
      techniciansList.value = res.data.data
    }
  } catch {
    techniciansList.value = [
      { id: 5, name: 'Roberto Sánchez', role: 'technician' },
      { id: 2, name: 'Carlos Mendoza', role: 'supervisor' },
    ]
  }
}

const filteredTools = computed(() => {
  return toolsList.value.filter((t) => {
    if (categoryFilter.value !== 'all' && t.category !== categoryFilter.value) {
      return false
    }

    if (searchTerm.value) {
      const q = searchTerm.value.toLowerCase()
      const code = (t.code || '').toLowerCase()
      const name = (t.name || '').toLowerCase()
      const model = (t.brand_model || '').toLowerCase()
      const serial = (t.serial_number || '').toLowerCase()
      const tech = (t.active_assignment?.user?.name || '').toLowerCase()

      if (!code.includes(q) && !name.includes(q) && !model.includes(q) && !serial.includes(q) && !tech.includes(q)) {
        return false
      }
    }

    return true
  })
})

const totalPages = computed(() => Math.ceil(filteredTools.value.length / perPage.value) || 1)

const paginatedTools = computed(() => {
  const start = (currentPage.value - 1) * perPage.value
  return filteredTools.value.slice(start, start + perPage.value)
})

const toolStartIndex = computed(() => filteredTools.value.length === 0 ? 0 : (currentPage.value - 1) * perPage.value + 1)
const toolEndIndex = computed(() => Math.min(currentPage.value * perPage.value, filteredTools.value.length))

watch([searchTerm, categoryFilter, perPage], () => {
  currentPage.value = 1
})

const openAddToolModal = () => {
  newToolForm.value = {
    code: `HER-${String(toolsList.value.length + 1).padStart(3, '0')}`,
    name: '',
    category: 'Diagnóstico',
    brand_model: '',
    serial_number: '',
    notes: '',
  }
  isAddModalOpen.value = true
}

const openAssignModal = (tool) => {
  selectedTool.value = tool
  assignForm.value = {
    user_id: tool.active_assignment?.user?.id || '',
    notes: '',
  }
  isAssignModalOpen.value = true
}

const openSignatureModal = (handover) => {
  selectedHandover.value = handover
  isSignatureModalOpen.value = true
}

const submitAddTool = async () => {
  isSubmitting.value = true
  try {
    const res = await axios.post('/api/v1/tools', newToolForm.value)
    if (res.data.success) {
      isAddModalOpen.value = false
      toastMsg.value = `Herramienta ${res.data.data.name} registrada exitosamente.`
      fetchTools()
      setTimeout(() => { toastMsg.value = '' }, 5000)
    }
  } catch (err) {
    alert(err.response?.data?.message || 'Error al registrar herramienta.')
  } finally {
    isSubmitting.value = false
  }
}

const submitAssignTool = async () => {
  if (!selectedTool.value) return
  isSubmitting.value = true
  try {
    const res = await axios.post(`/api/v1/tools/${selectedTool.value.id}/assign`, assignForm.value)
    if (res.data.success) {
      isAssignModalOpen.value = false
      toastMsg.value = `Herramienta asignada correctamente.`
      fetchTools()
      setTimeout(() => { toastMsg.value = '' }, 5000)
    }
  } catch (err) {
    alert(err.response?.data?.message || 'Error al asignar herramienta.')
  } finally {
    isSubmitting.value = false
  }
}

const getCategoryBadgeClass = (category) => {
  switch (category) {
    case 'Diagnóstico': return 'bg-indigo-100 text-indigo-800'
    case 'Eléctrica': return 'bg-amber-100 text-amber-800'
    case 'Mecánica': return 'bg-sky-100 text-sky-800'
    case 'Seguridad': return 'bg-emerald-100 text-emerald-800'
    default: return 'bg-slate-100 text-slate-800'
  }
}

const formatShift = (shift) => {
  switch (shift) {
    case 'morning': return 'Mañana (07:00 - 15:00)'
    case 'afternoon': return 'Tarde (15:00 - 23:00)'
    case 'night': return 'Noche (23:00 - 07:00)'
    default: return shift
  }
}

const formatDate = (dateStr) => {
  if (!dateStr) return ''
  try {
    return new Date(dateStr).toLocaleString('es-PE', {
      day: '2-digit',
      month: 'short',
      year: 'numeric',
      hour: '2-digit',
      minute: '2-digit',
    })
  } catch {
    return dateStr
  }
}

onMounted(() => {
  fetchTools()
  fetchHandovers()
  fetchTechnicians()

  // Suscripción WebSocket a relevos de turno
  echo.channel('tool-handovers')
    .listen('.ToolHandoverCreated', () => {
      fetchHandovers()
      fetchTools()
      toastMsg.value = 'Se recibió una nueva acta de relevo de herramientas firmada en patio.'
      setTimeout(() => { toastMsg.value = '' }, 6000)
    })
})

onUnmounted(() => {
  echo.leaveChannel('tool-handovers')
})
</script>
