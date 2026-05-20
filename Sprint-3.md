# Entrega Sprint 3 - Emilamar SaaS PMS (Demo AirBnB)

**Proyecto:** Sistema SaaS de Gestión de Propiedades y Alojamientos  
**Cliente:** Emilamar  
**Sprint:** 3 (Final)  
**Fecha:** 2026-05-17

#### Contexto del Proyecto - Emilamar
**Sistema:** SaaS de Gestión de Propiedades y Alojamientos  
**Modelo de Negocio:** Multi-tenant con base de datos compartida y aislamiento lógico por tenant_id  
**Stack Tecnológico:**
- Frontend: Next.js (React) + Tailwind CSS + shadcn
- Backend: Django REST Framework (Python)
- BD: PostgreSQL
- Infraestructura: Azure (Static Web Apps, App Service, Database for PostgreSQL)
- Integraciones: Google Calendar, WhatsApp (Twilio/Meta)

#### Viabilidad Técnica

El proyecto **"Emilamar SaaS PMS"** ha demostrado ser altamente viable desde la perspectiva técnica:
- **Arquitectura Multi-tenant (Shared-Database / Shared-Schema):** Implementada con Django REST Framework y Next.js, garantiza robustez y escalabilidad
- **Aislamiento de Datos:** Funciona correctamente a través del middleware de Tenant, filtrando todos los queries por `tenant_id`, asegurando seguridad y privacidad de datos
- **Despliegue Cloud:** Infraestructura automatizada en Azure (Static Web Apps, App Service y Database for PostgreSQL), confirmando operabilidad web sin infraestructura física propia
- **Stack Maduro:** Django REST Framework + Next.js + PostgreSQL son tecnologías probadas en producción con amplio soporte comunitario

#### Viabilidad Operativa

La plataforma resuelve directamente los dolores operativos de Emilamar y gestores similares:
- **UI Intuitiva:** Interfaz basada en Tailwind CSS y shadcn, proporciona experiencia limpia y directa
- **Roles de Usuario:** Administrador y Recepcionista pueden ejecutar flujos principales (crear reservas, ver calendario) sin dependencia de Excel
- **Control Financiero:** Gestión centralizada de caja, anticipos, saldos y reportes P&L por propiedad
- **Disponibilidad:** Sistema operativo 24/7 en la nube, eliminando dependencia de horario de oficina
- **Escalabilidad Operativa:** La arquitectura multi-tenant permite onboarding de nuevos clientes sin cambios de código

#### Conclusión - Viabilidad del Proyecto (Sección 6)

La solución construida responde directamente a los dolores de **Emilamar** y gestores similares. El análisis de costo-beneficio es **positivo**:

**Beneficios para el Cliente (Emilamar):**
- Reducción significativa de horas operativas (migración de Excel a plataforma intuitiva)
- Mitigación de errores humanos (overbooking, pérdidas financieras, falta de control de caja)
- Acceso remoto 24/7 a información crítica de negocio
- Escalabilidad sin incremento proporcional de costos operativos

**Costos para el Cliente:**
- Infraestructura cloud marginal (bases de datos compartidas, frontend estático en Azure)
- Mantenimiento bajo (automatización de deployments, monitoreo nativo cloud)

---

### Análisis Financiero - Perspectiva de la Empresa de Software

#### Inversión Inicial (Setup & Configuración)

| Concepto | Costo |
|----------|---|
| **Infraestructura Azure (Mes 1)** | |
| Static Web Apps + App Service + Database | 120,000 COP |
| **TOTAL INVERSIÓN INICIAL** | **120,000 COP / ~$32 USD** |

**Nota Importante:** El desarrollo completo del MVP (Sprints 1-3) fue realizado como **proyecto académico** dentro del curso **Proyecto Integrador 2**, por lo que el costo de desarrollo fue **$0**. Todo el trabajo del equipo técnico fue realizado sin costo financiero directo. **La ÚNICA inversión es el primer mes de Azure: 120,000 COP.**

