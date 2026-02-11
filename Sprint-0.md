# Definición del Producto

## Emilamar Alojamientos
<img width="1376" height="600" alt="image" src="https://github.com/user-attachments/assets/67287817-3b9e-4f56-904b-fa4ec7520034" />


## Sección 1. Generalidades del Proyecto

### Descripción del problema y su solución software

El problema identificado es la gestión desorganizada y fragmentada de alojamientos cuando se utilizan múltiples plataformas de reservas como Airbnb, Booking y similares. Durante la clase se evidenció que administrar reservas desde diferentes sistemas genera errores de disponibilidad, cruces de fechas, pérdida de información y mayor carga operativa, lo que dificulta una gestión eficiente del alojamiento.
Como solución, se propone el desarrollo de una plataforma centralizada de administración de alojamientos, que permita integrar y gestionar en un solo lugar las reservas provenientes de distintas plataformas. El software incluirá como requisito funcional principal un calendario unificado, donde se visualicen de forma clara y sincronizada todas las reservas, mostrando fechas ocupadas, disponibilidad y origen de cada reserva. Esta herramienta busca optimizar la administración, reducir errores y mejorar la toma de decisiones, dando respuesta directa a la necesidad detectada en los retos planteados durante la clase.


---

### Personas y roles del proyecto

| Integrante | Correo Institucional | Rol |
|------------|---------------------|-----|
| Juan Andres Salcedo Yepes| [jasalcedoy@eafit.edu.co] | Scrum Master |
| Andres Felipe Prieto lozano | [afprietol@eafit.edu.co] | Desarrollador  |
| Juan David Salas | [jdsalasc@eafit.edu.co] | Desarrollador |
| Cristian Cabarcas | [cccabarcal@eafit.edu.co] | Desarrollador |
| Nicson Escue | [nescue@vortexbird.com] | Product Owner  |

---

### Público objetivo y contexto

#### Tipos de usuarios que interactuarán con el sistema:

| # | Rol | Descripción | Funciones principales | Frecuencia |
|:--:|:---|:------------|:----------------------|:-----------|
| 1 | 🏢 **Administrador** | Propietario del negocio o persona a cargo de la operación completa | Crear propiedades, gestionar todas las reservas, configurar precios, ver reportes financieros, gestionar usuarios, trackear comisiones | Diaria |
| 2 | 👨‍💼 **Asistente operativo** | Personal de apoyo en gestión de reservas (si aplica) | Consultar calendario, actualizar estados de reserva, registrar reservas manuales de WhatsApp/Daniel | Diaria |
| 3 | 🧹 **Personal de aseo** | Limpiadoras de las propiedades | Recibir notificación instantánea de check-outs para limpieza | Por evento |
| 4 | 🧳 **Cliente/Arrendatario** | Huésped que ya reservó (por cualquier canal) | Acceder a info de su reserva mediante link único (WiFi, ubicación, voucher) | 2-3 veces (confirmación, pre-check-in, post-estadía) |
| 5 | 🔗 **Intermediario** | Gestor de clientes en Medellín que trae reservas y cobra comisión | Por definir: posiblemente solo ver calendario o crear reservas  | Semanal (para depósitos) |

#### Sistemas de software y hardware que interactuarán con el sistema:

| Categoría | Sistema/Hardware | Función | Interacción |
|:----------|:-----------------|:--------|:------------|
| **Plataformas externas** | Airbnb API/iCal | Importar reservas y bloquear disponibilidad | Webhook/ical (lectura prioritaria) |
| **Plataformas externas** | Booking.com API/iCal | Importar reservas y sincronizar calendario | Webhook/ical (lectura prioritaria) |
| **Plataformas externas** | Google Calendar | Backup visual de reservas para administradores | Escritura (export) |
| **Comunicaciones** | WhatsApp Business API | Envío automático de confirmaciones, recordatorios, encuestas | Envío de mensajes template |
| **Comunicaciones** | Servicio de Email (SendGrid/AWS SES) | Vouchers PDF y notificaciones formales | Envío de emails transaccionales |
| **Pagos** | Pasarela PSE/Nequi/Link propio | Cobro de reservas Booking y saldos pendientes | Generación de links de pago  |
| **Dispositivos** | PC/Desktop (Admin) | Gestión completa del sistema | Web app principal |
| **Dispositivos** | Smartphone (Clientes/Personal aseo) | Recepción de notificaciones y consulta de info | Web responsive / WhatsApp |

