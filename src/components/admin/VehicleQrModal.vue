<template>
  <div v-if="isOpen" class="fixed inset-0 z-50 overflow-y-auto bg-slate-900/60 backdrop-blur-xs flex items-center justify-center p-4 animate-fade-in">
    <div class="bg-white rounded-2xl max-w-md w-full shadow-2xl border border-slate-200 overflow-hidden transform transition-all">
      <!-- Modal Header -->
      <div class="px-6 py-4 bg-slate-900 text-white flex items-center justify-between">
        <div class="flex items-center space-x-2.5">
          <div class="w-8 h-8 rounded-lg bg-sky-500/20 border border-sky-400/40 flex items-center justify-center text-sky-400">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v1m6 11h2m-6 0h-2v4m0-11v3m0 0h.01M12 12h4.01M16 20h4M4 12h4m12 0h.01M5 8h2a1 1 0 001-1V5a1 1 0 00-1-1H5a1 1 0 00-1 1v2a1 1 0 001 1zm12 0h2a1 1 0 001-1V5a1 1 0 00-1-1h-2a1 1 0 00-1 1v2a1 1 0 001 1zM5 20h2a1 1 0 001-1v-2a1 1 0 00-1-1H5a1 1 0 00-1 1v2a1 1 0 001 1z" />
            </svg>
          </div>
          <div>
            <h3 class="text-sm font-bold tracking-tight">Sticker QR de Identificación</h3>
            <p class="text-[11px] text-slate-400">Para control físico de patio y escaneo móvil</p>
          </div>
        </div>
        <button
          @click="close"
          class="text-slate-400 hover:text-white transition-colors p-1 rounded-lg hover:bg-slate-800"
        >
          <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>

      <!-- Sticker Card (Printable Area) -->
      <div class="p-6">
        <div
          id="printable-sticker"
          class="bg-white border-2 border-slate-900 rounded-xl p-5 text-center shadow-xs relative overflow-hidden"
        >
          <!-- Badge Header -->
          <div class="flex items-center justify-between border-b border-slate-200 pb-3 mb-4">
            <div class="text-left">
              <span class="text-[10px] font-black tracking-widest text-sky-700 uppercase">FLEET-TECH</span>
              <p class="text-[9px] font-bold text-slate-400 tracking-wider">CONTROL DE PATIO</p>
            </div>
            <span class="text-[10px] font-bold px-2 py-0.5 rounded bg-slate-100 text-slate-700 font-mono">
              ID: #{{ vehicle.id }}
            </span>
          </div>

          <!-- Placa en Grande -->
          <div class="inline-block bg-slate-900 text-white font-mono font-black text-2xl px-5 py-1.5 rounded-lg tracking-widest shadow-xs mb-3">
            {{ vehicle.plate_number }}
          </div>

          <!-- QR Code Canvas / Img -->
          <div class="flex justify-center my-3">
            <div class="p-2.5 bg-white border border-slate-300 rounded-xl shadow-xs">
              <img
                v-if="qrDataUrl"
                :src="qrDataUrl"
                :alt="`Código QR de ${vehicle.plate_number}`"
                class="w-48 h-48 object-contain"
              />
              <div v-else class="w-48 h-48 flex items-center justify-center text-slate-400 text-xs">
                Generando QR...
              </div>
            </div>
          </div>

          <!-- Datos Operativos del Sticker -->
          <div class="space-y-1 text-xs text-slate-700 mt-2">
            <p class="font-bold text-slate-900">{{ vehicle.brand }} {{ vehicle.model }} <span v-if="vehicle.year">({{ vehicle.year }})</span></p>
            <p class="text-[11px] text-slate-500 font-medium">
              Ubicación: <span class="font-bold text-sky-700">{{ vehicle.specs?.bahia_asignada || 'Patio General' }}</span>
            </p>
            <p v-if="vehicle.vin" class="text-[10px] text-slate-400 font-mono">
              VIN: {{ vehicle.vin }}
            </p>
          </div>

          <!-- Leyenda de Uso -->
          <div class="mt-4 pt-3 border-t border-dashed border-slate-200">
            <p class="text-[10px] text-slate-500 font-semibold tracking-tight">
              📲 Escanear con la App Móvil para Checklist, Ficha e Historial
            </p>
          </div>
        </div>

        <!-- Botones de Acción -->
        <div class="mt-5 grid grid-cols-2 gap-3">
          <button
            @click="printSticker"
            class="px-4 py-2.5 bg-slate-900 hover:bg-slate-800 text-white text-xs font-bold rounded-lg transition-colors flex items-center justify-center space-x-2 shadow-xs"
          >
            <svg class="w-4 h-4 text-sky-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 17h2a2 2 0 002-2v-4a2 2 0 00-2-2H5a2 2 0 00-2 2v4a2 2 0 002 2h2m2 4h6a2 2 0 002-2v-4a2 2 0 00-2-2H9a2 2 0 00-2 2v4a2 2 0 002 2zm8-12V5a2 2 0 00-2-2H9a2 2 0 00-2 2v4h10z" />
            </svg>
            <span>Imprimir Sticker</span>
          </button>

          <button
            @click="downloadQrPng"
            class="px-4 py-2.5 bg-sky-600 hover:bg-sky-500 text-white text-xs font-bold rounded-lg transition-colors flex items-center justify-center space-x-2 shadow-xs"
          >
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4" />
            </svg>
            <span>Descargar PNG</span>
          </button>
        </div>

        <!-- Copiar Código Payload -->
        <div class="mt-3 text-center">
          <button
            @click="copyPayload"
            class="text-[11px] font-semibold text-slate-500 hover:text-sky-600 transition-colors inline-flex items-center space-x-1"
          >
            <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z" />
            </svg>
            <span>{{ copied ? '¡Código copiado!' : `Código: ${qrPayload}` }}</span>
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue'
import QRCode from 'qrcode'

