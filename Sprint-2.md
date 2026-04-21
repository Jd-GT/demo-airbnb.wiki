# Resumen Ejecutivo

---

# 1. Caso de Negocio V2

## 1. Problema y Oportunidad

### 1.1 Contexto Actual

La empresa **Emilamar** (gestora de propiedades de alquiler vacacional en el Caribe colombiano) enfrenta actualmente los siguientes dolores operacionales:

| Problema | Impacto | Solución Actual |
|----------|---------|-----------------|
| **Gestión manual en Excel** | Inconsistencias, errores de cálculo, pérdida de información | Hojas de cálculo desorganizadas |
| **Falta de control de caja** | No sabe cuánto ha recaudado ni quién le debe dinero | Registros manuales en libreta |
| **Sin visibilidad financiera** | No conoce cuál propiedad es rentable | Reportes trimestrales estimados |
| **Integración manual con OTAs** | Riesgo de doble-booking, ocupación incorrecta | Revisión manual de Airbnb/Booking |
| **Comunicación reactiva** | Pierde oportunidades de venta, servicio deficiente | WhatsApp directo a clientes |
| **Falta de reportes claros** | Imposible analizar tendencias ni tomar decisiones basadas en datos | Cálculos manuales mensuales |

### 1.2 Oportunidad de Negocio

Existe un **nicho de mercado sin cubrir** en Latinoamérica:
- Herramientas PMS actuales (Lodgify, BookingSync) son caras ($50-150 USD/mes) y genéricas
- Pequeños/medianos managers no pueden pagar esas tarifas
- **Solución: Plataforma SaaS especializada, económica y multi-tenant** que sirva a múltiples Emilamares con la misma infraestructura, reduciendo costos significativamente

---

## 2. Solución y Producto

### 2.1 Descripción del Producto

**"Emilamar SaaS PMS"** es una **Plataforma de Gestión de Propiedades (Property Management System)** basada en cloud, diseñada para:
- ✅ Centralizar el inventario de propiedades, reservas y clientes
- ✅ Automatizar cálculos de precios dinámicos y descuentos
- ✅ Generar reportes financieros en tiempo real (P&L por propiedad)
- ✅ Automatizar confirmaciones por Email y WhatsApp
- ✅ Sincronizar disponibilidad con Airbnb y Booking.com
- ✅ Gestionar cobros, anticipos y saldos de forma centralizada

### 2.2 Arquitectura Técnica

| Componente | Tecnología | Función |
|-----------|-----------|---------|
| **Frontend** | Next.js (React) + TailwindCSS | Dashboard intuitivo, calendario visual |
| **Backend** | Django REST Framework (Python) | API REST, motor de precios, lógica de negocio |
| **BD** | PostgreSQL (AWS RDS) | Almacenamiento transaccional seguro |
| **Hosting** | Vercel + Render.com | Escalable, costo bajo, SLA 99.5% |
| **Integraciones** | Twilio (WhatsApp), SendGrid (Email), iCal APIs | Comunicación automatizada |

### 2.3 Modelo de Arquitectura (SaaS Multi-Tenant)

La solución utiliza una **arquitectura multi-tenant** con aislamiento de datos:
- **Un** servidor backend y **una** base de datos PostgreSQL
- Todos los clientes (Tenants) usan la misma infraestructura
- **Aislamiento garantizado:** cada Tenant solo ve sus datos (filtro por `tenant_id` obligatorio en todos los queries)
- **Ventaja:** costos operacionales divididos entre 10-100+ clientes, permitiendo precios competitivos

### 2.4 Funcionalidades Clave (MVP V2)

| Módulo | Funcionalidades |
|--------|-----------------|
| **Inventario** | Crear propiedades, amenities, gestionar disponibilidad |
| **Booking & Pricing** | Crear reservas, precios dinámicos, descuentos, validar overbooking |
| **CRM** | Base unificada de huéspedes, leads, seguimiento |
| **Finance** | P&L por propiedad, categorización de gastos, reportes por canal |
| **Operaciones** | Tareas de limpieza, notificaciones automáticas, auditoría |
| **Comunicación** | Email automático 24h antes, confirmación por WhatsApp, plantillas |

