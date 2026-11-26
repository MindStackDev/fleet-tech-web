# Fleet Tech Web (Panel Administrativo)

Plataforma web administrativa para supervisores de taller y jefes de flota, conectada en tiempo real a [`fleet-tech-api`](../fleet-tech-api) mediante REST y WebSockets (Laravel Reverb).

---

## Stack Tecnológico Real

| Componente | Tecnología | Versión / Detalle |
| :--- | :--- | :--- |
| **Framework UI** | Vue 3 | `^3.5.13` (Composition API + `<script setup>`) |
| **Bundler** | Vite | `^6.0.7` |
| **Estado Global** | Pinia | `^2.3.0` |
| **Enrutamiento** | Vue Router | `^4.5.0` |
| **Estilos** | Tailwind CSS | `^3.4.17` |
| **HTTP Client** | Axios | `^1.7.9` |
| **Tiempo Real** | Laravel Echo + Pusher JS | Conexión a Laravel Reverb |
| **Iconos & QR** | Lucide Vue Next + QRCode | Generación de stickers QR para unidades |

---

## Estructura del Proyecto (`src/`)

```text
src/
├── api/client.js                  # Instancia Axios con Bearer Token
├── layouts/AdminLayout.vue        # Layout principal con sidebar de administración
├── router/index.js                # Rutas protegidas del panel admin
├── services/echo.js               # Cliente Laravel Echo para eventos en vivo
├── stores/                        # Pinia stores: auth, adminDaily, fleet, defects, telematics, operators
├── components/admin/              # Modales: VehicleModal, VehicleQrModal, TelematicsModal, TelematicsPingModal, AddStockItemModal, OperatorModal, ResolveDefectModal
└── views/
    ├── LoginView.vue
    └── admin/
        ├── DailyDashboardView.vue # Bitácora diaria de inspecciones y defectos
        ├── FleetView.vue          # Gestión de flota y generación de QR
        ├── DefectsView.vue        # Triage y resolución de defectos
        ├── TelematicsView.vue     # Inventario telemático, stock de bodega y diagnóstico ping
        ├── ToolsView.vue          # Dotación de herramientas y actas de relevo
        └── OperatorsView.vue      # Administración de operadores y técnicos
```

---

## Ejecución Local

```bash
npm install
npm run dev
```

* URL local por defecto: `http://localhost:5173/`
* Build de producción: `npm run build`