> **Nota:** Los clientes **no realizan reservas** directamente en Vortex; el sistema es de **gestión interna** con portal informativo post-reserva.





#### Diagrama de Contexto
<img width="1703" height="603" alt="image" src="https://github.com/user-attachments/assets/ce8e161a-e717-4f62-a6af-d461ddbb890c" />


---


### Descripción del proceso de interacción

Descripción textual y diagramática de cómo **cada tipo de usuario** interactúa con el sistema.

---

#### 👤 Tipos de Usuarios

| Rol | Descripción | Nivel de Interacción | Canal |
|-----|-------------|---------------------|-------|
| 🏢 **Administrador** | Gestor principal con control total de propiedades, finanzas y configuración | Directo - Web app | PC/Desktop |
| 👨‍💼 **Asistente operativo** | Apoyo en registro de reservas manuales y operación diaria | Directo - Web app | PC/Desktop |
| 🧹 **Personal de aseo** | Recibe alertas de limpieza post-checkout | Notificación - WhatsApp/Email | Smartphone |
| 🧳 **Cliente/Arrendatario** | Consulta info de su reserva ya realizada | Portal web - Link único | Smartphone/PC |

---

#### 🔄 Flujos de Interacción por Rol

##### 🏢 Administrador / Propietario

&gt; **Perfil:** Usuario con permisos completos de configuración y supervisión.

| Paso | Acción | Resultado |
|:----:|--------|-----------|
| 1 | **Registra propiedades** | Crea inventario de alojamientos en el sistema |
| 2 | **Conecta plataformas** (Airbnb, Booking, etc.) | Sincronización automática de calendarios |
| 3 | **Configura precios y disponibilidad** | Tarifas dinámicas y reglas de negocio activas |
| 4 | **Visualiza reportes** | Dashboard con métricas de ocupación e ingresos |
| 5 | **Supervisa reservas** | Calendario unificado con todas las fuentes |

**Objetivo principal:** Maximizar ingresos y optimizar la gestión de múltiples propiedades.

---

##### 🧹 Personal de Aseo
&gt; **Perfil:** Limpiadoras de las propiedades. Sin acceso al sistema, solo notificaciones.

| Evento                     | Notificación                 | Contenido                                                                     |
| :------------------------- | :--------------------------- | :---------------------------------------------------------------------------- |
| Check-out realizado        | WhatsApp + Email instantáneo | "Checkout en propiedad" |
| Cancelación de última hora | WhatsApp + Email             | "Cancelación en propiedad. No requiere limpieza."                          |



---

##### 🧳 Huésped (Interacción Indirecta)

&gt; **Perfil:** Cliente final que **no accede directamente** a la plataforma principal.

| Momento                          | Interacción                       | Contenido del mensaje                            |
| :------------------------------- | :-------------------------------- | :----------------------------------------------- |
| **Confirmación** (inmediato)     | Link a portal + PDF voucher       | Detalles de la reserva, dirección, contacto      |
| **Pre-check-in** (3 días antes)  | Recordatorio + solicitud de datos | Pedir cédula/pasaporte, hora estimada de llegada |
| **Check-in** (llegada)           | Info práctica                     | WiFi, mapa de ubicación, instrucciones de llaves |
| **Post-estadía** (1 día después) | Encuesta de satisfacción          | Link a formulario corto, invitación a referidos  |


**Objetivo principal:** Experiencia de reserva seamless sin fricción tecnológica visible.
---

> **Nota:** El diseño prioriza que el **Huésped** mantenga su experiencia familiar en plataformas como Airbnb y Booking, mientras que el **Administrador** y **Asistente** centralizan el control operativo en una única interfaz unificada.

#### Diagrama de Flujo
<img width="2705" height="516" alt="image" src="https://github.com/user-attachments/assets/e67bc56d-edcb-49e0-bc72-92635f6a7735" />

---

### Glosario de términos

> Definición de conceptos, términos y expresiones particulares al dominio del sistema.