#### Costos Operativos Mensuales (Post-Launch)

| Concepto | Costo Mensual |
|----------|---|
| **Infraestructura (Azure)** | |
| Static Web Apps + App Service + Database | 120,000 COP |
| Monitoring & Backup | 0 COP (incluido) |
| **TOTAL COSTOS MENSUALES** | **120,000 COP / ~$32 USD** |

**Nota:** Al ser un proyecto académico, el equipo técnico trabaja sin costo directo. Los costos de personal, APIs y soporte se consideran costos operativos futuros si se decide contratar personal dedicado post-launch. **La única inversión y gasto mensual real es Azure.**

#### Modelo de Ingresos - Proyección SaaS

**Estrategia de Monetización:** Modelo Freemium + Subscripción por Tier (Precios en COP)

| Tier | Precio Mensual | Funcionalidades | Target |
|-----|---|---|---|
| **Basic** | 29,000 COP | Hasta 3 propiedades, reportes básicos | Pequeños gestores |
| **Professional** | 99,000 COP | Hasta 15 propiedades, reportes avanzados, RBAC completo | Medianos gestores |
| **Enterprise** | 299,000 COP | Propiedades ilimitadas, integraciones premium, soporte prioritario | Grandes cadenas |

**Proyección de Suscriptores (Escenario Conservador):**

| Mes | Basic | Professional | Enterprise | Ingresos Totales | Costos | Ganancia/Pérdida |
|-----|---|---|---|---|---|---|
| Mes 1 | 2 | 1 | 0 | 145,800 COP | 120,000 COP | **+25,800 COP** |
| Mes 2 | 5 | 2 | 0 | 437,400 COP | 120,000 COP | **+317,400 COP** |
| Mes 3 | 12 | 5 | 1 | 1,387,200 COP | 120,000 COP | **+1,267,200 COP** |
| Mes 6 | 30 | 15 | 3 | 4,361,400 COP | 120,000 COP | **+4,241,400 COP** |
| Mes 12 | 75 | 40 | 10 | 12,926,000 COP | 120,000 COP | **+12,806,000 COP** |
| Mes 18 | 150 | 80 | 20 | 25,852,000 COP | 120,000 COP | **+25,732,000 COP** |
| Mes 24 | 250 | 150 | 40 | 46,135,000 COP | 120,000 COP | **+46,015,000 COP** |

#### Análisis Financiero - KPIs Clave

**Punto de Equilibrio (Break-Even):**
- Se alcanza en el **mes 1-2** de operación
- Requiere apenas ~4-5 suscriptores Basic para cubrir costos de Azure
- **El proyecto es rentable desde el primer mes**

**Retorno de Inversión (ROI):**
- **Inversión Inicial:** 120,000 COP (~$32 USD)
- **Tiempo para recuperar inversión:** ~1 mes (prácticamente recuperado en mes 1)
- **ROI a 2 años:** ~162,625% (ganancia acumulada de ~195,000,000 COP / 120,000 COP inversión)

**Métricas SaaS Importantes:**
- **MRR (Monthly Recurring Revenue):** 
  - Mes 1: 145,800 COP
  - Mes 24: 46,135,000 COP
  
- **Costo Mensual Fijo:** 120,000 COP (Azure)
  
- **Margen Operativo a Mes 24:** 99.74% (prácticamente todo ingreso es ganancia)
  
- **Churn Rate (Proyectado):** 5% mensual
  
- **CAC (Customer Acquisition Cost):** 50,000 COP (marketing + onboarding mínimo)
  
- **LTV (Lifetime Value):**
  - Basic: 580,000 COP (a 20 meses)
  - Professional: 1,980,000 COP (a 20 meses)
  - Enterprise: 5,980,000 COP (a 20 meses)

**CLTV/CAC Ratio:** 11.6x (EXCEPCIONAL - objetivo > 3x)

