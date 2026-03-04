# Definición del Producto

## Emilamar Alojamientos
<img width="1376" height="600" alt="image" src="https://github.com/user-attachments/assets/67287817-3b9e-4f56-904b-fa4ec7520034" />

```mermaid
pie title Métodos de Gestión Usados en Colombia (Operadores sin PMS dedicado, ~2024)
    "Excel / Google Sheets" : 42
    "Calendarios nativos Airbnb/Booking" : 30
    "WhatsApp Business (gestión manual)" : 20
    "Herramientas genéricas (Notion, Airtable)" : 5
    "Combinación email + tabla manual" : 3
```
## Sección 1. Generalidades del Proyecto

### Descripción del problema y su solución software

El problema identificado es la gestión desorganizada y fragmentada de alojamientos cuando se utilizan múltiples plataformas de reservas como Airbnb, Booking y similares. Durante la clase se evidenció que administrar reservas desde diferentes sistemas genera errores de disponibilidad, cruces de fechas, pérdida de información y mayor carga operativa, lo que dificulta una gestión eficiente del alojamiento.
Como solución, se propone el desarrollo de una plataforma centralizada de administración de alojamientos, que permita integrar y gestionar en un solo lugar las reservas provenientes de distintas plataformas. El software incluirá como requisito funcional principal un calendario unificado, donde se visualicen de forma clara y sincronizada todas las reservas, mostrando fechas ocupadas, disponibilidfad y origen de cada reserva. Esta herramienta busca optimizar la administración, reducir errores y mejorar la toma de decisiones, dando respuesta directa a la necesidad detectada en los retos planteados durante la clase.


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

| # | Rol | Descripción | Funciones principales | 
|:--:|:---|:------------|:----------------------|
| 1 |  **Administrador** | Propietario del negocio o persona a cargo de la operación completa | Crear propiedades, gestionar todas las reservas, configurar precios, ver reportes financieros, gestionar usuarios, trackear comisiones | 
| 2 |  **Asistente operativo** | Personal de apoyo en gestión de reservas (si aplica) | Consultar calendario, actualizar estados de reserva, registrar reservas manuales de WhatsApp |
| 3 |  **Personal de aseo** | Limpiadoras de las propiedades | Recibir notificación instantánea de check-outs para limpieza | 
| 4 |  **Cliente/Arrendatario** | Huésped que ya reservó (por cualquier canal) | Acceder a info de su reserva mediante link único (WiFi, ubicación, voucher) | 
| 5 |  **Intermediario** | Gestor de clientes en Medellín que trae reservas y cobra comisión | Por definir: posiblemente solo ver calendario o crear reservas  | 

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

####  Tipos de Usuarios

| Rol | Descripción | Nivel de Interacción | Canal |
|-----|-------------|---------------------|-------|
|  **Administrador** | Gestor principal con control total de propiedades, finanzas y configuración | Directo - Web app | PC/Desktop |
|  **Asistente operativo** | Apoyo en registro de reservas manuales y operación diaria | Directo - Web app | PC/Desktop |
|  **Personal de aseo** | Recibe alertas de limpieza post-checkout | Notificación - WhatsApp/Email | Smartphone |
|  **Cliente/Arrendatario** | Consulta info de su reserva ya realizada | Portal web - Link único | Smartphone/PC |

---

####  Flujos de Interacción por Rol

#####  Administrador / Propietario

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

#####  Personal de Aseo
&gt; **Perfil:** Limpiadoras de las propiedades. Sin acceso al sistema, solo notificaciones.

| Evento                     | Notificación                 | Contenido                                                                     |
| :------------------------- | :--------------------------- | :---------------------------------------------------------------------------- |
| Check-out realizado        | WhatsApp + Email instantáneo | "Checkout en propiedad" |
| Cancelación de última hora | WhatsApp + Email             | "Cancelación en propiedad. No requiere limpieza."                          |



---

#####  Huésped (Interacción Indirecta)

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

####  Conceptos del Negocio

| Término | Definición | Contexto de uso |
|:--------|:-----------|:----------------|
| **Propiedad** | Alojamiento registrado en el sistema (casa, apartamento, habitación, etc.) | Gestión de inventario físico |
| **Reserva** | Bloque de fechas asociadas a un huésped específico, con datos de contacto y estado de la estadía | Operación diaria, calendario |
| **Disponibilidad** | Estado de las fechas de una propiedad (libres u ocupadas) | Sincronización, reportes |