---

#### 🏠 Conceptos del Negocio

| Término | Definición | Contexto de uso |
|:--------|:-----------|:----------------|
| **Propiedad** | Alojamiento registrado en el sistema (casa, apartamento, habitación, etc.) | Gestión de inventario físico |
| **Reserva** | Bloque de fechas asociadas a un huésped específico, con datos de contacto y estado de la estadía | Operación diaria, calendario |
| **Disponibilidad** | Estado de las fechas de una propiedad (libres u ocupadas) | Sincronización, reportes |

---

#### ⚙️ Funcionalidades del Sistema

| Término | Definición | Beneficio |
|:--------|:-----------|:----------|
| **Calendario Unificado** | Vista centralizada que muestra todas las reservas provenientes de todas las plataformas conectadas en una única interfaz | Evita consultar múltiples sitios |
| **Sincronización** | Proceso automático de intercambio de datos entre el sistema y las plataformas externas (bidireccional) | Mantiene información actualizada en tiempo real |

---

#### ⚠️ Situaciones Operativas

| Término | Definición | Prevención/Resolución |
|:--------|:-----------|:----------------------|
| **Overbooking** | Conflicto generado por reservas simultáneas en las mismas fechas para la misma propiedad | Sincronización en tiempo real y bloqueo automático de fechas |

---

#### 🔗 Integraciones

| Término | Definición | Ejemplos |
|:--------|:-----------|:---------|
| **Plataformas externas** | Servicios de terceros donde los huéspedes realizan reservas y que se integran con el sistema | Airbnb, Booking.com, Vrbo, Expedia |

---

#### 🚀 Metodología de Desarrollo

| Término | Definición | Alcance en el proyecto |
|:--------|:-----------|:-----------------------|
| **MVP** (*Minimum Viable Product*) | Versión mínima viable del sistema con las funcionalidades esenciales para operar y validar el modelo de negocio | Incluye: gestión de propiedades, sincronización básica, calendario unificado y roles de usuario |

---

## Sección 2. Determinación de necesidades

### Requisitos Funcionales

### Técnicas utilizadas para la Elicitación de Requerimientos

| Técnica | Participantes | Momento | Evidencias |
|---------|---------------|---------|------------|
| Entrevistas con usuarios (propietarios) | Propietarios de alojamientos, equipo de desarrollo | Fase inicial del proyecto (levantamiento de requisitos) | Listado de requerimientos funcionales, notas de entrevistas |
| Lluvia de ideas en clase | Equipo de desarrollo, docente del curso | Fase inicial del proyecto | Historias de usuario, mapas de ideas |
| Análisis de sistemas existentes | Equipo de desarrollo | Fase inicial del proyecto | Documentación de sistemas similares, diagramas de flujo |
| Escenarios de uso | Equipo de desarrollo, propietarios | Fase inicial del proyecto | Historias de usuario, diagramas de contexto |

### Requisitos Funcionales identificados

| ID | Requisito | Descripción |
|----|-----------|-------------|
| RF-001 | Gestión de Propiedades | Permitir al administrador crear, editar y eliminar propiedades. Soportar múltiples propiedades con información completa: nombre, ubicación, número de habitaciones, tarifas, fotografías y servicios disponibles. |
| RF-002 | Gestión de Reservas | Permitir a los clientes realizar reservas indicando fechas, número de huéspedes y opciones de alojamiento. Registrar pagos parciales y totales, así como abonos y saldo pendiente. Permitir cancelaciones y modificaciones. Generar vouchers o facturas automáticamente. |
| RF-003 | Gestión de Clientes (CRM) | Registrar y actualizar información de clientes, mantener historial de reservas y pagos, implementar programa de referidos y enviar notificaciones automáticas (WhatsApp y correo). |
| RF-004 | Control Financiero por Propiedad | Registrar gastos por propiedad (mantenimiento, limpieza, suministros), registrar abonos y pagos recibidos, generar reportes financieros por propiedad o periodo. |
| RF-005 | Notificaciones Automáticas | Enviar mensaje de bienvenida y clave de WiFi al cliente, notificar al personal de limpieza y mantenimiento sobre reservas o cancelaciones, enviar recordatorios de pago según saldo pendiente. |
| RF-006 | Sistema de Reportes y Estadísticas | Generar reportes de ocupación por propiedad y periodo, reportes de ingresos y gastos, métricas de satisfacción y desempeño del personal. |
---