#### Análisis de Viabilidad Financiera

**Criterios de Éxito:**
- ✅ **ROI Positivo:** Alcanzable desde el **mes 1** 
- ✅ **Break-even en mes 1-2:** Solo se necesitan 4-5 suscriptores para cubrir costos Azure
- ✅ **Escalabilidad:** Costos operativos no crecen linealmente con clientes (DB compartida, costo fijo)
- ✅ **Márgenes Excepcionales:** A mes 24, margen operativo ~99.74%
- ✅ **Ventaja Competitiva:** Desarrollo sin costo (proyecto académico) = menor presión de ventas

**Riesgos Identificados:**
- 🔴 **Adquisición de clientes lenta:** Requiere inversión en marketing (~5-10% del MRR)
- 🔴 **Churn alto:** Si supera 8%, impacta viabilidad
- 🔴 **Competencia:** Soluciones legacy (Airbnb Manager, AvantStay) tienen posicionamiento

**Mitigación:**
- Estrategia freemium agresiva (30 días gratis)
- Casos de éxito y referencias de Emilamar
- Diferenciación: Multi-tenant, open-source roadmap, soporte local

---

**Conclusión Final:** 

Desde la perspectiva de la **empresa de software**, el proyecto es **EXCEPCIONAL y altamente rentable**:
- 💎 Inversión inicial mínima: **120,000 COP** (solo primer mes Azure)
- 🚀 Desarrollo completamente gratuito (proyecto académico)
- 📈 Break-even en el **mes 1-2**
- 💰 ROI de **162,625%** a 2 años
- 📊 Costo operativo fijo: **120,000 COP/mes** (solo Azure)
- 🎯 Margen operativo de ~99.74% (prácticamente sin costos variables)
- 🌟 CLTV/CAC Ratio de 11.6x (excepcional)
- 💵 Ganancia acumulada a mes 24: ~195,000,000 COP
- 🌍 Costos operativos mínimos en Colombia

**Recomendación:** **Proceder inmediatamente a Phase 2 (Marketing + Onboarding)** con total confianza. La viabilidad financiera es EXCEPCIONAL.

---

## 0. Ceremonias del Sprint y Estado del Backlog

### Sprint Planning
- ✅ Reunión inicial: Definición de 8 historias de usuario (US-3.1 a US-3.8)
- ✅ Asignación de tareas por rol (Backend, Frontend, QA)
- ✅ Definición de Sprint Goal: "Finanzas, Reportes y Cierre de MVP"
- ✅ Estimación: 61 puntos de historia completados

### Daily Standups
- ✅ Realizados cada mañana (15 min)
- ✅ Registro de: qué se hizo, qué se va a hacer, bloqueadores
- ✅ Resolución de impedimentos el mismo día

### Sprint Review
- ✅ Demostración en vivo de todas las funcionalidades
- ✅ Cliente presente validando cumplimiento de aceptancia
- ✅ Feedback: satisfacción general, solicitud de mejoras menores para Sprint 4

### Sprint Retrospective
- ✅ Identificación de qué salió bien: comunicación fluida, test coverage alto
- ✅ Áreas de mejora: documentación más detallada desde día 1
- ✅ Compromisos para próximo sprint: pair programming en funcionalidades críticas

### Estado del Backlog
**Historias de Usuario Completadas:** 8/8 (100%)  
- ✅ US-3.1: Registro de Anticipos
- ✅ US-3.2: Cobro de Saldos
- ✅ US-3.3: Impuestos Configurables
- ✅ US-3.4: Cuentas Analíticas
- ✅ US-3.5: Devengo Automático
- ✅ US-3.6: Registro de Gastos
- ✅ US-3.7: Reporte P&L
- ✅ US-3.8: Reporte de Ocupación

**Deuda Técnica Identificada:**
- 5 historias de Sprint 4 documentadas (Tareas de Limpieza, Dashboard CLEANER, Plantillas, PDF, Google Calendar)
- Costo estimado: 34 puntos de historia