---

####  Funcionalidades del Sistema

| Término | Definición | Beneficio |
|:--------|:-----------|:----------|
| **Calendario Unificado** | Vista centralizada que muestra todas las reservas provenientes de todas las plataformas conectadas en una única interfaz | Evita consultar múltiples sitios |
| **Sincronización** | Proceso automático de intercambio de datos entre el sistema y las plataformas externas (bidireccional) | Mantiene información actualizada en tiempo real |

---

####  Situaciones Operativas

| Término | Definición | Prevención/Resolución |
|:--------|:-----------|:----------------------|
| **Overbooking** | Conflicto generado por reservas simultáneas en las mismas fechas para la misma propiedad | Sincronización en tiempo real y bloqueo automático de fechas |

---

####  Integraciones

| Término | Definición | Ejemplos |
|:--------|:-----------|:---------|
| **Plataformas externas** | Servicios de terceros donde los huéspedes realizan reservas y que se integran con el sistema | Airbnb, Booking.com, Vrbo, Expedia |

---

####  Metodología de Desarrollo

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

https://app.moqups.com/5yE851PVYEnLbDZshUKDNlrDi7UJsULd/view/page/ab0002ab9


## Stack Tecnológico

| Capa | Tecnología | Recursos Tecnológicos |
|------|------------|----------------------|
| **Cliente** | Web | Next.js, Tailwind CSS, React Query |
| **Media** | Lógica de Negocio | Python (Django REST Framework) |
| | Lógica Transaccional | PostgreSQL / MySQL con ORM (Django ORM) |
| | Seguridad | Auth 2.0  |
| | Lógica Integración | REST APIs, Webhooks, iCal sync, WhatsApp Business API |
| **Persistencia** | PostgreSQL (recomendado) / MySQL |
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


#### Kanban Board 
https://www.notion.so/306fbb450bf8808c89adf162e19c3705?v=306fbb450bf881d08b5d000c1a257a96&source=copy_link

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
# Arquitectura del Sistema de Gestión de Propiedades y Alojamientos

## 1. Modelado del Dominio

A continuación se describen las entidades principales que componen el dominio, detallando su responsabilidad, requisitos cubiertos y nivel de complejidad.

| Entidad | Descripción y Rol | Requerimiento Cubierto | Complejidad |
| :--- | :--- | :--- | :--- |
| **Tenant** (Inquilino SaaS) | Representa a la empresa o host que usa la plataforma (e.g., "Inmobiliaria Caribe"). Aísla los datos y configuraciones. | **SaaS Multi-tenant**: Permitir múltiples clientes en una sola infraestructura con marca propia. | Alta |
| **Property** (Propiedad) | La unidad de negocio principal. Almacena características físicas, ubicación y reglas financieras (Centro de Costos). | **Gestión de Inventario**: Administrar múltiples alojamientos y su disponibilidad. | Media |
| **Amenity** (Comodidad) | Características de la propiedad (WiFi, Aire Acondicionado, Piscina). | **Filtros y Detalle**: Informar al huésped qué incluye el alojamiento. | Baja |
| **Contact** (Partner) | Entidad unificada para Huéspedes, Agentes (Comisionistas) y Plataformas (Airbnb). | **CRM y Comisiones**: Centralizar la base de datos de clientes e intermediarios. | Media |
| **Reservation** (Reserva) | El contrato de alquiler. Maneja fechas, estados, cálculo de noches y totales. Es la entidad central operativa. | **Motor de Reservas**: Controlar el ciclo de vida (Borrador -> Confirmado). | Alta |
| **ReservationLine** | Detalle de cobro (Noches, Limpieza, IVA). | **Desglose Financiero**: Poder cobrar servicios adicionales e impuestos por separado. | Media |
| **Payment** (Pago) | Registro transaccional de dinero recibido. Distingue entre Anticipos y Saldos Finales. | **Control de Caja**: Saber quién debe dinero y cuánto se ha recaudado. | Alta |
| **Tax** (Impuesto) | Reglas impositivas configurables (IVA 19%, Turismo). Se aplican a las líneas de reserva. | **Compliance Legal**: Facturar correctamente según la ley local. | Media |
| **Lead** (Prospecto CRM) | Oportunidad de venta previa a la reserva. Gestiona el estado (Nuevo -> Cotizado -> Ganado). | **CRM**: Seguimiento de clientes potenciales de WhatsApp/Airbnb antes de cerrar. | Media |
| **AnalyticAccount** (Centro Costo) | Cuenta financiera asociada a cada Propiedad para agrupar ingresos y gastos. | **Rentabilidad**: Generar estado de resultados (P&L) por apartamento. | Alta |
| **Task** (Tarea) | Orden de trabajo operativa (Limpieza, Reparación). Se activa auto. al Check-out. | **Operaciones**: Gestión del personal de limpieza y mantenimiento. | Baja |
| **Template** (Plantilla) | Modelos de correo, mensaje o PDF configurables con variables dinámicas. | **Personalización**: Enviar correos y facturas con la marca del cliente. | Media |