### Análisis de la competencia

<img width="1126" height="655" alt="image" src="https://github.com/user-attachments/assets/2c66f57e-84e0-49e7-b020-e6ec62261d61" />

---

## Sección 3. User Story Mapping y Backlog del Producto

### Story Mapping
---

## Stack Tecnológico

| Capa | Tecnología | Recursos Tecnológicos |
|------|------------|----------------------|
| **Cliente** | Web | HTML5, CSS3, React, Tailwind CSS, React Query, Axios, Progressive Web App (PWA) |
| **Media** | Lógica de Negocio | Python (Django REST Framework) / FastAPI / Flask |
| | Lógica Transaccional | PostgreSQL / MySQL con ORM (Django ORM / SQLAlchemy) |
| | Seguridad | JWT / OAuth 2.0 / Django Auth / HTTPS |
| | Lógica Integración | REST APIs, Webhooks, iCal sync, WhatsApp Business API |
| **Persistencia** | SQL | PostgreSQL (recomendado) / MySQL |
| | NoSQL | Redis (cache y sesiones) / MongoDB (opcional para logs) |
| | FileSystem | AWS S3 / Azure Blob Storage / Google Cloud Storage |
| **Infraestructura** | Cloud Computing | AWS (EC2, RDS, S3) / Azure (App Service, SQL Database) / Google Cloud Platform |
| | Servidores Cloud | Linux (Ubuntu/Debian) con Docker |
| | Orquestación | Docker Compose |
| | CI/CD | GitHub Actions / GitLab CI / Azure DevOps |
| | Monitoreo | Sentry (errores) / CloudWatch / Application Insights |
| **Comunicaciones** | Mensajería | WhatsApp Business API (Twilio/360Dialog) / SendGrid (Email) |
| | Notificaciones | Firebase Cloud Messaging / OneSignal |

---

## Mapa de Empatía

### Administrador/Propietario (Usuario Principal)

| ¿Qué **PIENSA** y **SIENTE**? | ¿Qué **VE**? |
|:------------------------------|:-------------|
| "Necesito controlar todo desde un solo lugar" <br> "Temo perder reservas por desorganización" <br> "Quiero maximizar ingresos y reducir tiempos muertos" <br> "Me frustra revisar múltiples plataformas cada día" | Calendarios de Airbnb y Booking desactualizados <br> Mensajes de WhatsApp sin responder <br> Hojas de Excel con información dispersa <br> Propietarios exitosos usando sistemas profesionales |

| ¿Qué **DICE** y **HACE**? | ¿Qué **ESCUCHA**? |
|:--------------------------|:------------------|
| Revisa calendarios de Airbnb/Booking diariamente <br> Contesta consultas de WhatsApp manualmente <br> Actualiza Excel de ingresos/gastos semanalmente <br> Coordina limpieza y mantenimiento por teléfono | "¿Cómo sabes si tu propiedad es rentable?" <br> "Deberías automatizar eso" <br> Clientes: "¿Está disponible del 15 al 20?" <br> Personal de limpieza: "¿Cuándo entra el siguiente huésped?" |

---

### Huésped (Cliente Indirecto)

| ¿Qué **PIENSA** y **SIENTE**? | ¿Qué **VE**? |
|:------------------------------|:-------------|
| "Quiero información clara de mi reserva" <br> "Necesito el WiFi y la dirección exacta" <br> "Espero respuestas rápidas a mis preguntas" | Confirmación de Airbnb/Booking <br> Fotos atractivas de la propiedad <br> Reseñas de otros huéspedes |

| ¿Qué **DICE** y **HACE**? | ¿Qué **ESCUCHA**? |
|:--------------------------|:------------------|
| Consulta ubicación y cómo llegar <br> Pregunta sobre servicios incluidos <br> Solicita recomendaciones locales | Amigos: "¿Cómo estuvo el alojamiento?" <br> Plataforma: "Deja una reseña" <br> Anfitrión: "Bienvenido, aquí está la info" |