const props = defineProps({
  isOpen: {
    type: Boolean,
    default: false,
  },
  vehicle: {
    type: Object,
    required: true,
  },
})

const emit = defineEmits(['close'])

const qrDataUrl = ref('')
const copied = ref(false)

const qrPayload = computed(() => {
  if (!props.vehicle || !props.vehicle.plate_number) return ''
  return `FT-VEH-${props.vehicle.plate_number}`
})

const generateQr = async () => {
  if (!qrPayload.value) return
  try {
    qrDataUrl.value = await QRCode.toDataURL(qrPayload.value, {
      width: 320,
      margin: 1,
      color: {
        dark: '#0f172a',
        light: '#ffffff',
      },
      errorCorrectionLevel: 'H',
    })
  } catch (err) {
    // Fallback a API pública si hubiera alguna incidencia
    qrDataUrl.value = `https://api.qrserver.com/v1/create-qr-code/?size=300x300&data=${encodeURIComponent(qrPayload.value)}`
  }
}

watch(
  () => props.isOpen,
  (val) => {
    if (val) {
      copied.value = false
      generateQr()
    }
  },
  { immediate: true }
)

const close = () => {
  emit('close')
}

const copyPayload = () => {
  if (navigator.clipboard) {
    navigator.clipboard.writeText(qrPayload.value)
    copied.value = true
    setTimeout(() => { copied.value = false }, 2500)
  }
}

const downloadQrPng = () => {
  if (!qrDataUrl.value) return
  const a = document.createElement('a')
  a.href = qrDataUrl.value
  a.download = `QR-${props.vehicle.plate_number}.png`
  document.body.appendChild(a)
  a.click()
  document.body.removeChild(a)
}

const printSticker = () => {
  const printWindow = window.open('', '_blank', 'width=600,height=700')
  if (!printWindow) return

  printWindow.document.write(`
    <!DOCTYPE html>
    <html>
      <head>
        <title>Sticker QR - ${props.vehicle.plate_number}</title>
        <style>
          @page { size: auto; margin: 10mm; }
          body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            margin: 0;
            display: flex;
            align-items: center;
            justify-content: center;
            min-height: 100vh;
            background: #fff;
          }
          .sticker {
            width: 320px;
            border: 3px solid #0f172a;
            border-radius: 14px;
            padding: 18px;
            text-align: center;
          }
          .brand {
            font-size: 11px;
            font-weight: 900;
            letter-spacing: 2px;
            color: #0369a1;
            margin: 0;
          }
          .sub {
            font-size: 9px;
            color: #64748b;
            font-weight: 700;
            margin: 2px 0 12px 0;
          }
          .plate {
            background: #0f172a;
            color: #ffffff;
            font-family: monospace;
            font-size: 24px;
            font-weight: 900;
            letter-spacing: 3px;
            padding: 6px 16px;
            border-radius: 8px;
            display: inline-block;
            margin-bottom: 12px;
          }
          .qr img {
            width: 190px;
            height: 190px;
          }
          .info {
            font-size: 12px;
            font-weight: 700;
            color: #1e293b;
            margin-top: 8px;
          }
          .bay {
            font-size: 11px;
            color: #0369a1;
            font-weight: 700;
            margin-top: 2px;
          }
          .footer {
            margin-top: 12px;
            padding-top: 8px;
            border-top: 1px dashed #cbd5e1;
            font-size: 9px;
            color: #64748b;
            font-weight: 600;
          }
        </style>
      </head>
      <body>
        <div class="sticker">
          <p class="brand">FLEET-TECH</p>
          <p class="sub">CONTROL DE PATIO</p>
          <div class="plate">${props.vehicle.plate_number}</div>
          <div class="qr">
            <img src="${qrDataUrl.value}" />
          </div>
          <div class="info">${props.vehicle.brand} ${props.vehicle.model} (${props.vehicle.year || 2024})</div>
          <div class="bay">Bahía: ${props.vehicle.specs?.bahia_asignada || 'Patio General'}</div>
          <div class="footer">Escanear con App Móvil para Checklist e Historial</div>
        </div>
        <script>
          window.onload = function() {
            window.print();
            window.onafterprint = function() { window.close(); }
          }
        <\/script>
      </body>
    </html>
  `)
  printWindow.document.close()
}
</script>