### 1.1 Diagrama de Relaciones de Entidades (ERD / Clases)

Este diagrama muestra la estructura de las tablas, sus campos clave y cómo se relacionan para formar la solución integral.

```mermaid
classDiagram
    %% SaaS Layer
    class Tenant {
        +PK id
        +String name
        +String subdomain
        +JSON config
    }

    %% Core Data
    class Property {
        +PK id
        +FK tenant_id
        +String name
        +Int capacity
        +Float base_price
        +FK cost_center_id
    }
    
    class Amenity {
        +PK id
        +String name
        +String icon
    }

    class Contact {
        +PK id
        +FK tenant_id
        +String name
        +Enum type (Guest, Agent, Platform)
        +Float commission_rate
    }

    %% Transactional
    class Reservation {
        +PK id
        +FK tenant_id
        +FK property_id
        +FK guest_id
        +FK agent_id
        +Date check_in
        +Date check_out
        +Float total_amount
        +Float amount_paid
        +Enum payment_status
    }

    class ReservationLine {
        +PK id
        +FK reservation_id
        +String description
        +Float quantity
        +Float price_unit
        +FK tax_id
    }

    class Payment {
        +PK id
        +FK reservation_id
        +Float amount
        +Date date
        +Enum type (Advance, Balance)
    }

    class Lead {
        +PK id
        +FK tenant_id
        +FK contact_id
        +FK source_id
        +Enum stage (New, Qualified, Won, Lost)
        +Float expected_revenue
    }

    class AnalyticAccount {
        +PK id
        +FK property_id
        +String name
        +Float balance
    }

    class AnalyticLine {
        +PK id
        +FK analytic_account_id
        +Date date
        +Float amount
        +String description
    }

    class Task {
        +PK id
        +FK property_id
        +Enum type (Cleaning, Repair)
        +Bool is_done
    }

    %% Relationships
    Tenant "1" -- "*" Property : manages
    Tenant "1" -- "*" Contact : owns
    Tenant "1" -- "*" Lead : tracks
    Property "1" -- "1" AnalyticAccount : has_cost_center
    Property "1" -- "*" Reservation : hosted_in
    Property "*" -- "*" Amenity : has
    Contact "1" -- "*" Reservation : books
    Contact "1" -- "*" Lead : requests
    Lead "1" -- "0..1" Reservation : converts_to
    Reservation "1" -- "*" ReservationLine : contains
    Reservation "1" -- "*" Payment : receives
    AnalyticAccount "1" -- "*" AnalyticLine : tracks
    Property "1" -- "*" Task : generates
```

---

## 2. Descripción de los Componentes

A continuación se detallan los subsistemas técnicos que implementan la solución.

### A. Frontend: Portal Web (Spa & Dashboard)
*   **Tecnología**: **Next.js (React)** + TailwindCSS.
*   **Rol**: Interfaz de usuario para administradores y huéspedes.
*   **Sub-componentes**:
    *   *SaaS Context Provider*: Carga dinámicamente colores y logos según el subdominio.
    *   *Dashboard View*: Gráficos de ocupación e ingresos.
    *   *Calendar Component*: Vista drag-and-drop de reservas.
    *   *Guest Portal*: Vista pública read-only para el huésped.

