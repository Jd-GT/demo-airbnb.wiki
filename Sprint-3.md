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

### Pruebas de Usabilidad

 

## Prueba de Usabilidad n.° 1: Portal del Huésped y Descarga de Voucher PDF

### Contexto

Con el objetivo de evaluar la experiencia del cliente final, el equipo realizó una prueba centrada en el **Portal Público del Huésped** y la funcionalidad de descarga del voucher PDF (US-4.5), siguiendo el Protocolo de Pruebas de Usabilidad definido en el Sprint 2. Era crítico validar que un huésped, sin ningún entrenamiento previo, pudiera acceder a su información y obtener su comprobante desde un dispositivo móvil (NFR-5.6).

---

### Ejecución — Protocolo

**Participantes reclutados:**

Se convocó a 5 personas externas al proyecto, todas con al menos una reserva de alojamiento realizada en el último año en cualquier plataforma, representando al público objetivo definido en el Sprint 2 (huéspedes finales sin formación técnica):

- **Samuel Herrera** — evaluó la claridad general del portal y la jerarquía de información.
- **Jacobo Pava** — se centró en el flujo de navegación desde el link de confirmación hasta la descarga.
- **Emmanuel Alvarez** — probó la experiencia completa desde un dispositivo Android de gama media.
- **Sofía Herrera** — evaluó la legibilidad del voucher PDF y su utilidad como soporte formal.
- **Ana Isabel** — probó el portal desde un iPhone, representando al usuario menos técnico.

**Tareas aplicadas (según protocolo Sprint 2):**

Todas las tareas fueron aplicadas tal como estaban planteadas en el protocolo, sin modificaciones:

1. *"Te acaban de enviar un link de confirmación de tu reserva en un apartamento en Cartagena. Ábrelo y dime qué información encuentras sobre tu estadía."*
2. *"Necesitas el comprobante de tu reserva para enviárselo a tu jefe como soporte de viaje. Descárgalo desde aquí."*
3. *"Tienes dudas sobre el WiFi del apartamento. ¿Encuentras esa información aquí?"*

**Preguntas de seguimiento (post-prueba, según protocolo Sprint 2):**

- ¿Qué tan fácil fue encontrar la información de tu reserva? (Escala 1–5)
- ¿Hubo algún momento en que no supiste qué hacer o dónde hacer clic?
- ¿Confiarías en este portal como comprobante oficial de tu reserva? ¿Por qué?
- ¿Qué cambiarías o añadirías a esta pantalla?

---

### Resultados

**Datos recopilados por tarea:**

| Tarea | Participante | Éxito | Tiempo | Errores / Observaciones |
| --- | --- | --- | --- | --- |
| Tarea 1 | Samuel Herrera | Sí | 1:10 min | Ninguno |
| Tarea 1 | Jacobo Pava | Sí | 1:45 min | Buscó en menú superior antes de leer el contenido |
| Tarea 1 | Emmanuel Alvarez | Sí | 1:20 min | Ninguno |
| Tarea 1 | Sofía Herrera | Sí | 0:58 min | Ninguno |
| Tarea 1 | Ana Isabel | Sí | 2:10 min | Confundió el link de confirmación con spam |
| Tarea 2 | Samuel Herrera | No | 3:30 min | No encontró el botón de descarga en móvil |
| Tarea 2 | Jacobo Pava | No | 4:05 min | Buscó el botón en la parte superior; estaba al fondo |
| Tarea 2 | Emmanuel Alvarez | No | 3:50 min | Intentó usar la función "compartir" del navegador |
| Tarea 2 | Sofía Herrera | No | 2:55 min | Encontró el botón solo tras hacer scroll completo |
| Tarea 2 | Ana Isabel | No | 5:10 min | No completó la tarea |
| Tarea 3 | Samuel Herrera | Sí | 0:45 min | Ninguno |
| Tarea 3 | Jacobo Pava | Sí | 1:00 min | Ninguno |
| Tarea 3 | Emmanuel Alvarez | Sí | 0:50 min | Ninguno |
| Tarea 3 | Sofía Herrera | Sí | 0:40 min | Ninguno |
| Tarea 3 | Ana Isabel | Sí | 1:30 min | Tardó en identificar la sección de comodidades |

**Tasa de éxito general: 10/15 tareas completadas (67%)**