---

### Backlog del Producto



**Enlace al backlog:** (https://github.com/users/Jd-GT/projects/2/views/2)


---

### Sprint 1 Planning

> **Nota:** Las listas de tareas son estimaciones referenciales. Durante el desarrollo pueden surgir tareas adicionales o modificarse las existentes según complejidades técnicas identificadas.

---

#### HU-001: Registro de Propiedades

| Campo | Detalle |
|-------|---------|
| **Historia** | Como administrador, quiero registrar propiedades con su información básica, para mantener mi inventario organizado |
| **Complejidad** | Media |
| **Prioridad** | Alta |

**Lista de tareas:**
- [ ] Diseñar modelo de datos Propiedad
- [ ] Crear API REST para CRUD de propiedades
- [ ] Implementar formulario de registro en React
- [ ] Configurar almacenamiento de imágenes en cloud

**Criterios de aceptación:**
- El sistema permite crear propiedad con: nombre, dirección, ciudad, habitaciones, capacidad, descripción y fotos
- Solo usuarios administrador pueden crear propiedades
- Las imágenes se almacenan en cloud storage

---

#### HU-002: Integración con Airbnb (Simulada)

| Campo | Detalle |
|-------|---------|
| **Historia** | Como administrador, quiero simular la conexión con Airbnb, para preparar la arquitectura de sincronización de reservas |
| **Complejidad** | Alta |
| **Prioridad** | Alta |
| **Dependencias** | HU-001 |

> **Nota técnica:** La integración directa con Airbnb/Booking requiere asociaciones oficiales. Se implementará con datos dummy pero dejando la arquitectura preparada para conectar APIs de asociados en el futuro.

**Lista de tareas:**
- [ ] Diseñar modelo IntegraciónPlataforma y Reserva
- [ ] Crear servicio de sincronización (estructura con Celery/APScheduler)
- [ ] Implementar importación con datos dummy de Airbnb
- [ ] Desarrollar webhooks listener (preparado para APIs reales)
- [ ] Crear UI para simulación de conexión

**Criterios de aceptación:**
- El sistema permite simular autenticación con Airbnb
- Importa reservas dummy al conectar
- La arquitectura está preparada para integraciones reales
- Muestra estado de conexión (Simulado/Conectado/Error)

---

#### HU-003: Calendario Unificado

| Campo | Detalle |
|-------|---------|
| **Historia** | Como administrador, quiero ver todas las reservas en un calendario unificado, para identificar disponibilidad rápidamente |
| **Complejidad** | Media |
| **Prioridad** | Alta |
| **Dependencias** | HU-002 |

**Lista de tareas:**
- [ ] Integrar librería de calendario (FullCalendar o React Big Calendar)
- [ ] Crear API endpoint para obtener reservas por fecha
- [ ] Implementar filtros por propiedad
- [ ] Agregar código de colores por origen
- [ ] Crear modal con detalles de reserva

**Criterios de aceptación:**
- Muestra todas las reservas con colores por origen (Airbnb/Booking/Manual)
- Permite filtrar por propiedad
- Al clic en reserva, muestra detalles completos
- Detecta y alerta sobre conflictos de fechas

---

#### HU-004: Registro Manual de Reservas

| Campo | Detalle |
|-------|---------|
| **Historia** | Como administrador o asistente, quiero registrar reservas manuales de WhatsApp, para mantener el calendario completo |
| **Complejidad** | Baja |
| **Prioridad** | Media |
| **Dependencias** | HU-003 |

**Lista de tareas:**
- [ ] Crear formulario modal de nueva reserva
- [ ] Implementar validación de disponibilidad
- [ ] Desarrollar endpoint POST /api/reservas/manual
- [ ] Agregar cálculo automático de total

**Criterios de aceptación:**
- Valida disponibilidad antes de crear reserva
- Captura: propiedad, huésped, fechas, tarifa y origen
- Calcula total automáticamente
- Genera ID único de reserva
- Aparece inmediatamente en calendario

---

#### HU-005: Integración con Booking.com (Simulada)

| Campo | Detalle |
|-------|---------|
| **Historia** | Como administrador, quiero simular la conexión con Booking.com, para preparar la arquitectura de sincronización |
| **Complejidad** | Alta |
| **Prioridad** | Alta |
| **Dependencias** | HU-002 |

> **Nota técnica:** Similar a Airbnb, se implementará con datos dummy dejando la estructura lista para APIs de asociados oficiales.

**Lista de tareas:**
- [ ] Extender modelo IntegraciónPlataforma para Booking
- [ ] Implementar importación con datos dummy de Booking
- [ ] Crear diferenciación visual en calendario
- [ ] Preparar estructura para API real futura

**Criterios de aceptación:**
- Simula conexión mediante datos dummy
- Sincroniza reservas simuladas
- Refleja cancelaciones en el sistema
- Arquitectura preparada para integración real

---

#### HU-006: Notificaciones Automáticas

| Campo | Detalle |
|-------|---------|
| **Historia** | Como administrador, quiero que el sistema envíe notificaciones automáticas, para reducir trabajo manual de comunicación |
| **Complejidad** | Media |
| **Prioridad** | Media |
| **Dependencias** | HU-004 |

**Lista de tareas:**
- [ ] Integrar servicio de email (SendGrid/AWS SES)
- [ ] Crear sistema de plantillas de notificaciones
- [ ] Implementar triggers automáticos por eventos
- [ ] Desarrollar generador de vouchers PDF

**Criterios de aceptación:**
- Envía confirmación con voucher al crear reserva
- Notifica a limpieza 2 horas antes del check-in
- Permite personalizar plantillas de mensajes
- Soporta WhatsApp y Email

---

#### HU-007: Gestión de Pagos

| Campo | Detalle |
|-------|---------|
| **Historia** | Como administrador, quiero registrar pagos y abonos de reservas, para conocer saldos pendientes |
| **Complejidad** | Baja |
| **Prioridad** | Baja |
| **Dependencias** | HU-004 |

**Lista de tareas:**
- [ ] Crear modelo Pago con relación a Reserva
- [ ] Desarrollar endpoint para registrar pagos/abonos
- [ ] Implementar cálculo automático de saldo pendiente
- [ ] Crear vista de historial de pagos

**Criterios de aceptación:**
- Registra abonos parciales y pagos totales
- Calcula saldo pendiente automáticamente
- Muestra historial de pagos por reserva

---

# Diseño de la Arquitectura

## Alcance

| Aspecto | Descripción |
|---------|-------------|
| **MVP** | Sistema centralizado para gestión de 1-5 propiedades con: calendario unificado, sincronización bidireccional con Airbnb/Booking, gestión de reservas manuales/automáticas, roles básicos (admin/asistente), reportes de ocupación e ingresos, y alertas de conflicto. |
| **Solución completa** | Plataforma multi-propiedad escalable con: integración (Airbnb, Booking), canal de reservas directas (website white-label), gestión de limpieza y mantenimiento, pagos en línea integrados, CRM de huéspedes, y analytics avanzados con predicción de demanda. |
| **Diferencias** | Fuera del MVP: Website de reservas directas, integración con OTAs adicionales (Expedia, Vrbo), pasarela de pagos propia, módulo de housekeeping, CRM avanzado, inteligencia de precios dinámica, y multi-idioma/multi-moneda. |

---

## Dimensiones del sistema y Requisitos no funcionales

### Dimensiones esperadas (MVP):

| Métrica | Valor esperado |
|---------|----------------|
| Tiempo de respuesta | < 2 segundos (carga de calendario), < 500ms (sincronización webhook) |
| Usuarios concurrentes | 5-10 usuarios directos (admin/asistentes) por cuenta |
| Peticiones por segundo | 10-20 req/s (picos durante sincronizaciones masivas) |
| Volumen de datos | < 10 GB por propiedad/año (reservas, huéspedes, logs) |
| Disponibilidad | 99.5% (mantenimiento programado ventanas de 2am-4am) |
| Propiedades por cuenta | 1-5 (MVP) |
| Reservas mensuales | 50-200 por propiedad |

### Requisitos No Funcionales:

| Categoría | ID | Requisito | Descripción |
|-----------|:--:|:----------|:------------|
| **Seguridad** | RNF-001 | Autenticación segura | JWT con refresh tokens, contraseñas hasheadas |
| **Seguridad** | RNF-002 | Protección de datos | Cumplimiento básico de protección de datos de huéspedes |
| **Seguridad** | RNF-003 | Control de acceso | RBAC (Role-Based Access Control) - Admin accede a todo, Asistente solo a operaciones |
| **Usabilidad** | RNF-004 | Interfaz intuitiva | Calendario tipo Google Calendar/Outlook, notificaciones en tiempo real |
| **Escalabilidad** | RNF-005 | Arquitectura modular | Microservicios separados: auth, calendar, sync, notifications |
| **Mantenibilidad** | RNF-06| Código documentado | 80% cobertura de tests, documentación API (OpenAPI/Swagger), logging centralizado |
---
## Modelado del dominio

### Entidades principales:
| Entidad       | Descripción                                                                                                                                  |
| :------------ | :------------------------------------------------------------------------------------------------------------------------------------------- |
| **Propiedad** | Alojamiento físico (casa, apartamento, habitación). Núcleo del inventario sobre el que se gestionan reservas y finanzas.                     |
| **Reserva**   | Bloque temporal de una propiedad entre fechas específicas. Centraliza pagos, estados y origen (Airbnb, Booking, WhatsApp, Daniel).           |
| **Huésped**   | Persona que realiza la estadía. Almacena contacto e identificación para comunicaciones y vouchers. Permite identificar clientes recurrentes. |
| **Usuario**   | Administrador o Asistente con acceso al sistema. Gestiona propiedades, reservas manuales y reportes.                                         |
| **Pago**      | Registro financiero de abonos o pagos totales de una reserva. Esencial para reemplazar el Excel de control financiero.                       |
| **Comisión**  | Monto calculado por reservas de intermediarios (Daniel). Trackea porcentajes, valores y estado de pago.                                      |


### Diagrama del dominio:
<img width="1561" height="1051" alt="image" src="https://github.com/user-attachments/assets/f46ec147-78d4-4699-b1ca-b853fb3baebf" />



---

## Diagrama de componentes del sistema

<img width="1147" height="423" alt="image" src="https://github.com/user-attachments/assets/2ac55df9-c837-4f15-8c0f-a54072997b32" />

### Justificación del diseño:
Esta arquitectura centralizada y modular equilibra la necesidad de un MVP funcional en 4 meses con tiempo limitado de estudiantes, permitiendo escalar subsistemas individuales (ej: agregar más OTAs, cambiar proveedor de WhatsApp) sin reescribir el sistema completo.

---

# Diseño de Interfaces

## Prototipo

**Herramienta utilizada:** [Figma/orquid, antigravity, claude]

**Enlace al prototipo interactivo:** https://emilamar-property-manager.vercel.app

<img width="1561" height="800" alt="image" src="https://github.com/user-attachments/assets/e0e7beea-8fd0-4e85-b32a-941fc7750e7c" />
<img width="1561" height="800" alt="image" src="https://github.com/user-attachments/assets/5f3956f8-862f-4b9c-a5b8-e9e8c2876865" />
<img width="1561" height="800" alt="image" src="https://github.com/user-attachments/assets/fb43e4bc-c166-46d1-a9d9-153681762596" />



---

## Prueba de prototipo

### Información de la sesión:

| Campo | Detalle |
|-------|---------|
| **Fecha** | [Fecha de la sesión] |
| **Participantes** | [Usuarios que probaron el prototipo] |
| **Moderador** | [Quién dirigió la prueba] |

### Casos de prueba:

| ID | Caso de prueba | Resultado | Observaciones |
|----|----------------|-----------|---------------|
| CP-001 | [Descripción del flujo a probar] | ✅ Aceptado / ❌ Rechazado | [Notas] |
| CP-002 | [Descripción del flujo a probar] | ✅ Aceptado / ❌ Rechazado | [Notas] |
| CP-003 | [Descripción del flujo a probar] | ✅ Aceptado / ❌ Rechazado | [Notas] |

### Resultado general:

- **¿El usuario aceptó el diseño?** [Sí / No / Con modificaciones]
- **Feedback principal:** [Resumen de los comentarios más importantes]
- **Ajustes solicitados:** [Lista de cambios a realizar]

---