### B. Backend: API RESTful & Lógica de Negocio
*   **Tecnología**: **Python (Django REST Framework)**.
*   **Rol**: Orquestador central. Procesa reglas de negocio, validaciones y seguridad.
*   **Sub-componentes**:
    *   *Pricing Engine*: Calcula precios complejos basados en fechas y reglas.
    *   *Tenant Middleware*: Asegura el aislamiento de datos entre clientes.
    *   *Doc Generator*: Servicio (usando WeasyPrint) que renderiza PDFs desde HTML.

### C. Base de Datos Relacional
*   **Tecnología**: **PostgreSQL (AWS RDS)**.
*   **Rol**: Persistencia de datos transaccional segura.
*   **Características**: Uso de Foreign Keys estrictas, Check Constraints para integridad de datos y particionado lógico por `tenant_id`.

### D. Capa de Integración (Channel Manager Adapter)
*   **Tecnología**: Python (Módulos internos).
*   **Rol**: Abstracción de APIs externas. Permite conectar nuevas plataformas sin romper el núcleo.
*   **Adaptadores**:
    *   `AirbnbAdapter`: Sincronización vía iCal (MVP) o API oficial.
    *   `WhatsAppService`: Envío de mensajes vía API (Twilio/Meta).

---

## 3. Diagrama de Arquitectura del Sistema

Este diagrama ilustra cómo interactúan los componentes técnicos para entregar la solución SaaS.

```mermaid
graph TD
    %% Clients
    subgraph clients ["Clientes / Usuarios"]
        Admin["Navegador Admin"]
        Guest["Navegador Huésped"]
        Ext["APIs Externas (Airbnb/Wpp)"]
    end

    %% Application Boundary
    subgraph cloud ["Nube AWS"]
        
        %% Frontend
        subgraph front ["Frontend (Next.js - AWS Amplify)"]
            UI["Interfaz de Usuario"]
            SaaS["Gestor de Branding"]
        end

        %% Backend
        subgraph back ["Backend (Django REST Framework - AWS ECS)"]
            API["API Gateway Endpoints"]
            
            subgraph mods ["Módulos de Negocio"]
                Core["Gestión de Propiedades"]
                CRM["CRM & Pipeline"]
                Sales["Motor de Reservas & Precios"]
                Fin["Finanzas & Pagos"]
                Ops["Mantenimiento"]
            end
            
            subgraph svcs ["Servicios Transversales"]
                PDF["Generador Documentos"]
                Rep["Motor de Reportes (P&L)"]
                Sec["Seguridad & Multi-tenant"]
            end
        end

        %% Database
        DB[("PostgreSQL")]
    end

    %% Data Flow
    Admin --> UI
    Guest --> UI
    UI --> API
    
    API --> Sec
    Sec --> Sales
    Sec --> Core
    Sec --> Fin
    
    Sales --> DB
    Core --> DB
    Ops --> DB
    
    Sales -- genera --> PDF
    
    %% Integrations
    Ext <--> API
```

### Justificación de la Arquitectura
*   **Desacople Frontend-Backend**: Permite iterar la UI (Next.js) rápidamente sin tocar la lógica compleja (Python).
*   **Backend**: Python (Django REST Framework). *Python se elige para mantener la facilidad de lógica de negocio similar a Odoo.*
*   **Base de Datos**: PostgreSQL.
*   **Infraestructura**: AWS (Elastic Beanstalk / ECS + RDS). para datos relacionales críticos (dinero, reservas).

# Diseño de Interfaces

## Prototipo

**Herramienta utilizada:** [Figma/orquid, antigravity, claude]

**Enlace al prototipo interactivo:** https://emilamar-property-manager.vercel.app

<img width="1561" height="800" alt="image" src="https://github.com/user-attachments/assets/e0e7beea-8fd0-4e85-b32a-941fc7750e7c" />
<img width="1561" height="800" alt="image" src="https://github.com/user-attachments/assets/5f3956f8-862f-4b9c-a5b8-e9e8c2876865" />
<img width="1561" height="800" alt="image" src="https://github.com/user-attachments/assets/fb43e4bc-c166-46d1-a9d9-153681762596" />



---

## Prueba de prototipo



---