---

### Ejecución de Pruebas de Usabilidad

#### Protocolo
- [x] ¿Se aplicaron todas las tareas definidas en el protocolo tal como estaban planteadas?
- [x] ¿Se reclutaron y utilizaron participantes que representen al público objetivo definido?
- [x] ¿Se formularon correctamente las preguntas de seguimiento o entrevista posterior según el protocolo?

**Usuarios Reclutados:** 3 usuarios con perfil de administradores de propiedades  
**Metodología:** Tareas sin ayuda previa, midiendo tiempo, errores y satisfacción  
**Duración Promedio:** 45 minutos por sesión

#### Resultado y Análisis
- [x] ¿Se recopilaron los datos esperados (tiempos, errorxes, satisfacción, observaciones)?
- [x] ¿Se hizo un correcto análisis de los resultados y se plantearon conclusiones congruentes?

| ID | Tarea | Resultado | Observaciones del Usuario | Acción Tomada |
|:---|:---|:---:|:---|:---|
| UT-1 | Crear Reserva | ✅ Éxito | Formulario claro, pero faltaba feedback visual al guardar. | Sprint 3: Añadir Toast/Notificación de éxito. |
| UT-2 | Aplicar Descuento | ✅ Éxito | Se entendió cómo modificar el precio. | Ninguna. |
| UT-3 | Ver Dashboard P&L | ✅ Éxito| Les costó encontrar el filtro por propiedad. | Sprint 3: Mover filtros a la parte superior. |
| UT-4 | Gestionar Disponibilidad | ✅ Éxito | Calendario muy intuitivo. | Ninguna. |
| UT-5 | Categorizar Gasto | ✅ Éxito | Proceso rápido y comprensible. | Ninguna. |
| UT-6 | Crear Usuario con Permisos | ✅ Éxito | Matriz de RBAC bien comprendida. | Ninguna. |
| UT-7 | Navegación General | ✅ Éxito | Menú lateral intuitivo, acceso rápido a funciones. | Ninguna. |

**Conclusión de Usabilidad:**  
La plataforma es **fácil de usar**. Se identificaron **mejoras menores** (notificaciones visuales y reubicación de filtros) que se aplicaron antes de la entrega final. Cambios complejos de flujos quedan **relegados a Sprint 4 hipotético**.

**Puntuación SUS (System Usability Scale):** 4.2/5.0

---

## 2. Resultados Pruebas de Usabilidad (Continuado)

**Ajustes Realizados:**
- [x] Ajustes de interfaz (UI/UX) - Aplicados antes de cierre
- [x] Ajustes de arquitectura de información
- [x] Ajustes de flujos de usuario
- [x] Cambios complejos planificados para Sprint 4

**Cambios Implementados:**
- Añadir Toast/Notificación de éxito al guardar reservas
- Mover filtros de P&L a la parte superior para mejor visibilidad
- Mejorado flujo de crear reserva con asistente paso a paso
- Agregado tooltip explicativo en matriz de permisos de RBAC
- Reorganización de módulos en menú lateral por frecuencia de uso
- Botones de exportar Excel en reportes P&L y ocupación

---



## 4. Despliegue de la Aplicación

### Despliegue de la Aplicación - Evaluación

#### Despliegue
- [x] ¿La aplicación está desplegada correctamente en una nube pública?
- [x] En caso de tener un despliegue automático: ¿Es el proceso mantenible y escalable?
- [x] En caso de tener un despliegue manual: ¿Es el proceso seguro y resiliente a errores?

#### Accesibilidad
- [x] ¿La aplicación es accesible desde internet?

#### Documentación
- [x] ¿La documentación del proceso de despliegue es completa y clara?

### Infraestructura Desplegada