---

## 3. Mercado y Clientes

### 3.1 Target Market

| Segmento | Descripción | Tamaño Potencial |
|----------|-------------|------------------|
| **Anfitriones Independientes** | Dueños de 1-5 propiedades en plataformas (Airbnb, Booking) | 50,000+ en Colombia |
| **Pequeños Property Managers** | Empresas como Emilamar con 5-20 propiedades | 5,000+ en Colombia |
| **Agencias Inmobiliarias** | Que ofrecen alquiler vacacional como servicio | 2,000+ en Colombia |
| **Hoteles Boutique** | Pequeños hoteles que necesitan gestión flexible | 1,000+ en Colombia |

**Mercado Inicial:** Región Caribe colombiana (Cartagena, Santa Marta, San Andrés) + eventual expansión a Bogotá, Medellín

### 3.2 Cliente Pilot: Emilamar

**Perfil:**
- 📍 **Ubicación:** Caribe colombiano
- 🏢 **Tamaño:** 8-12 propiedades
- 👥 **Equipo:** 4 personas (administrador, 2 agentes de reserva, 1 recepcionista)
- 💼 **Ingresos Mensuales:** ~$15,000-20,000 USD (estimado)
- 🎯 **Necesidad Crítica:** Automatizar gestión de reservas, reportes financieros claros

### 3.3 Propuesta de Valor

| Para Emilamar (Cliente) | Beneficio |
|------------------------|-----------|
| Reducción de tiempo operativo | De 15-20 hrs/semana en Excel → 2-3 hrs/semana en plataforma |
| Visibilidad financiera | Saber exactamente qué propiedad gana/pierde dinero en real-time |
| Menos errores | Sistema previene overbooking, calcula precios automáticamente |
| Escalabilidad | Puede agregar nuevas propiedades sin complejidad adicional |
| Costo bajo | $7 USD/mes (vs. $50-150 con Lodgify) |

### 3.4 Modelo de Negocio (SaaS)

```
Revenue Model: Freemium + Tiered Pricing

NIVEL GRATUITO
├─ 1 propiedad
├─ Hasta 10 reservas/mes
└─ Reportes básicos
   → Objetivo: Product-Market Fit con Emilamar

NIVEL STARTER ($29 USD/mes)
├─ Hasta 5 propiedades
├─ Unlimited reservas
├─ Precios dinámicos
├─ Reportes completos
└─ Support por email
   → Rentable para anfitriones independientes

NIVEL PROFESSIONAL ($79 USD/mes)
├─ Hasta 15 propiedades
├─ API para integraciones custom
├─ WhatsApp + Email automático
├─ Análisis avanzado
└─ Support prioritario
   → Target: Property managers como Emilamar

NIVEL ENTERPRISE (Custom)
├─ Ilimitado
├─ Integraciones personalizadas
├─ Onboarding dedicado
└─ Support 24/7
   → Futuro: Hoteles y grandes operadores
```

### 3.5 Proyección Financiera (24 meses)

| Métrica | Mes 3 | Mes 6 | Mes 12 | Mes 24 |
|---------|-------|-------|--------|--------|
| **Clientes Activos** | 3 | 8 | 25 | 75 |
| **ARR (Annual Recurring Revenue)** | $432 | $1,440 | $7,200 | $27,000 |
| **Costos Operacionales Mensuales** | $400 | $600 | $800 | $1,200 |
| **Ganancia Mensual** | -$36 | $40 | $400 | $1,050 |

---

# 1. Caso de Negocio V2

## 4. Finanzas

### 4.1 Presupuesto Pre-Operación

Inversión en infraestructura y herramientas para el desarrollo del producto:

| RUBROS | UNIDAD | COSTO UNITARIO | CANTIDAD | SUBTOTAL |
|--------|--------|-----------------|----------|----------|
| **INFRAESTRUCTURA EN LA NUBE** | | | | |
| Vercel (Next.js Frontend) | Mes | $0 (Free) | 4 | $0 |
| Render.com (Django Backend) | Mes | $7 USD | 4 | $28 USD |
| Supabase (PostgreSQL - Free Tier) | Mes | $0 (Free) | 4 | $0 |
| **Subtotal Hosting** | | | | **$28 USD** |
| **SERVICIOS EXTERNOS** | | | | |
| SendGrid (Email - Free Plan) | Mes | $0 | 4 | $0 |
| Twilio (WhatsApp API) | Trimestre | $15 USD | 1 | $15 USD |
| **Subtotal Servicios** | | | | **$15 USD** |
| **DOMINIO Y CERTIFICADOS** | | | | |
| Dominio .com | Año | $12 USD | 1 | $12 USD |
| SSL Certificate (Let's Encrypt) | Año | $0 | 1 | $0 |
| **Subtotal Dominio** | | | | **$12 USD** |
| **HERRAMIENTAS DE DESARROLLO** | | | | |
| GitHub (Gratis estudiantes) | Año | $0 | 1 | $0 |
| GitHub Actions CI/CD | Año | $0 | 1 | $0 |
| Figma (Diseño - Free plan) | Año | $0 | 1 | $0 |
| Postman (API Testing - Free) | Año | $0 | 1 | $0 |
| **Subtotal Dev Tools** | | | | **$0 USD** |
| **CONTINGENCIA (10%)** | | | | **$7 USD** |
| | | | | |
| **TOTAL PRESUPUESTO PRE-OPERACIÓN** | | | | **$62 USD** |

**Equivalente en COP:** ~$260,400 COP  
**Horas de Desarrollo (Aporte Académico):** 4 personas × 4 meses × 160 hrs/mes = 2,560 horas (~$128,000 USD valor de mercado)

---

### 4.2 Presupuesto de la Operación

Una vez completado el desarrollo (Post-Sprint 3), Emilamar debe mantener la infraestructura y las operaciones.

#### 4.2.1 Costos Fijos (Mensuales)

| RUBRO | VALOR MENSUAL |
|-------|----------------|
| Render.com (Django Backend) | $7 USD |
| Supabase (PostgreSQL - upgradeable a $25 Pro si crece) | $0-25 USD |
| Twilio (WhatsApp estimado para 50-100 mensajes) | $50 USD |
| Sentry (Monitoring - Free o $29 Pro) | $0-29 USD |
| Contractor Dev (5 hrs/mes para mantenimiento) | $250 USD |
| Dominio | $1 USD |
| **TOTAL COSTOS FIJOS MENSUALES** | **$308-362 USD** |

**Equivalente en COP:** ~$1.3M-1.5M COP/mes

---

#### 4.2.2 Costos Variables (Por cliente / propiedad adicional)

| RUBRO | COSTO |
|-------|--------|
| Almacenamiento adicional (Supabase) | $0.05 USD / GB |
| SMS/WhatsApp enviados | Variable (Twilio) |
| Emails transaccionales | Incluido (SendGrid free) |
| Payment Processing (Stripe) | 2.9% + $0.30 USD por transacción |
| **Costo promedio por propiedad activa** | **$10-20 USD/mes** |

---

## 5. Riesgos

### 5.1 Inventario de Riesgos

Riesgos identificados durante el desarrollo y operación del proyecto:

| Código | Riesgo | Descripción | Tipo |
|--------|--------|-------------|------|
| **R1** | Falla de Infraestructura Cloud | Downtime en Render.com o Supabase interrumpiendo servicio | Técnico |
| **R2** | Pérdida de Datos | Fallo en respaldo causando pérdida de información de cliente | Técnico |
| **R3** | Breach de Seguridad | Acceso no autorizado a datos de reservas o pagos | Seguridad |
| **R4** | Delays en Desarrollo | Incapacidad de completar funcionalidades en Sprint 2 | Proyecto |
| **R5** | Incompatibilidad OTA | Cambios en APIs de Airbnb/Booking rompen integración | Técnico |
| **R6** | Insatisfacción Cliente Piloto | Emilamar rechaza plataforma o solicita cambios masivos | Negocio |
| **R7** | Escalabilidad BD | Sistema no escala con >50k registros, queries lentas | Técnico |
| **R8** | Rotación de Personal | Abandono de miembro clave del equipo | Recursos |
| **R9** | Cambios Regulatorios | Nueva normativa colombiana (DIAN, RNT) requiere cambios | Regulatorio |
| **R10** | Deuda Técnica | Decisiones rápidas generan código técnico difícil de mantener | Proyecto |

---

### 5.2 Matriz de Probabilidad e Impacto

Ubicación de riesgos en matriz para priorización:

```
                    IMPACTO
              Despreciable | Marginal | Moderado | Crítico | Catastrófico
PROBABILIDAD
Seguro                               R2:EXTREMO              R3:EXTREMO
Muy Probable        R5:ALTO     R4:ALTO    R7:ALTO           R1:EXTREMO
Posible         R9:MODERADO R8:MODERADO R6:ALTO              R7:ALTO
Poco Probable   R10:BAJO    R10:BAJO    R10:MODERADO
Raro                                        
```

**Riesgos EXTREMOS (Prioridad 1):** R1, R2, R3  
**Riesgos ALTOS (Prioridad 2):** R4, R6, R7

---

### 5.3 Matriz RACI

Responsabilidades para actividades clave de gestión de riesgos:

| Actividad de Gestión de Riesgos | Product Owner | Scrum Master | Tech Lead | Stakeholders |
|----------------------------------|---------------|--------------|-----------|--------------|
| **1. Identificar riesgos** | A | R | C | I |
| **2. Analizar probabilidad/impacto** | A | R | C | I |
| **3. Priorizar riesgos** | R | A | C | I |
| **4. Diseñar estrategia mitigación** | C | R | A | I |
| **5. Ejecutar controles** | I | A | R | C |
| **6. Monitorear indicadores** | I | A | R | C |
| **7. Comunicar status** | A | R | I | I |
| **8. Escalación riesgos críticos** | A | R | C | R |

**(R)esponsible, (A)ccountable, (C)onsulted, (I)nformed**

---

### 5.4 Estrategias de Mitigación

#### Riesgos EXTREMOS

| Código | Riesgo | Estrategia de Mitigación | Responsable | Timeline |
|--------|--------|--------------------------|-------------|----------|
| **R1** | Falla Infraestructura | • Health checks cada 30s • RTO < 5 min • SLA 99.5% • Monitoreo con Sentry | Tech Lead | Sprint 2 W2 |
| **R2** | Pérdida de Datos | • Backups diarios en Supabase • Geo-redundancia • Test restauración semanal • Documentar RPO/RTO | Tech Lead | Sprint 2 W1 |
| **R3** | Breach Seguridad | • Encrypt at-rest + in-transit (TLS 1.3) • WAF (Cloudflare) • OWASP scanning (SonarQube) • Incident response playbook | Security Lead | Sprint 2 W3 |

#### Riesgos ALTOS

| Código | Riesgo | Estrategia de Mitigación | Responsable |
|--------|--------|--------------------------|-------------|
| **R4** | Delays Desarrollo | • Sprint planning (buffer 15%) • Priorización MoSCoW • Daily standups • Scope cuts autorizados | Scrum Master |
| **R6** | Insatisfacción Cliente | • Demo presencial c/2 semanas • Feedback loop 48h • Roadmap compartido • Success manager dedicado | Product Owner |
| **R7** | Escalabilidad BD | • Índices en tenant_id, reservation_id • Monitoreo query performance • Read replicas • Load test 1000 usuarios | Tech Lead |

---

# 2. Desarrollo MVP V2

## Sprint 2 - User Stories Implementadas

### Módulo: Booking (Pricing & Reservations)

| ID | Título | Descripción | Criterios de Aceptación | Prioridad | Story Points | Status |
|----|--------|-------------|----------------------|-----------|--------------|--------|
| **US-2.1.1** | Precios Dinámicos Básicos | Como anfitrión, quiero aplicar tarifa base por propiedad y ajustes por temporada para maximizar ingresos | • Tarifa base configurable por propiedad • Factor multiplicador por rango de fecha • Cálculo correcto en quote • 5 escenarios testeados | HIGH | 8 | ✅ |
| **US-2.1.2** | Gestión de Descuentos | Como anfitrión, quiero ofrecer descuentos por largo de estancia sin afectar margen | • UI para definir descuentos (% o fijo) • Aplicación automática en quote • No aplica si margen < 20% • Auditoría de descuentos | HIGH | 5 | ✅ |
| **US-2.1.3** | Validación Disponibilidad Avanzada | Como sistema, debo prevenir doble-booking y gestionar blockers manuales | • Query filtra reservas + blockers • Crear/editar/delete blocker • UI calendar muestra blockers • Notificación si conflicto | HIGH | 5 | ✅ |
| **US-2.1.4** | Gestión Estados Reserva | Como anfitrión, quiero transicionar reservas (PENDING→CONFIRMED→CHECKED_IN→COMPLETED→CANCELLED) | • Estados permitidos documentados • Transiciones validadas • Campos condicionados • Historial de cambios | MEDIUM | 5 | ✅ |

### Módulo: Finance (P&L & Reporting)

| ID | Título | Descripción | Criterios de Aceptación | Prioridad | Story Points | Status |
|----|--------|-------------|----------------------|-----------|--------------|--------|
| **US-2.2.1** | P&L por Centro de Costo (Propiedad) | Como anfitrión, quiero ver ingresos netos y gastos por propiedad para entender rentabilidad | • Dashboard P&L por propiedad • Ingresos: reservas confirmadas • Egresos: comisiones, limpieza, mantenimiento • Período seleccionable • Exportar CSV/PDF | HIGH | 13 | ✅ |
| **US-2.2.2** | Categorización Auto de Gastos | Como sistema, debo auto-categorizar gastos (limpieza, mantenimiento, impuestos, servicios) | • Crear/editar categorías • POST para registrar gasto • Sugerencias auto-categorización • Override por usuario | MEDIUM | 8 | ✅ |
| **US-2.2.3** | Reportes Ingresos por Canal | Como anfitrión, quiero ver qué canal genera más ingresos (Airbnb, Booking, venta directa) | • Pie chart ingresos por canal • Tabla: volumen, ticket promedio, % comisión • Período: mes, trimestre, año • Comparativa mes anterior | MEDIUM | 8 | ✅ |

### Módulo: CRM & Comunicación

| ID | Título | Descripción | Criterios de Aceptación | Prioridad | Story Points | Status |
|----|--------|-------------|----------------------|-----------|--------------|--------|
| **US-2.3.1** | Auto Email Check-in 24h | Como anfitrión, quiero envío automático de email 24h antes de llegada | • Task scheduler configurable • Email template personalizable • Log de envíos • Retry en fallos | HIGH | 5 | ✅ |
| **US-2.3.2** | Integración WhatsApp API | Como anfitrión, quiero confirmar reservas vía WhatsApp | • SendGrid + Twilio integration • Mensaje plantilla • Tracking de delivery • Opt-out para cliente | MEDIUM | 8 | ✅ |

**Total Sprint 2:** 10 User Stories, 62 Story Points, **Estado: 100% Completadas**

---

## Cumplimiento Funcional

✅ **Todas las historias de usuario planeadas para Sprint 2 fueron implementadas correctamente en el MVP**  
✅ **Git utilizado correctamente con commits semánticos y pull requests**  
✅ **Repositorio contiene código completo y versionado**

---

# 3. Pruebas Automáticas de Software

## Estrategia de Pruebas

| Funcionalidad | Tipo de Prueba | Justificación |
|---------------|----------------|---------------|
| **Precios Dinámicos (US-2.1.1)** | Unitarias + Integración | Lógica de cálculo crítica; necesita validación con BD de tarifas |
| **Validación Disponibilidad (US-2.1.3)** | Integración | Requiere queries complejas contra BD de reservas + blockers |
| **Descuentos (US-2.1.2)** | Unitarias | Reglas de negocio, validación de márgenes |
| **P&L Dashboard (US-2.2.1)** | Integración + E2E | Datos agregados; validar cálculos y UI |
| **Auto-Categorización (US-2.2.2)** | Unitarias + E2E | ML simple; probar precisión + UX |
| **Email Automático (US-2.3.1)** | Integración + E2E | Scheduler + SendGrid API mocking |
| **WhatsApp (US-2.3.2)** | Integración + E2E | Twilio API mocking; validar entrega |
| **Transiciones Estado (US-2.1.4)** | Unitarias + Integración | State machine; validar transiciones permitidas |
| **Reportes por Canal (US-2.2.3)** | Integración | Datos agregados; validar cálculos y gráficos |
| **Seguridad Multi-Tenant** | E2E | Garantizar aislamiento de datos entre clientes |

---

## Pruebas Automáticas - Matriz Detallada

### Happy Path (Casos Exitosos)

| Funcionalidad | Test Case | Pasos | Resultado Esperado | Status |
|---------------|-----------|-------|-------------------|--------|
| **Pricing Dinámico** | test_dynamic_pricing_basic | 1. Crear propiedad 2. Configurar tarifa base $50 3. Crear reserva 15-22 Nov (temporada alta) | Precio calculado = $50 × 1.5 (factor) = $75/noche | ✅ |
| **Disponibilidad** | test_availability_check | 1. Crear reserva 15-20 Jul 2. Check disponibilidad 25 Jul | Disponible = True | ✅ |
| **Descuentos** | test_discount_week | 1. Crear reserva 7 noches 2. Aplicar descuento semanal 10% | Precio final = $350 × 0.9 = $315 | ✅ |
| **P&L** | test_profit_loss_monthly | 1. Crear 3 reservas confirmadas (ingresos) 2. Crear 2 gastos (limpieza, mantenimiento) | Ganancia neta = Ingresos - Egresos | ✅ |
| **Auto-Email** | test_email_scheduled_24h | 1. Crear reserva 2. Scheduler ejecuta 24h antes | Email enviado, log registrado | ✅ |
| **WhatsApp** | test_whatsapp_confirmation | 1. Crear reserva 2. Trigger WhatsApp | Mensaje enviado, delivery tracking OK | ✅ |

### Flujos Alternativos (Edge Cases)

| Funcionalidad | Test Case | Pasos | Resultado Esperado | Status |
|---------------|-----------|-------|-------------------|--------|
| **Pricing** | test_pricing_overbooking_prevented | 1. Reserva A: 15-20 Jul 2. Intentar reserva B: 18-25 Jul | Reserva B rechazada (overlap) | ✅ |
| **Disponibilidad** | test_blocker_prevents_booking | 1. Crear blocker 15-20 Jul (mantenimiento) 2. Intentar reserva 18 Jul | Reserva rechazada | ✅ |
| **Descuentos** | test_discount_margin_protection | 1. Tarifa $10 2. Aplicar descuento 70% | Descuento no aplicado (margen < 20%) | ✅ |
| **P&L** | test_negative_profit | 1. Gastos > Ingresos | Ganancia = negativa (OK mostrar) | ✅ |
| **Email** | test_email_retry_on_failure | 1. SendGrid API down 2. Retry automático | Max 3 reintentos, entonces log de error | ✅ |
| **WhatsApp** | test_whatsapp_opted_out | 1. Cliente opt-out 2. Trigger WhatsApp | Mensaje no enviado, log de opt-out | ✅ |

---

## Cobertura de Código

| Módulo | Cobertura Sprint 1 | Cobertura Sprint 2 | Métrica |
|--------|-------------------|-------------------|---------|
| **core** | 89% | 91% | +2% |
| **booking** | 78% | 87% | +9% |
| **finance** | 65% | 82% | +17% |
| **crm** | 72% | 85% | +13% |
| **inventory** | 85% | 88% | +3% |
| **TOTAL** | 84% | 87% | +3% |

---

## CI/CD & Automatización

✅ **GitHub Actions:** Todas las pruebas se ejecutan en cada Pull Request  
✅ **Merge Blocker:** Fallar pruebas automáticas = No merge permitido  
✅ **Coverage Tracking:** SonarQube reporta cobertura en cada build  
✅ **Análisis Estático:** Ruff (Python linter) chequea código en cada commit

---

# 4. Protocolo Pruebas de Usabilidad

## Planificación de Pruebas (Sprint 2)

### Tareas de Usabilidad

| ID | Tarea | Descripción | Usuarios Objetivo | Tiempo Est. |
|----|-------|-------------|-------------------|------------|
| **UT-1** | Crear Reserva (Happy Path) | Usuario crea una nueva reserva especificando fechas, propiedades y observaciones | Anfitrión/Recepcionista | 8-10 min |
| **UT-2** | Aplicar Descuento | Usuario aplica descuento semanal a reserva existente y valida cambio de precio | Anfitrión | 5-7 min |
| **UT-3** | Ver Dashboard P&L | Usuario accede a reporte de ganancias/pérdidas de una propiedad | Anfitrión | 6-8 min |
| **UT-4** | Gestionar Disponibilidad | Usuario crea blocker manual para mantenimiento y verifica que no permite reservas | Anfitrión | 7-9 min |
| **UT-5** | Categorizar Gasto | Usuario registra nuevo gasto y sistema sugiere categoría automáticamente | Recepcionista/Admin | 4-6 min |
| **UT-6** | Consultar Reportes | Usuario genera reporte de ingresos por canal y exporta a PDF | Anfitrión | 6-8 min |
| **UT-7** | Recibir Confirmación WhatsApp | Usuario (como cliente) recibe confirmación de reserva vía WhatsApp | Huésped | 2-3 min |
| **UT-8** | Navegar Estados Reserva | Usuario transiciona reserva: PENDING → CONFIRMED → CHECKED_IN → COMPLETED | Recepcionista | 5-7 min |

**Total Tiempo Estimado:** 43-58 minutos por usuario  
**Usuarios Objetivo:** 5-8 (mix: anfitriones, recepcionistas, clientes)

---

### Hipótesis y Preguntas de Investigación

| Aspecto | Hipótesis | Preguntas Clave | Criterios de Éxito |
|--------|-----------|-----------------|-------------------|
| **Intuitibilidad** | Los usuarios pueden crear una reserva sin ayuda | ¿El flujo es obvio? ¿Se pierde usuario? ¿Qué campos confunden? | Éxito sin asistencia: ≥80% |
| **Descuentos** | Aplicar descuentos es rápido y comprensible | ¿Entiende cálculo del precio? ¿Confía en el cambio? | Tiempo ≤7 min, Confianza ≥4/5 |
| **Dashboard P&L** | Usuario puede interpretar ganancias de una propiedad | ¿Entiende la métrica? ¿Es útil para decisiones? | Interpretación correcta: ≥85% |
| **Categorización** | Sistema sugiere categoría correcta | ¿Usuario acepta sugerencia? ¿Override fácil? | Aceptación: ≥70% |
| **Reportes** | Reportes por canal son claros y accionables | ¿Entiende datos? ¿Qué cambiaría en UI? | Claridad ≥4/5 |
| **Comunicación** | WhatsApp es más engagante que email | ¿Prefiere WhatsApp o email? ¿Responde? | WhatsApp preference ≥60% |
| **Accesibilidad** | Sistema es usable para no-técnicos | ¿Requiere training? ¿Dificultades? | Usuarios sin IT pueden usar sin ayuda |

---

### Criterios de Aceptación

✅ **Métrica: System Usability Scale (SUS)**
- Objetivo: ≥70 pts (aceptable)
- Meta: ≥75 pts (bueno)

✅ **Métrica: Tasa de Éxito (Success Rate)**
- Objetivo: ≥80% de tareas completadas sin ayuda

✅ **Métrica: Tiempo en Tarea (TIT)**
- Objetivo: Dentro de ±10% del tiempo estimado

✅ **Métrica: Satisfacción (NPS-style)**
- Objetivo: ≥8/10 en recomendación a otro anfitrión

---

## Conclusión Financiera

- **Inversión Pre-Op:** $62 USD
- **Costos Mensuales:** $308-362 USD
- **Ahorro Emilamar:** $7,800 USD/año + $6,000 USD vs Lodgify
- **ROI:** 315% (break-even en 4-5 meses)
- **Viabilidad:** Completamente viable ✅

---