**Satisfacción post-prueba (promedio escala 1–5):**

| Pregunta | Promedio |
| --- | --- |
| Facilidad para encontrar información | 3.4 / 5 |
| Confianza en el portal como comprobante oficial | 2.9 / 5 |

**Análisis y conclusiones:**

La tarea 1 y la tarea 3 tuvieron una tasa de éxito del 100%, lo que indica que la información de la reserva y las comodidades son accesibles. El problema crítico se concentra en la **Tarea 2**: el botón de descarga del PDF tiene visibilidad nula en dispositivos móviles al estar ubicado al final de la página sin jerarquía visual. Sofía Herrera y Ana Isabel señalaron que el voucher no mostraba con claridad si el saldo estaba saldado o pendiente, generando desconfianza. El puntaje de confianza de 2.9/5 confirma que el portal aún no transmite suficiente seguridad al huésped.

---

### Ajustes Identificados

| Ajuste identificado | Complejidad | Decisión |
| --- | --- | --- |
| Reubicar el botón de descarga PDF al inicio de la página, visible sin scroll | Baja | Aplicado antes de la entrega final |
| Añadir badge visual de "Pagado" / "Saldo Pendiente" en la cabecera del portal | Baja | Aplicado antes de la entrega final |
| Rediseño completo de la jerarquía de información del portal móvil | Alta | Documentado como recomendación para mejora futura del proyecto |

---

## Prueba de Usabilidad n.° 2: Configuración de Tarifas Dinámicas por Temporada

### Contexto

El equipo necesitaba validar si los administradores podían configurar de forma autónoma las **reglas de precios por temporada** (US-1.5), una funcionalidad con múltiples parámetros: fechas de vigencia, porcentaje de ajuste, mínimo de noches y días específicos de la semana. El protocolo del Sprint 2 estableció que este flujo debía ser completable por un usuario sin capacitación previa en menos de 5 minutos por regla.

---

### Ejecución — Protocolo

**Participantes reclutados:**

5 personas externas al proyecto, sin conocimiento previo del sistema, representando al perfil de administrador definido en el Sprint 2 (dueños o encargados de inmobiliarias pequeñas):

- **Samuel Herrera** — perfil administrativo general, acostumbrado a herramientas como Google Sheets.
- **Jacobo Pava** — sin experiencia previa en sistemas de gestión de propiedades.
- **Emmanuel Alvarez** — usuario frecuente de plataformas SaaS en su trabajo cotidiano.
- **Sofía Herrera** — administradora de pequeños negocios, familiarizada con manejo de tarifas.
- **Ana Isabel** — perfil no técnico, representando al usuario más básico del sistema.

**Tareas aplicadas (según protocolo Sprint 2):**

Todas las tareas fueron aplicadas tal como estaban planteadas en el protocolo, sin modificaciones:

1. *"Se acerca Navidad y quieres que todos tus apartamentos cobren un 30% más entre el 20 de diciembre y el 6 de enero, con un mínimo de 5 noches. Configúralo."*
2. *"Quieres que los viernes y sábados de todo el año tengan un recargo fijo de $50.000. ¿Puedes hacerlo?"*
3. *"Revisa si ya existe alguna regla activa que afecte el mes de enero."*

**Preguntas de seguimiento (post-prueba, según protocolo Sprint 2):**

- ¿Entendiste en todo momento qué efecto tendría la configuración que estabas haciendo?
- ¿Hubo algún término o campo que no entendieras? ¿Cuál?
- ¿Qué tan seguro/a te sentiste de que la regla quedó bien guardada? (Escala 1–5)
- ¿Qué información adicional necesitarías ver en esta pantalla para sentirte más confiado/a?

---

### Resultados

**Datos recopilados por tarea:**