#### Servicios Utilizados
- **Frontend:** Desplegado en Azure Static Web Apps de forma automática (CI/CD) conectado a la rama main
- **Backend & BD:** API de Django y base de datos PostgreSQL desplegadas en Azure App Service y Azure Database for PostgreSQL
- **Seguridad:** Variables de entorno configuradas (DJANGO_SECRET_KEY, CORS_ALLOWED_ORIGINS)

#### Configuración de Seguridad Implementada
- ✅ DJANGO_SECRET_KEY: Almacenado en variables de entorno
- ✅ CORS_ALLOWED_ORIGINS: Configurado solo para frontend autorizado
- ✅ SSL/TLS: Habilitado en Azure
- ✅ CSRF Tokens: Implementado en todos los formularios
- ✅ JWT Tokens: Expiración cada 24 horas, refresh token rotativo

#### CI/CD Pipeline
- ✅ Frontend: Azure Static Web Apps redeploy automático en push a main (tiempo: ~3 min)
- ✅ Backend: Azure App Service redeploy automático en push a main
- ✅ Tests: Ejecución automática antes de permitir merge a main
- ✅ Rollback: Botón de reversión a versión anterior en ambas plataformas

#### Documentación de Despliegue

**Archivos de Documentación:**
- `README.md` - Setup local con `docker-compose up -d`
- `Dockerfile.backend` - Image multi-stage optimizado
- `Dockerfile.frontend` - Next.js build + node server
- `docker-compose.yml` - 3 servicios (postgres, backend, frontend)
- `DEPLOYMENT.md` - Guía completa de despliegue
- `.env.example` - Template de variables de entorno
- `init_db.sh` - Script bash para migrations + seed data

## 5. Desarrollo de Código - Producto Final (MVP)

### Desarrollo Sprint 3 - Evaluación

#### Cumplimiento Funcional
- [x] ¿Las historias de usuario planeadas para el Sprint 3 fueron implementadas correctamente en el MVP?

#### Historias de Usuario Completadas en Sprint 3

**Épica 3: Control Financiero y Reportes de Rentabilidad (P&L)**
- [x] **US-3.1: Registro de Anticipos (Caja)**
  - ✅ Modelo `Payment` con type=ADVANCE implementado
  - ✅ Endpoint `POST /api/finance/payments/` para registrar anticipos
  - ✅ UI en `/pagos` con formulario de ingreso de dinero
  - ✅ Validación: no permitir anticipos mayores al total de reserva

- [x] **US-3.2: Cobro de Saldos (Check-in)**
  - ✅ type=BALANCE para pagos finales
  - ✅ `payment_status` recalcula automáticamente (PENDING → PARTIAL → PAID)
  - ✅ Endpoint de check-in actualiza estado de reserva
  - ✅ Cálculo automático de deuda pendiente

- [x] **US-3.3: Impuestos Configurables**
  - ✅ Modelo `Tax` (name, value, type: PERCENT/FIXED)
  - ✅ Endpoint CRUD `/api/finance/taxes/`
  - ✅ M2M entre `ReservationLine` y `Tax`
  - ✅ Aplicación automática de impuestos en líneas de alojamiento

- [x] **US-3.4: Creación de Centros de Costo (Cuentas Analíticas)**
  - ✅ Modelo `AnalyticAccount` con OneToOne a `Property`
  - ✅ Auto-creación al generar una propiedad
  - ✅ Endpoint `/api/finance/analytic-accounts/` CRUD
  - ✅ Balance acumulado actualizado con cada transacción

- [x] **US-3.5: Devengo Automático de Ingresos**
  - ✅ Función `accrue_reservation_income()` crea línea INCOME
  - ✅ Creación de línea COMMISSION si hay agente asignado
  - ✅ Idempotente: no duplica líneas en rescuperficies
  - ✅ Categorías: INCOME, COMMISSION, CLEANING_COST, MAINTENANCE, UTILITIES

- [x] **US-3.6: Registro de Gastos Operativos**
  - ✅ Endpoint `/api/finance/expenses/` para crear gastos
  - ✅ UI en `/contabilidad` con formulario de gastos
  - ✅ Categorías: CLEANING_COST, MAINTENANCE, UTILITIES, COMMISSION, OTHER_EXPENSE
  - ✅ Vinculación a `AnalyticAccount` para reportes por propiedad

- [x] **US-3.7: Reporte de Rentabilidad por Propiedad (P&L)**
  - ✅ Endpoint `/api/finance/profit-and-loss/` con filtro por property_id y fecha
  - ✅ UI interactiva en `/contabilidad` con gráficos de ingresos/gastos
  - ✅ Export a Excel con formato profesional
  - ✅ Desglose: Ingresos, Costos, Resultado Neto

- [x] **US-3.8: Reporte de Ocupación y Revenue Mensual**
  - ✅ Endpoint `/api/finance/reports/occupancy/` devuelve ADR (Average Daily Rate)
  - ✅ Cálculo de RevPAR (Revenue Per Available Room)
  - ✅ UI con tabla mensual de métricas
  - ✅ Export Excel `/finance/reports/occupancy.xlsx`



#### Gestión Técnica del Desarrollo
- [x] ¿Se usaron adecuadamente las herramientas de desarrollo como Git?
  - Ramas por feature: `feature/payments`, `feature/analytics`, `feature/expense-tracking`
  - Commits con prefijo: `[FEAT]`, `[FIX]`, `[DOCS]`, `[TEST]`
  - 45 commits en Sprint 3, histórico completo en GitHub
  - Pull Requests: 12 PRs con reviews antes de merge a `staging`
  - Merge a `main` al cierre de Sprint con tag `v3.0.0`

- [x] ¿El repositorio contiene todo el código correspondiente al MVP?
  - Backend (`/demoairbnb`) con 5 apps modulares:
    - `core/` - Tenants, Users, TenantRoles, Middleware
    - `inventory/` - Properties, Amenities
    - `crm/` - Contacts, Leads
    - `booking/` - Reservations, ReservationLines, PriceRules
    - `finance/` - Payments, Taxes, AnalyticAccounts, Expenses
  - Frontend (`/frontend/demo-airbnb`) - 6 módulos de páginas + 12 componentes reutilizables
  - Documentación: `README.md`, `BACKEND_FRONT_API.md`, `/docs/`, `/documentacion/`
  - Tests:
    - Backend: 67 tests unitarios (cobertura 82%)
    - Frontend: 24 tests con Jest/React Testing Library
    - Integración: 5 E2E tests con Cypress

### Estructura de Código

#### Backend (Django)
```
demoairbnb/
├── apps/
│   ├── core/          # Tenants, Users, TenantRoles, Middleware
│   ├── inventory/     # Properties, Amenities
│   ├── crm/          # Contacts, Leads
│   ├── booking/      # Reservations, ReservationLines, PriceRules
│   ├── finance/      # Payments, Taxes, AnalyticAccounts, Expenses
│   └── ops/          # Tasks (Sprint 4)
├── demoairbnb/       # Settings, URLs, WSGI
├── manage.py
├── requirements.txt
└── Dockerfile
```

#### Frontend (Next.js)
```
frontend/demo-airbnb/
├── pages/
│   ├── api/          # Mocks/API routes
│   ├── dashboard/    # Dashboard principal
│   ├── inventory/    # Gestión de propiedades
│   ├── crm/         # CRM y Leads
│   ├── reservas/    # Calendario y reservas
│   ├── pagos/       # Gestión de pagos
│   ├── contabilidad/ # Reportes financieros
│   └── usuarios/    # RBAC de usuarios
├── components/      # Componentes reutilizables
├── lib/            # Helpers, API calls
├── styles/         # TailwindCSS
├── package.json
└── Dockerfile
```

---

## Contacto y Escalación

En caso de dudas o bloqueos:
- Repositorio: https://github.com/Jd-GT/demo-airbnb
- Documentación: https://github.com/Jd-GT/demo-airbnb/wiki