| Tarea | Participante | Éxito | Tiempo | Errores / Observaciones |
| --- | --- | --- | --- | --- |
| Tarea 1 | Samuel Herrera | Sí | 4:20 min | Dudó en el campo "modificador de precio" |
| Tarea 1 | Jacobo Pava | Sí | 5:50 min | Superó el límite de 5 min; necesitó releer el formulario |
| Tarea 1 | Emmanuel Alvarez | No | 6:30 min | Confundió porcentaje con valor fijo |
| Tarea 1 | Sofía Herrera | Sí | 3:45 min | Completó sin errores pero no estaba segura del resultado |
| Tarea 1 | Ana Isabel | No | 7:00 min | Abandonó el formulario |
| Tarea 2 | Samuel Herrera | No | 5:10 min | No encontró el selector de días específicos |
| Tarea 2 | Jacobo Pava | No | 6:00 min | No completó |
| Tarea 2 | Emmanuel Alvarez | No | 4:50 min | Encontró el selector pero no supo cómo usarlo |
| Tarea 2 | Sofía Herrera | No | 5:30 min | No completó |
| Tarea 2 | Ana Isabel | No | 8:00 min | No completó |
| Tarea 3 | Samuel Herrera | Sí | 1:10 min | Ninguno |
| Tarea 3 | Jacobo Pava | Sí | 1:40 min | Buscó en sección incorrecta primero |
| Tarea 3 | Emmanuel Alvarez | Sí | 1:00 min | Ninguno |
| Tarea 3 | Sofía Herrera | Sí | 0:55 min | Ninguno |
| Tarea 3 | Ana Isabel | No | 3:00 min | No identificó cuáles reglas estaban activas |

**Tasa de éxito general: 7/15 tareas completadas (47%)**

**Satisfacción post-prueba (promedio escala 1–5):**

| Pregunta | Promedio |
| --- | --- |
| Seguridad de que la regla quedó bien guardada | 2.4 / 5 |
| Claridad de los términos y campos del formulario | 2.1 / 5 |

**Análisis y conclusiones:**

La tasa de éxito del 47% es la más baja de las tres pruebas y representa el hallazgo más crítico del proceso. El motor de precios funciona correctamente a nivel técnico, pero el formulario de configuración es opaco para el perfil de usuario objetivo. Los problemas se concentran en el lenguaje técnico ("modificador de precio") y en la ausencia de retroalimentación visual sobre el resultado de la regla antes de guardarla. La tarea 2 tuvo 0% de éxito, confirmando que la configuración por días específicos de la semana es completamente incomprensible para el usuario no técnico. Ana Isabel resumió el problema central: *"yo solo quiero poner cuánto voy a cobrar, no entiendo qué es un modificador"*.

---

### Ajustes Identificados

| Ajuste identificado | Complejidad | Decisión |
| --- | --- | --- |
| Reemplazar "modificador de precio" por lenguaje simple ("¿Cuánto quieres cobrar de más?") | Baja | Aplicado antes de la entrega final |
| Añadir etiquetas explicativas junto a cada campo del formulario | Baja | Aplicado antes de la entrega final |
| Simulador de precio en tiempo real ("Con esta regla, una noche costaría $X") | Alta | Documentado como recomendación para mejora futura del proyecto |
| Rediseño del selector de días con checkboxes visuales (Lun/Mar/Mié...) | Media | Documentado como recomendación para mejora futura del proyecto |

---

## Prueba de Usabilidad n.° 3: Dashboard de Rentabilidad por Propiedad (P&L)

### Contexto

El reporte de rentabilidad por propiedad (US-3.7) era la funcionalidad más esperada por los dueños de las inmobiliarias. El protocolo del Sprint 2 estableció que esta pantalla debía permitir a un usuario sin formación contable identificar el apartamento más rentable del mes en menos de 2 minutos, y distinguir claramente entre ingresos y gastos.

---

### Ejecución — Protocolo

**Participantes reclutados:**

5 personas externas al proyecto, ninguna con formación contable formal, representando al perfil de dueño o director definido en el Sprint 2:

- **Samuel Herrera** — evaluó si los reportes le permitían identificar el apartamento más rentable.
- **Jacobo Pava** — intentó rastrear un gasto operativo específico dentro del dashboard.
- **Emmanuel Alvarez** — probó la navegación entre periodos de tiempo (mes, trimestre).
- **Sofía Herrera** — evaluó si los gráficos eran suficientes para tomar decisiones sin exportar datos.
- **Ana Isabel** — representó al dueño no técnico que solo quiere saber si su negocio gana o pierde.

**Tareas aplicadas (según protocolo Sprint 2):**

Todas las tareas fueron aplicadas tal como estaban planteadas en el protocolo, sin modificaciones:

1. *"Llevas 3 meses usando el sistema. ¿Cuál de tus apartamentos generó más dinero en el último mes?"*
2. *"El Apto 205 tuvo una reparación de $800.000 en febrero. ¿Ese gasto aparece reflejado en el reporte?"*
3. *"¿Cuál fue el ingreso total de toda tu operación en el primer trimestre del año?"*

**Preguntas de seguimiento (post-prueba, según protocolo Sprint 2):**

- ¿En qué momento dudaste o no supiste qué hacer dentro del reporte?
- ¿Los gráficos y números que viste te permitirían tomar una decisión real sobre tu negocio?
- ¿Qué tan confiable te parece la información que muestra el dashboard? (Escala 1–5)
- ¿Faltó alguna información que esperabas ver y no encontraste?

---

### Resultados

**Datos recopilados por tarea:**

| Tarea | Participante | Éxito | Tiempo | Errores / Observaciones |
| --- | --- | --- | --- | --- |
| Tarea 1 | Samuel Herrera | Sí | 1:30 min | Ninguno |
| Tarea 1 | Jacobo Pava | Sí | 1:50 min | Confundió "ingreso bruto" con "balance neto" |
| Tarea 1 | Emmanuel Alvarez | Sí | 1:10 min | Ninguno |
| Tarea 1 | Sofía Herrera | Sí | 1:45 min | Ninguno |
| Tarea 1 | Ana Isabel | No | 3:20 min | No encontró cómo filtrar por mes |
| Tarea 2 | Samuel Herrera | No | 4:00 min | No distinguió los gastos de los ingresos en la gráfica |
| Tarea 2 | Jacobo Pava | Sí | 3:30 min | Lo logró tras varios intentos de navegación |
| Tarea 2 | Emmanuel Alvarez | No | 4:10 min | Confundió "línea analítica" con un error del sistema |
| Tarea 2 | Sofía Herrera | No | 5:00 min | Esperaba ver una sección separada de gastos |
| Tarea 2 | Ana Isabel | No | 5:30 min | No completó |
| Tarea 3 | Samuel Herrera | Sí | 2:00 min | Ninguno |
| Tarea 3 | Jacobo Pava | Sí | 2:30 min | Tardó en encontrar el filtro de trimestre |
| Tarea 3 | Emmanuel Alvarez | Sí | 1:45 min | Ninguno |
| Tarea 3 | Sofía Herrera | Sí | 2:10 min | Ninguno |
| Tarea 3 | Ana Isabel | No | 4:00 min | No completó; no entendió cómo agrupar por trimestre |

**Tasa de éxito general: 9/15 tareas completadas (60%)**

**Satisfacción post-prueba (promedio escala 1–5):**

| Pregunta | Promedio |
| --- | --- |
| Confianza en la información del dashboard | 2.8 / 5 |
| Utilidad para tomar decisiones de negocio | 3.1 / 5 |

**Análisis y conclusiones:**

La tarea 1 tuvo una tasa de éxito del 80%, lo que indica que identificar el apartamento más rentable es razonablemente accesible. Sin embargo, la tarea 2 cayó al 20% de éxito: los usuarios no lograban distinguir entre ingresos y gastos al estar mezclados en una sola vista sin separación visual clara. El término "línea analítica" fue señalado por Emmanuel Alvarez como confuso al punto de parecer un error del sistema. Ana Isabel resumió el problema general: *"veo números pero no sé si eso es bueno o malo"*. El puntaje de confianza de 2.8/5 indica que el dashboard, aunque funcional, no genera la certeza necesaria para que un dueño tome decisiones con base en él.

---

### Ajustes Identificados

| Ajuste identificado | Complejidad | Decisión |
| --- | --- | --- |
| Separar el reporte en tres vistas: Ingresos, Gastos y Balance Neto | Baja | Aplicado antes de la entrega final |
| Reemplazar "línea analítica" por lenguaje cotidiano ("Movimientos del apartamento") | Baja | Aplicado antes de la entrega final |
| Añadir filtro de trimestre con selector visual y presets (Q1, Q2, Q3, Q4) | Alta | Documentado como recomendación para mejora futura del proyecto |
| Añadir indicadores visuales de tendencia (flechas arriba/abajo) por propiedad | Media | Documentado como recomendación para mejora futura del proyecto |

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


Sitio de la app:

http://198.211.105.159

Link con Dominio Dinamico:

http://emilamar.duckdns.org/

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



