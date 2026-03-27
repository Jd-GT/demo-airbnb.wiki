# Resumen Ejecutivo

## 1. Historia y Antecedentes
Nuestra consultora tecnológica nació de la convergencia de cuatro estudiantes apasionados por la eficiencia operativa y la transformación digital en el sector inmobiliario. Fundada en 2026, la empresa surgió tras identificar una brecha crítica en el mercado de "Short-term Rentals": la dependencia de procesos manuales en Excel y el alto costo de las soluciones PMS internacionales para los administradores en crecimiento, en un proyecto iniciado basado en esa idea en la universidad EAFIT.

Hitos importantes en nuestra trayectoria:
- **Origen:** Identificación de los puntos de dolor de los anfitriones en Cartagena y San Andrés (2026).
- **Decisión Clave:** Apostar por una arquitectura Multi-tenant nativa en la nube para reducir costos operativos y democratizar la tecnología.
- **Evolución:** Transición de ser un equipo de desarrollo freelance a consolidarnos como una consultora especializada en soluciones PropTech (Property Technology) escalables, iniciando con nuestro primer cliente: Emilamar Alojamientos

## 2. Misión y Visión
**Misión:**
Proveer a los administradores de propiedades vacacionales herramientas tecnológicas de vanguardia, accesibles y personalizables, que eliminen la fricción operativa, optimicen sus ingresos y les permitan profesionalizar su marca sin comprometer su rentabilidad.

**Visión:**
Convertirnos para el año 2030 en el sistema operativo estándar para la gestión inmobiliaria de corto y mediano plazo en toda América Latina, siendo reconocidos por nuestra innovación en integraciones de marca blanca y nuestra capacidad para conectar eficientemente a anfitriones, inversionistas y huéspedes en un solo ecosistema digital.

## 3. Valores
Nuestra cultura organizacional se cimenta en cuatro pilares fundamentales que guían cada línea de código y cada decisión estratégica:
- **Innovación con Propósito:** No desarrollamos tecnología por vanidad, sino para resolver problemas reales del día a día del anfitrión.
- **Transparencia y Ética:** Creemos en modelos de negocio honestos, sin cargos ocultos por reserva y con un aislamiento estricto de los datos de cada cliente.
- **Calidad en la Ejecución:** Priorizamos arquitecturas robustas y escalables (API-First) que garanticen la estabilidad del negocio a largo plazo.
- **Empatía por el Usuario:** Entendemos el cansancio operativo de nuestros clientes; por eso diseñamos interfaces que simplifican, no que complican.

## 4. Descripción del Negocio
**¿Qué problema resuelve el negocio?**
Actualmente, los anfitriones y administradores de propiedades vacacionales (como alquileres de corto plazo en Cartagena y San Andrés) dependen de procesos manuales usando múltiples hojas de cálcuo de Excel para gestionar reservas y cuentas. Esto genera ineficiencias, lentitud a la hora de buscar información y dificultad para controlar qué huéspedes o canales (como comisionistas externos o WhatsApp) traen más ingresos. Al no tener la información en tiempo real y cruzada con plataformas como Airbnb y Booking, existe un alto riesgo de sobreventa (double-booking). Además, el mercado actual ofrece soluciones (PMS en la nube) que resultan muy costosas y penalizan el margen de ganancia ya que cobran por alojamiento y por reserva de manera adicional a los canales de venta.

**¿Qué hace la empresa y actividades principales?**
Somos una innovadora consultora tecnológica especializada en crear soluciones integrales para el sector proptech y alquileres a corto plazo. Nuestra principal actividad en este proyecto es el diseño, desarrollo e implementación de un Sistema de Gestión de Propiedades y Alojamientos (PMS - Property Management System) bajo un modelo Software como Servicio (SaaS). Nuestras actividades cubren desde la consultoría inicial de negocio y arquitectura, hasta el desarrollo del software con un enfoque en automatización de reservas (motor de reservas), integración con canales de venta, pasarelas de pago, finanzas por centro de costo, y gestión de clientes (CRM). 

## 5. Fundadores/Equipo de Gestión
El éxito del proyecto y la viabilidad técnica están respaldados por un equipo altamente calificado estructurado de manera estratégica para asegurar una entrega eficaz en un plazo delimitado. El equipo de gestión/desarrollo cuenta con una experiencia complementaria sólida y asume el rol de "Product Owners" durante el proceso:

- **Especialista Frontend (Frontend Lead)**: Responsable del portal web (dashboard y vistas para huéspedes) usando Next.js y React. Su experiencia en el estado global y ecosistemas API-First garantiza una interfaz moderna y personalizable para cada cliente (branding SaaS multi-tenant).
- **Arquitecto Backend (Core Builder)**: Especialista en soluciones Python/Django y servicios de nube AWS. Define la base del sistema y su seguridad, construyendo el modelo Multi-tenant que asegura que la plataforma sea escalable de forma eficiente.
- **Experto de Dominio (Domain Expert - Reservas y Precios)**: Desarrollador backend avanzado encargado del "corazón" del negocio: el motor de cálculos de precios, cotizaciones, tarifas dinámicas, y la sofisticada lógica matemática para las reservas temporales.
- **Desarrollador de Integradores (The Integrator - CRM, Finanzas y Ops)**: Encargado de todos los módulos operacionales y financieros, con habilidades sólidas en flujos CRM, control contable de caja, generación de reportes (P&L por centro de costo) y automatización de procesos posventa.

Tanto como equipo asesor tecnológico como fundadores de este producto, esta complementariedad técnica y entendimiento del ecosistema SaaS-B2B garantizan no solo el desarrollo de un Minimum Viable Product (MVP) funcional en 16 semanas, sino de una base técnica robusta, altamente escalable y enfocada en solucionar el dolor del cliente.

## 6. Productos/Servicios
**¿En qué consisten y sus características principales?**
El producto fundamental es un **Sistema Avanzado de Gestión de Alojamientos (SaaS PMS) Multi-tenant**, que cuenta con módulos especializados:
- **Gestión de Inventario Multipropiedad**: Permite que un anfitrión administre fácilmente diversas ubicaciones, habitaciones, comodidades y capacidades en un solo portal.
- **Calendario Unificado e Integración (Channel Manager)**: Mediante arquitectura de adaptadores, conecta directamente con plataformas como Airbnb y Booking para mantener sincronizados los calendarios de disponibilidad, además de soportar las ventas directas como reservas manuales desde WhatsApp.
- **Sistema de Cotización y Finanzas (Analytic Accounts)**: Un control contable que funciona por centro de costo por departamento, permitiendo separar anticipos, cobros directos, automatizar comisiones y calcular la rentabilidad real mensual (ingresos vs gastos).
- **Módulo Operativo (Mantenimiento y Staff)**: Capacidad para disparar tareas automáticas al equipo logístico, como notificaciones de limpieza tras check-outs.
- **CRM Inmobiliario (Leads y Comunicación)**: Centraliza la base de datos de huéspedes, facilitando la identificación de clientes recurrentes. Además, incluye automatización de comunicaciones previas a la llegada vía email / WhatsApp con instrucciones para el huésped.

**¿Cómo resuelven problemas o satisfacen necesidades y la innovación involucrada?**
La innovación clave radica en su **arquitectura técnica** (Decoupled, API-First, y Monolito Modular Backend) combinada con el modelo **Multi-tenant**. Esto significa que es un sistema que tiene bajos costos de infraestructura gracias a una única base de datos aislada lógicamente (Tenant ID), lo que permite ofrecer al mercado una plataforma asequible, eliminando las comisiones abusivas por reserva de otros competidores.
El sistema resuelve la descentralización de la información y centraliza tanto los requerimientos contables como los operativos. Permite automatizar operaciones de alto volumen con bajos recursos humanos; evitar el riesgo de un doble bloqueo en fechas; medir métricas (porcentaje de ocupación, tarifas promedio nocturnas); y ofrecer al huésped un "Portal Read-Only" amigable y con marca propia del alojamiento, dando gran valor agregado y prestigio a los administradores de los inmuebles.

## 7. Mercado Objetivo
**¿A qué público o segmento se dirige el negocio?**
El mercado objetivo fundamental son las **empresas de gestión de propiedades a corto plazo (Property Management Companies), anfitriones profesionales, e inmobiliarias** enfocadas en turismo que administran múltiples ubicaciones y que buscan llevar su marca al siguiente nivel.

**Perfil del Cliente y Buyer Persona:**
- **Demográfico:** Administradores de inmuebles, gerentes de operaciones turísticas, emprendedores y propietarios de viviendas vacacionales, típicamente de 30 a 55 años.
- **Geográfico:** Inicialmente, el mercado latinoamericano (con foco temprano en Colombia: Cartagena, San Andrés, Medellín), un mercado en alto crecimiento de turismo internacional y local que demanda agilidad operativa y mejor gestión de reservas en zonas de alta rotación.
- **Psicográfico:** Son perfiles muy atareados operativamente. Valoran la eficiencia, buscan reducir la carga administrativa y el trabajo repetitivo, tienen conocimientos básicos pero están frustrados con el uso empírico de Excel. Quieren profesionalizar su imagen ante el huésped (crear su propia marca/portal) sin necesidad de gastar mucho capital inicial o lidiar con sistemas técnicos complejos.
  
**¿Por qué este mercado es relevante?**
El mercado de alquileres vacacionales se ha profesionalizado. Cada vez hay más anfitriones que administran 3, 5 o 20 propiedades. Las tendencias actuales, post-crecimiento plataformas líderes como Airbnb, muestran que estos anfitriones quieren independizarse parcialmente creando venta directa para no depender únicamente de algoritmos de un tercero y no pagar altas comisiones por su venta. Nuestra empresa se conecta con ellos ofreciendo un PMS "marca blanca" fácil de usar que soluciona inmediatamente el dolor de la gestión descentralizada.

## 8. Competencia
**Posicionamiento de la Competencia:**
El panorama competitivo de PMS y Channel Managers (Cloud-based platforms) incluye soluciones como Guesty, Hostaway, Lodgify, o Smoobu. Estos competidores directos están bien posicionados internacionalmente y ofrecen soluciones completas, sin embargo, su modelo de negocio suele consistir en:
1. Una tarifa fija mensual muy alta.
2. Cobro de licencia por cada alojamiento extra añadido a la plataforma.
3. El cobro de un porcentaje (%) adicional por CADA reserva que pasa por el sistema, lo cual castiga la rentabilidad de las propiedades.

A su vez, la **competencia indirecta** sigue siendo el "status quo": hojas de cálculo interconectadas en Excel/Google Sheets o la gestión rudimentaria desde WhatsApp y los propios calendarios nativos de Airbnb.

**Ventajas Competitivas:**
- **Estructura de Costos Justa (Precios predecibles):** Frente al encarecimiento que imponen los competidores globales en cada reserva generada, nuestra ventaja es democratizar la tecnología cobrando de manera transparente, sin castigar el volumen de reservas (gracias al bajo costo que nos permite nuestra arquitectura Cloud y multi-tenant).
- **Enfoque Multi-tenant SaaS y Personalización de Marca:** Desde el día uno, nuestra plataforma prioriza que el administrador posea su propia identidad corporativa frente al cliente final, algo por el que la competencia suele cobrar en los tiers "Premium".
- **Facilidad de Integración Latinoamericana:** Una integración nativa profunda enfocada en nuestro mercado (Booking y Whatsapp - clave en la región para conversiones directas), abarcando funcionalidades de flujos completos desde "lead" hasta "checkout", ofreciendo así innovación técnica inmediata en lugar de módulos aislados.

## 9. Objetivos a Corto, Medio y Largo Plazo
**Objetivos a Corto Plazo (1 a 5 meses):**
- **Lanzamiento del MVP (Producto Mínimo Viable):** Desarrollar e implementar la versión inicial del software en un plazo de 16 semanas (4 meses), garantizando el funcionamiento del motor de reservas, el esquema Multi-tenant y la conexión básica de channel manager (Airbnb/Booking).
- **Adopción del Piloto Operativo:** Lograr que la empresa cliente principal (los anfitriones de Cartagena y San Andrés) migren el 100% de su operación desde los archivos Excel hacia el nuevo PMS durante el primer mes posterior al lanzamiento.

**Objetivos a Medio Plazo (1 año):**
- **Estabilidad y Adquisición Inicial:** Adquirir 15 nuevos clientes (empresas de administración de propiedades o anfitriones independientes) en el mercado colombiano mediante estrategias de marketing digital enfocadas a property managers.
- **Desarrollo de Funcionalidades Avanzadas:** Integrar el 100% de los módulos adicionales propuestos, incluyendo la comunicación automatizada de check-in/check-out vía WhatsApp oficial (API) y la facturación dinámica automática.

**Objetivos a Largo Plazo (3 a 5 años):**
- **Consolidación de Marca y Mercado:** Alcanzar una participación del 10% en el mercado de software para property managers medianos en Latinoamérica, logrando una cartera activa de más de 500 empresas de administración de propiedades.
- **Internacionalización y Ecosistema Integral:** Expandir la fuerza de ventas hacia México, Chile y España, y evolucionar la plataforma de un simple PMS a un ecosistema y marketplace en donde intermediarios (comisionistas), inversionistas inmobiliarios y anfitriones interactúan fluidamente en la misma plataforma SaaS.

# 3. Análisis del Mercado
### Sistema de Gestión de Propiedades Vacacionales (PMS SaaS) — Mercado de Short-Term Rentals

---

## 3.1 Investigación de Mercado

### Contexto Global

El mercado global de software para gestión de propiedades (Property Management Software) es uno de los segmentos tecnológicos de mayor crecimiento en el sector inmobiliario. Según múltiples firmas de investigación, el mercado fue valorado entre **USD 3,6 y 6,1 mil millones en 2024–2025**, con proyecciones que lo llevan entre **USD 5,9 y 13,2 mil millones para 2032**, creciendo a un CAGR de entre **6,4% y 10,1% anual**. Este crecimiento está impulsado por:

- La rápida adopción de soluciones en la nube (SaaS/Cloud), que representaron el **61–72% del mercado en 2025**.
- La digitalización acelerada del sector inmobiliario post-pandemia.
- La integración de inteligencia artificial (IA) para automatización de tareas como comunicación con huéspedes, precios dinámicos y mantenimiento predictivo.
- La expansión del segmento residencial y de short-term rentals (STR), que lidera con el **58–66% del mercado**.
- El crecimiento de plataformas OTA (Online Travel Agencies) como Airbnb y Booking.com, que obliga a los administradores a buscar herramientas de channel management integradas.

Norteamérica domina el mercado global con una participación del **39–46%** en 2024–2025. Sin embargo, **Asia Pacífico y América Latina son las regiones de más rápido crecimiento**, con CAGRs proyectados de 12–13% para el período 2025–2031.

### Contexto Colombia y América Latina

Colombia se ha consolidado como uno de los mercados de alquileres temporales más dinámicos de la región:

- En 2023, Colombia generó **USD 436 millones** en ingresos por short-term rentals, posicionándose como el **tercer país de América Latina** con mayor facturación en este segmento, por detrás de Brasil y México.
- El mercado colombiano registró un crecimiento del **19,6% en ingresos** en 2023, con aproximadamente **85.000 propiedades** listadas en plataformas digitales.
- Las viviendas turísticas inscritas en el Registro Nacional de Turismo (RNT) crecieron un **380% entre 2022 y 2024**, evidenciando una formalización acelerada del sector.
- Las ciudades líderes son **Medellín, Cartagena, Bogotá, Santa Marta y San Andrés**. Medellín, Bogotá y Cartagena concentran el **46% de la oferta nacional** de rentas cortas.
- San Andrés tiene la mayor concentración proporcional del país: **98,3 propiedades listadas por cada 1.000 viviendas**, la más alta del país.
- Cartagena lidera en ingresos: mercados como Cartagena, Islas del Rosario y Santa Fe de Antioquia superan los **$100 millones COP promedio por inmueble al año**.
- Las tarifas en plataformas como Airbnb crecieron un **16,9% entre 2022 y 2024**, con Medellín (+33,1%) y Cartagena (+13,7%) como líderes del incremento.
- En 2024, Airbnb estimó que su actividad generó un **impacto económico de más de 10,6 billones de pesos** en Colombia y apoyó más de **215.000 empleos**.

### Tendencias del Mercado

- **Profesionalización del anfitrión**: Cada vez más gestores administran carteras de 5 a 50+ propiedades, requiriendo herramientas de automatización y control centralizado.
- **Independización de OTAs**: Los administradores buscan crear canales de venta directa para reducir las comisiones de Airbnb (3%) y Booking.com (15–20%).
- **Adopción de tecnología PropTech**: El uso de PMS en Colombia es aún incipiente; la mayoría de operadores medianos sigue usando hojas de cálculo o la gestión nativa de las plataformas.
- **Formalización regulatoria**: El crecimiento del RNT y las presiones regulatorias del gobierno colombiano incentivan la adopción de sistemas de gestión que faciliten el cumplimiento normativo (Ley 2068 de 2020).
- **WhatsApp como canal de venta dominante en LATAM**: A diferencia de otros mercados, en Colombia y América Latina, WhatsApp es un canal de conversión de reservas crítico, lo que diferencia las necesidades de los operadores latinoamericanos frente a sus pares en EE.UU. o Europa.

---

## 3.2 Segmentación del Mercado

El mercado objetivo se puede segmentar en tres dimensiones principales:

### Por Tamaño del Operador

| Segmento | Descripción | Necesidad tecnológica |
|---|---|---|
| **Micro-anfitrión** | 1–3 propiedades, gestión personal | Herramientas básicas de calendario y sincronización |
| **Anfitrión en crecimiento** | 4–20 propiedades, equipo pequeño | PMS accesible, channel manager, automatización básica |
| **Property Manager profesional** | 20–100 propiedades, operación estructurada | PMS completo, finanzas por centro de costo, CRM, reportes |
| **Empresa de gestión inmobiliaria** | 100+ propiedades, múltiples clientes/propietarios | ERP-like, white-label, multi-tenant, API-First |

**Nuestro foco principal:** anfitriones en crecimiento y property managers profesionales (segmentos 2 y 3), que representan el mayor dolor operativo y la mayor disposición a pagar por soluciones SaaS asequibles.

### Por Geografía

| Prioridad | Mercado | Justificación |
|---|---|---|
| **Fase 1** | Cartagena, San Andrés | Alta densidad de STR, primer cliente piloto, alta facturación promedio por propiedad |
| **Fase 2** | Medellín, Bogotá, Santa Marta | Ciudades con mayor volumen de oferta; Medellín en top global de Airbnb |
| **Fase 3** | Colombia nacional | Expansión a mercados secundarios: Eje Cafetero, Boyacá, Costa Pacífica |
| **Fase 4** | América Latina | México, Chile, España — mercados con similar perfil cultural y digital |

### Por Perfil Psicográfico

- **El operador abrumado**: Administra 5–15 propiedades con Excel y WhatsApp. Siente el caos operativo a diario. Quiere orden, no más tecnología compleja.
- **El empresario escalando**: Ya tiene procesos, pero necesita visibilidad financiera real (P&L por propiedad), automatización de check-in/out y reportes para sus inversores o propietarios.
- **El diferenciador de marca**: Quiere dejar de depender solo de Airbnb y crear su propio portal de reservas directas con su identidad corporativa.

---

## 3.3 Clientes Objetivo

### Perfil del Buyer Persona Principal

**Nombre ficticio:** Diego Martínez — *"El Property Manager Profesional"*

- **Rol:** Gerente de operaciones / fundador de empresa de gestión vacacional
- **Edad:** 32–50 años
- **Ubicación:** Cartagena, San Andrés o Medellín, Colombia
- **Portafolio:** 8–40 propiedades bajo administración (apartamentos, casas de playa, fincas)
- **Canales de venta actuales:** Airbnb, Booking.com, WhatsApp, Venta directa informal
- **Herramientas actuales:** Excel/Google Sheets, calendarios nativos de Airbnb, WhatsApp Business
- **Dolores principales:**
  - Riesgo constante de double-booking entre canales
  - No tiene visibilidad en tiempo real de ingresos vs. gastos por propiedad
  - Pierde tiempo en tareas repetitivas: envío de instrucciones, cobros, asignación de limpieza
  - No puede escalar porque todo depende de su memoria y disponibilidad
  - Las soluciones como Guesty o Hostaway le cobran comisión por cada reserva, castigando su margen
- **Motivaciones:**
  - Profesionalizar su marca ante propietarios e inversionistas
  - Tener un portal propio de reservas directas (white-label)
  - Reducir el tiempo operativo para enfocarse en crecer su portafolio
  - Controlar la rentabilidad real de cada propiedad mes a mes

### Criterios de Compra

- **Precio predecible** sin comisiones por reserva
- **Facilidad de uso** — no quiere pasar semanas en onboarding
- **Integración real con Airbnb, Booking y WhatsApp**
- **Soporte en español** y cercanía cultural
- **Personalización de marca** (portal para sus huéspedes)

---

## 3.4 Análisis de Competencia

---

### COMPETENCIA DIRECTA — Software PMS para Short-Term Rentals

#### Mapa de Cuotas de Mercado Global (STR/Vacation Rental PMS)

```mermaid
pie title Participación de Mercado Global — PMS Short-Term Rentals (2024-2025)
    "Guesty" : 22
    "Hostaway" : 19
    "Lodgify" : 16
    "Smoobu" : 10
    "Hostfully" : 8
    "iGMS / Turno" : 7
    "Otros (Escapia, Tokeet, Beds24, etc.)" : 18
```

> **Nota metodológica:** Las cuotas de mercado de PMS para STR no son reportadas públicamente como un único mercado consolidado. Los porcentajes anteriores son estimaciones basadas en rankings de adopción por plataformas como Capterra, G2, AirDNA y reportes de industria (2024–2025). Reflejan presencia relativa, no ingresos absolutos.

---

#### Mapa de Presencia en Colombia (PMS Short-Term Rentals)

```mermaid
pie title Presencia en Colombia — PMS para Alquileres Vacacionales (2025)
    "Lodgify (más usado en Col.)" : 28
    "Smoobu" : 20
    "Hostaway" : 15
    "Loggro Alojamientos (local)" : 12
    "MiniHotel PMS (local/regional)" : 10
    "Guesty" : 8
    "Otros (Cloudbeds, Tokeet, etc.)" : 7
```

> **Nota:** En Colombia, Lodgify y Smoobu dominan el segmento de pequeños y medianos operadores vacacionales por su relación precio-accesibilidad y disponibilidad en español. Loggro y MiniHotel son soluciones con fuerte presencia local por su adaptación a normativa colombiana (DIAN, RNT). Guesty y Hostaway están presentes pero son percibidas como caras para el mercado colombiano típico.

---

#### Tabla de Fortalezas y Debilidades — Competidores Directos

| Empresa | Origen | Enfoque | Fortalezas | Debilidades |
|---|---|---|---|---|
| **Guesty** | Israel/EE.UU. | Grandes operadores (10–1000+ props) | Plataforma más completa del mercado, +250 ingenieros en R&D, automatización avanzada, marca reconocida globalmente, integraciones nativas con 100+ canales | Precio muy elevado (comisión por reserva + tarifa fija), soporte lento para clientes pequeños, curva de aprendizaje alta, no adaptado a LATAM |
| **Hostaway** | Finlandia/Canadá | Medianos y grandes (10–500+ props) | Excelente channel manager, gran marketplace de integraciones, onboarding sólido, 97% satisfacción reportada | Precio basado en cotización personalizada (sin transparencia), herramientas avanzadas son add-ons pagos, no muy conocido en Colombia |
| **Lodgify** | España | Pequeños/medianos con foco en web directa | Interfaz muy amigable, constructor de sitios web + motor de reservas integrado, disponible en español, precio escalonado accesible | Channel manager menos robusto que competidores, analítica limitada, transacciones con 1,9% de comisión en plan básico, soporte solo en niveles premium |
| **Smoobu** | Alemania | Micro y pequeños anfitriones (1–20 props) | Precio transparente y asequible (desde ~$26 USD/mes), sin comisiones por reserva, soporte telefónico, todo en uno, fácil de usar | No escala bien más allá de 20 propiedades, funcionalidades avanzadas limitadas (sin P&L real, sin multi-tenant), reportes básicos, no adaptado para administradores con múltiples clientes/propietarios |
| **Hostfully** | EE.UU. | Pequeños/medianos con foco en CRM | Buena automatización de guest experience, portal de propietarios, marca personalizable en algunos tiers | Menor presencia en LATAM, soporte en inglés principalmente, precio medio-alto |
| **iGMS / Turno** | Canadá | Automatización multi-plataforma | Fuerte en automatización de mensajes y coordinación de limpieza | Funcionalidades limitadas en finanzas y reportes, no es un PMS completo |
| **Loggro Alojamientos** | Colombia | Hoteles y alojamientos locales | 100% local, integración con DIAN (facturación electrónica), conocimiento normativo colombiano, soporte local | Orientado más a hoteles formales que a STR, menor integración con Airbnb/Booking, menos funciones de channel manager |
| **MiniHotel PMS** | Argentina/Colombia | Hoteles pequeños y renta temporal | Cumple normativa colombiana (TRA, DIAN), integra MercadoPago y Stripe, precio accesible para el mercado | Diseño más orientado a hotelería tradicional, menor foco en la experiencia de marca blanca para STR |

---

### COMPETENCIA INDIRECTA — Herramientas Genéricas y Status Quo

#### Mapa de Presencia Global — Competencia Indirecta

```mermaid
pie title Métodos de Gestión Indirectos Usados Globalmente (Operadores sin PMS dedicado)
    "Excel / Google Sheets" : 38
    "Calendarios nativos Airbnb/Booking" : 28
    "WhatsApp + gestión manual" : 18
    "Herramientas genéricas (Notion, Trello, Airtable)" : 10
    "Email y hojas de cálculo combinadas" : 6
```

#### Mapa de Presencia en Colombia — Competencia Indirecta

```mermaid
pie title Métodos de Gestión Usados en Colombia (Operadores sin PMS dedicado, ~2024)
    "Excel / Google Sheets" : 42
    "Calendarios nativos Airbnb/Booking" : 30
    "WhatsApp Business (gestión manual)" : 20
    "Herramientas genéricas (Notion, Airtable)" : 5
    "Combinación email + tabla manual" : 3
```

> **Nota:** En Colombia, la altísima penetración de WhatsApp como canal de comunicación y ventas hace que la gestión vía WhatsApp + Excel sea la solución más usada por operadores medianos. Esta es, de hecho, la mayor competencia indirecta: el *status quo* que nuestro producto debe reemplazar.

---

#### Tabla de Fortalezas y Debilidades — Competidores Indirectos

| Herramienta | Tipo | Fortalezas | Debilidades |
|---|---|---|---|
| **Excel / Google Sheets** | Hoja de cálculo | Costo cero (o mínimo), flexible, familiar para todos los niveles de usuario, personalizable | No actualiza calendarios en tiempo real, alto riesgo de double-booking, no escala con el volumen, errores humanos frecuentes, sin analítica automática, requiere trabajo manual constante |
| **Calendarios nativos de Airbnb/Booking** | Panel OTA | Gratuito, directamente integrado con la plataforma, fácil de usar para 1–2 propiedades | Solo cubre una plataforma a la vez, sin consolidación de datos, sin finanzas, sin gestión de staff, dependencia total de la OTA y sus algoritmos/comisiones |
| **WhatsApp Business** | Mensajería | Omnipresente en Colombia, canal preferido por huéspedes, bajo costo, permite envío de documentos e instrucciones | No tiene funciones de reserva ni calendario, gestión 100% manual, imposible de escalar con muchas propiedades simultáneas, sin trazabilidad financiera |
| **Notion / Airtable** | Herramientas de productividad | Flexibles, bases de datos relacionales, interfaces atractivas, colaboración en equipo | No tienen integraciones nativas con OTAs, no bloquean calendarios en tiempo real, no calculan precios dinámicos, requieren configuración técnica avanzada, sin soporte especializado en hospitalidad |
| **Google Calendar** | Calendario digital | Gratuito, fácil de compartir con el equipo, sincronizable por iCal | Solo gestiona fechas, sin ninguna lógica de negocio (precios, datos de huéspedes, cobros, reportes), no evita double-bookings automáticamente |
| **Email + tabla manual** | Comunicación tradicional | Universal, sin costo adicional, fácil de entender | Completamente manual, lento, sin automatización, imposible de escalar, alto riesgo de errores y pérdida de información |

---

## Resumen de Posicionamiento Competitivo

Nuestro PMS SaaS multi-tenant se posiciona en el espacio donde la competencia directa internacional resulta demasiado costosa o compleja, y donde las herramientas indirectas ya no son suficientes para un operador en crecimiento:

- **vs. Guesty/Hostaway:** Mismas capacidades core, a una fracción del precio. Sin comisiones por reserva. Con soporte en español y entendimiento del mercado colombiano y latinoamericano (WhatsApp nativo, normativa local).
- **vs. Lodgify/Smoobu:** Más robusto en finanzas por centro de costo, más orientado a operadores con múltiples clientes/propietarios, arquitectura multi-tenant que permite escalar sin costos proporcionales.
- **vs. Excel/WhatsApp:** Automatización real de operaciones, eliminación del riesgo de double-booking, visibilidad financiera en tiempo real y profesionalización de la marca ante el huésped final.
- **vs. Loggro/MiniHotel:** Mayor foco en el canal STR moderno (Airbnb, Booking, WhatsApp), arquitectura más moderna (API-First, cloud-native), experiencia de marca blanca para el property manager.

# 4. Producto o Servicio

## 4.1 Descripción del Producto/Servicio

**¿Qué es y para quién está diseñado?**

Nuestro producto es un **Sistema de Gestión de Propiedades Vacacionales (PMS) bajo modelo SaaS multi-tenant**, diseñado específicamente para property managers y anfitriones profesionales en Latinoamérica que administran entre 4 y 100 propiedades de corto plazo. La plataforma centraliza en un solo ecosistema digital todo lo que hoy estos operadores resuelven con hojas de cálculo, WhatsApp y los paneles nativos de Airbnb o Booking.com.

**¿Qué problema atiende?**

El problema central es la **descentralización operativa y financiera**: los administradores no tienen visibilidad en tiempo real de su inventario de fechas, sus ingresos por propiedad ni el desempeño de sus canales de venta. Esto genera riesgo constante de doble reserva (*double-booking*), pérdida de tiempo en tareas repetitivas (instrucciones al huésped, asignación de limpieza, cobros manuales) e imposibilidad de escalar sin contratar más personal. A su vez, las soluciones existentes en el mercado son excesivamente costosas por su modelo de cobro por reserva.

**Funcionalidades esenciales del producto:**

- **Motor de reservas y calendario unificado:** sincronización en tiempo real con Airbnb y Booking.com mediante arquitectura de adaptadores (channel manager), previniendo el double-booking de forma automática.
- **Gestión de inventario multipropiedad:** administración centralizada de ubicaciones, habitaciones, comodidades y capacidades desde un solo panel.
- **Sistema de cotización y finanzas por centro de costo:** control contable separado por propiedad o departamento, con cálculo de anticipos, comisiones y rentabilidad mensual real (P&L).
- **Módulo operativo (mantenimiento y staff):** disparo automático de tareas al equipo logístico (limpieza, check-in, mantenimiento) tras eventos del sistema.
- **CRM inmobiliario:** base de datos centralizada de huéspedes, identificación de clientes recurrentes y automatización de comunicaciones pre-llegada por email y WhatsApp.
- **Portal de huésped con marca propia (white-label):** vista personalizada con la identidad corporativa del administrador, ofreciendo al huésped una experiencia profesional sin intermediarios visibles.

**Estado actual — Alcance del MVP (16 semanas):**

La versión inicial incluye el motor de reservas, el esquema multi-tenant, la sincronización básica con Airbnb y Booking.com, el módulo financiero por centro de costo y el portal white-label de huésped. El primer cliente piloto (Emilamar Alojamientos, Cartagena y San Andrés) migrará su operación completa desde Excel durante el primer mes post-lanzamiento.

**¿Qué queda fuera en esta fase MVP?**

- Integración con la API oficial de WhatsApp Business (automatización de mensajes de check-in/out): prevista para el mes 6–8.
- Facturación electrónica automática (DIAN) y cumplimiento normativo RNT: segunda iteración post-MVP.
- Precios dinámicos con inteligencia artificial y recomendaciones de tarifa: hoja de ruta de largo plazo.
- Módulo marketplace para comisionistas e inversionistas: objetivo de la versión 2.0.

**Integraciones y requisitos técnicos críticos:**

La arquitectura es **Decoupled, API-First y Monolito Modular en backend (Python/Django sobre AWS)**, con frontend en Next.js/React. La base de datos es multi-tenant con aislamiento lógico por Tenant ID, lo que garantiza la privacidad de datos entre clientes y reduce significativamente los costos de infraestructura al escalar.

---

## 4.2 Propuesta de Valor

**Beneficio principal y medible:**

Un property manager que hoy administra 15 propiedades con Excel y WhatsApp dedica en promedio entre 3 y 5 horas diarias a tareas manuales repetitivas (responder consultas, bloquear fechas manualmente, generar reportes, asignar limpieza). Con nuestro PMS, ese tiempo se reduce en un estimado del **60–70%**, eliminando el riesgo de double-booking y entregando un estado financiero real por propiedad en tiempo real, sin necesidad de formación técnica avanzada.

**Diferenciador defendible:**

| Dimensión | Competidores globales (Guesty, Hostaway) | Nuestra solución |
|---|---|---|
| **Costo** | Tarifa fija + comisión por reserva (1–3% del ingreso bruto) | Tarifa fija mensual predecible, **sin comisiones por reserva** |
| **Escalabilidad de precio** | Aumenta con cada propiedad y cada reserva | Bajo costo marginal gracias a arquitectura multi-tenant |
| **Adaptación al mercado** | Diseño para EE.UU./Europa; soporte mayormente en inglés | Nativo para LATAM: WhatsApp, normativa colombiana, soporte en español |
| **Marca del operador** | White-label disponible solo en tiers premium | White-label incluido desde el plan base |
| **Finanzas por propiedad** | Módulo adicional o limitado | P&L por centro de costo integrado en el core del sistema |

**¿Por qué es creíble?**

- El equipo fundador tiene experiencia directa en el ecosistema: identificó el problema de primera mano con anfitriones reales en Cartagena y San Andrés.
- Ya existe un cliente piloto comprometido (Emilamar Alojamientos), lo que valida la disposición a pagar y el dolor real del segmento.
- La arquitectura técnica elegida (multi-tenant, cloud-native) es la misma que usan los líderes globales, pero aplicada a una estructura de costos optimizada para el mercado latinoamericano.
- Colombia es el tercer mercado de short-term rentals en América Latina (USD 436 millones en 2023) con baja penetración de PMS dedicados, lo que representa una ventana de oportunidad real y cuantificable.

**¿Por qué elegiría esta solución primero?**

Porque es la única opción que combina el poder funcional de un PMS empresarial (channel manager, finanzas, CRM, white-label) con un precio justo y sin penalizar el volumen de reservas — exactamente el punto de dolor más mencionado por los property managers colombianos frente a las alternativas globales.

---

## 4.3 Ciclo de Vida del Producto

### Etapas del Ciclo de Vida

**Etapa 1 — Introducción / MVP (Meses 1–5)**

- **Objetivo:** Validar el producto en condiciones reales de operación con el cliente piloto.
- **Métricas clave:** Tasa de adopción del piloto (meta: 100% migración desde Excel en el primer mes), número de reservas procesadas sin errores, tiempo de onboarding, NPS del usuario.
- **Criterio de paso:** El cliente piloto opera de forma autónoma durante 30 días consecutivos sin incidencias críticas y sin volver a usar Excel para tareas core.
- **Política de soporte:** Soporte directo del equipo fundador, respuesta máxima en 4 horas. Actualizaciones semanales de corrección de bugs.

**Etapa 2 — Crecimiento / Adquisición (Meses 6–18)**

- **Objetivo:** Escalar a 15 clientes activos en el mercado colombiano, completar los módulos avanzados (WhatsApp API, facturación electrónica) y establecer procesos de onboarding replicables.
- **Métricas clave:** MRR (Monthly Recurring Revenue), tasa de churn mensual (meta: <3%), tiempo promedio de onboarding de nuevos clientes, número de propiedades gestionadas en la plataforma.
- **Criterio de paso:** Alcanzar $USD 10.000 MRR estable con churn inferior al 3% mensual y al menos 3 referencias activas de clientes.
- **Política de soporte:** Portal de soporte en línea, SLA de respuesta en 8 horas hábiles. Actualizaciones de funcionalidades cada 4–6 semanas con release notes en español.

**Etapa 3 — Madurez / Consolidación (Año 2–3)**

- **Objetivo:** Ser el PMS de referencia para property managers medianos en Colombia. Consolidar 100+ clientes activos, integrar el módulo marketplace y comenzar expansión regional.
- **Métricas clave:** Participación de mercado en Colombia, NPS sostenido >50, tasa de expansión de cuentas (upsell), ingresos por cliente por año.
- **Criterio de paso:** Penetración del 5% del mercado objetivo colombiano y primer cliente internacional activo.
- **Política de soporte:** Customer Success Manager dedicado para cuentas >20 propiedades. SLA de 4 horas para incidencias críticas. Actualizaciones de producto trimestrales con hoja de ruta pública.

**Etapa 4 — Expansión / Internacionalización (Año 3–5)**

- **Objetivo:** Ingresar a México, Chile y España. Evolucionar de PMS a ecosistema marketplace donde interactúan anfitriones, comisionistas e inversionistas.
- **Métricas clave:** ARR por país, número de transacciones en el marketplace, tiempo de adaptación normativa por mercado.

### Riesgos de Obsolescencia y Estrategia de Evolución

- **Riesgo principal:** Que Airbnb o Booking.com restrinjan el acceso a su API para terceros, limitando la sincronización del channel manager. **Mitigación:** Diversificar integraciones (iCal, Vrbo, Expedia) y priorizar el canal de venta directa (white-label) como alternativa independiente.
- **Riesgo secundario:** Entrada de un competidor global (Guesty, Hostaway) con estrategia de precios agresiva para LATAM. **Mitigación:** Profundizar la ventaja de adaptación local (WhatsApp nativo, normativa colombiana, soporte en español) que los jugadores globales tardan años en replicar.
- **Riesgo tecnológico:** Deuda técnica por decisiones tempranas de arquitectura. **Mitigación:** La arquitectura API-First y modular desde el día uno permite reemplazar o actualizar componentes sin reconstruir el sistema completo.
- **Estrategia de retiro:** En caso de discontinuación del producto, se garantizará a los clientes un período mínimo de 12 meses de aviso previo, exportación completa de sus datos en formato estándar (CSV/JSON) y acompañamiento en la migración hacia plataformas alternativas, en línea con nuestros valores de transparencia y ética.

---

# Documentación de Calidad de Software - Backend

## 1. Estándares de Nombramiento

### 1.1 Justificación

Se utilizan los estándares oficiales de Python y Django para mantener consistencia, legibilidad y facilitar la colaboración entre desarrolladores. Seguir estándares reconocidos por la comunidad reduce la curva de aprendizaje para nuevos miembros del equipo y mejora el mantenimiento del código.

### 1.2 Estándares Python (Django REST Framework)

**Referencias:**
- [PEP 8 - Style Guide for Python Code](https://peps.python.org/pep-0008/)
- [Django Coding Style](https://docs.djangoproject.com/en/5.0/internals/contributing/writing-code/coding-style/)

| Elemento | Convención | Ejemplo |
|----------|------------|---------|
| Clases | PascalCase | `PropertySerializer`, `ReservationViewSet` |
| Funciones | snake_case | `get_property()`, `create_reservation()` |
| Variables | snake_case | `base_price`, `tenant_id` |
| Constantes | UPPER_SNAKE_CASE | `MAX_GUESTS`, `DEFAULT_STATUS` |
| Archivos | snake_case | `serializers.py`, `views.py` |
| Paquetes | snake_case | `apps.booking.services` |

**Ejemplos de código:**
```python
class PropertySerializer(serializers.ModelSerializer):
    """Serializer for Property model."""
    
    base_price = serializers.DecimalField(max_digits=10, decimal_places=2)
    capacity_adults = serializers.IntegerField()
    
    def get_amenities(self, obj):
        return obj.amenities.all()


def calculate_total(base_price: int, cleaning_fee: int) -> int:
    """Calculate total price including cleaning fee."""
    return base_price + cleaning_fee
```

---

## 2. Análisis Estático de Código

### 2.1 Justificación

El análisis estático de código permite detectar errores, vulnerabilidades y violaciones de estilo antes de ejecutar el código. Esto reduce bugs en producción, mejora la calidad del código y enforcea los estándares de nombrado de forma automática.

### 2.2 Herramienta Utilizada: Ruff

**¿Qué es Ruff?**
Ruff es un linter y formateador ultrarrápido para Python, escrito en Rust. Es hasta 10-100x más rápido que herramientas tradicionales como flake8 o pylint.

**Referencias:**
- [Ruff - GitHub](https://github.com/astral-sh/ruff)
- [Ruff Documentation](https://docs.astral.sh/ruff/)

**Justificación de elección:**
- Velocidad extrema (escrito en Rust)
- Combina linter y formateador en una sola herramienta
- Amplia comunidad y soporte activo
- Configuración simple mediante archivos TOML
- Detecta y corrige automáticamente errores de estilo

**Configuración actual (`ruff.toml`):**

```toml
target-version = "py311"

[lint]
select = [
    "E",   # pycodestyle errors
    "W",   # pycodestyle warnings
    "F",   # pyflakes
    "I",   # isort (ordenamiento de imports)
    "B",   # flake8-bugbear (bugs comunes)
    "C4",  # flake8-comprehensions (mejores comprehensions)
    "UP",  # pyupgrade (sintaxis moderna de Python)
]
ignore = [
    "E501",  # line too long (manejado por formateador)
    "B008",  # no realizar llamadas a funciones en argumentos por defecto
]

[lint.per-file-ignores]
"__init__.py" = ["F401"]

[format]
quote-style = "single"
```

**Explicación de configuración:**
- `target-version = "py311"`: Compatible con Python 3.11
- `select`: Reglas activas (errores, warnings, imports, bugs, comprehensions, sintaxis moderna)
- `ignore`: Reglas ignoradas (E501 para líneas largas, B008 para defaults complejos)
- `per-file-ignores`: Ignora F401 (import no usado) en `__init__.py`
- `quote-style = "single"`: Usa comillas simples

**Reglas activas:**

| Regla | Descripción |
|-------|-------------|
| E, W (pycodestyle) | Errores y warnings de estilo Python |
| F (pyflakes) | Errores básicos de Python |
| I (isort) | Ordenamiento de imports |
| B (flake8-bugbear) | Patrones de bugs comunes |
| C4 (comprehensions) | Mejores prácticas de list/dict comprehensions |
| UP (pyupgrade) | Sintaxis moderna de Python |

---

## 3. Comandos

### Instalación

```bash
pip install -r requirements.txt
```

### Ejecución

```bash
# Ejecutar análisis
ruff check .

# Corregir errores automáticamente
ruff check --fix .

# Formatear código
ruff format .
```

---

# Reporte de Cobertura de Pruebas

## Resumen General

| Métrica | Valor |
|---------|-------|
| **Total de Tests** | 5 |
| **Líneas Totales** | 1,063 |
| **Líneas Cubiertas** | 889 |
| **Líneas Sin Cubrir** | 174 |
| **Cobertura Total** | **84%** |

## Resultados de Tests

```
Ran 5 tests in 2.274s

OK
```

## Cobertura por Módulo

### Módulos con Alta Cobertura (90%+)

| Módulo | Cobertura |
|--------|-----------|
| apps.booking.tests | 100% |
| apps.core.tests | 100% |
| apps.booking.models | 96% |
| demoairbnb.settings | 96% |
| apps.crm.models | 95% |
| apps.booking.views | 95% |
| apps.inventory.views | 94% |
| apps.inventory.models | 92% |
| apps.core.constants | 92% |
| apps.core.models | 91% |

### Módulos con Cobertura Media (70-89%)

| Módulo | Cobertura |
|--------|-----------|
| apps.booking.serializers | 87% |
| apps.core.permissions | 85% |
| apps.booking.services | 84% |
| manage.py | 82% |
| apps.core.services | 80% |
| apps.core.views | 77% |
| apps.core.managers | 70% |
| apps.core.serializers | 70% |
| apps.core.middleware | 71% |

### Módulos con Baja Cobertura (<70%)

| Módulo | Cobertura |
|--------|-----------|
| apps.inventory.serializers | 55% |
| apps.crm.views | 66% |
| apps.crm.serializers | 47% |
| apps.finance.urls | 0% |
| demoairbnb.asgi | 0% |
| demoairbnb.wsgi | 0% |

## Análisis

### Fortalezas
- Tests unitarios cubriendo los flujos principales de **booking** y **core**
- Modelos bien cubiertos (91-100%)
- Views de booking e inventory con alta cobertura (94-95%)

### Áreas de Mejora
- **Serializers** de CRM e Inventory tienen baja cobertura (47-55%)
- **Finance** app no tiene tests (urls al 0%)
- **Middleware** y **managers** de core tienen cobertura baja (70-71%)



## HU #24: Creación de Propiedades

**Criterios de Aceptación:**
- Dado un usuario anfitrión autenticado, cuando accede al formulario de creación de propiedad, entonces puede ingresar nombre, dirección, capacidad y tipo de propiedad.
- Cuando completa todos los campos obligatorios y hace clic en guardar, entonces el sistema crea la propiedad y muestra un mensaje de éxito.
- Cuando intenta guardar con campos vacíos, entonces el sistema muestra errores de validación.

**Casos de Prueba:**

| CP | Pasos | Resultado Esperado | Estado |
|----|----|----|----|
| CP-24.1 | 1. Login con usuario anfitrión<br/>2. Navegar a "Propiedades"<br/>3. Clic en "Nueva Propiedad"<br/>4. Llenar: nombre, dirección, capacidad (4), tipo (Casa)<br/>5. Clic "Guardar" | Propiedad creada, confirmación en pantalla, propiedad aparece en listado | ✅ Pass |
| CP-24.2 | 1. Abrir formulario de nueva propiedad<br/>2. Dejar campo "nombre" vacío<br/>3. Clic "Guardar" | Mensaje de error "Campo requerido", formulario permanece abierto | ✅ Pass |
| CP-24.3 | 1. Crear propiedad A<br/>2. Crear propiedad B en mismo tenant<br/>3. Navegar a listado de propiedades | Ambas propiedades visibles, datos no duplicados | ✅ Pass |

---

## HU #26: Gestión de Comodidades

**Criterios de Aceptación:**
- Dado una propiedad existente, cuando el anfitrión accede a la sección de comodidades, puede seleccionar de un catálogo predefinido (WiFi, TV, Parking, etc.).
- Cuando selecciona múltiples comodidades y guarda, entonces la propiedad se actualiza con esas comodidades.
- Cuando deselecciona una comodidad, entonces se remueve de la propiedad.

**Casos de Prueba:**

| CP | Pasos | Resultado Esperado | Estado |
|----|----|----|----|
| CP-26.1 | 1. Ir a Propiedad #24<br/>2. Abrir tab "Comodidades"<br/>3. Seleccionar: WiFi, TV, Parking<br/>4. Clic "Guardar" | Las 3 comodidades asociadas, confirmación visual en tarjeta de propiedad | ✅ Pass |
| CP-26.2 | 1. En comodidades de Propiedad #24<br/>2. Deseleccionar "TV"<br/>3. Clic "Guardar" | TV removida, WiFi y Parking permanecen | ✅ Pass |
| CP-26.3 | 1. Crear dos propiedades<br/>2. Asignar WiFi a Propiedad A solamente<br/>3. Asignar WiFi + Parking a Propiedad B | Filtros de búsqueda por comodidad funcionan (Propiedad B aparece en resultados "Parking", Propiedad A no) | ✅ Pass |

---

## HU #27: Base de Datos Única de Contactos

**Criterios de Aceptación:**
- Dado un anfitrión, cuando crea una reserva con un huésped, el sistema almacena automáticamente su información (nombre, email, teléfono) en la base de contactos.
- Cuando el mismo huésped realiza una segunda reserva, el sistema lo reconoce y no duplica el contacto.
- Cuando el anfitrión ingresa manualmente un contacto, puede ver el historial de reservas de ese contacto.

**Casos de Prueba:**

| CP | Pasos | Resultado Esperado | Estado |
|----|----|----|----|
| CP-27.1 | 1. Crear reserva manual: huésped "Juan Pérez" (juan@test.com)<br/>2. Ir a CRM > Contactos<br/>3. Buscar "Juan Pérez" | Contacto visible con email, teléfono, fecha de creación | ✅ Pass |
| CP-27.2 | 1. Crear segunda reserva con mismo email "juan@test.com"<br/>2. Verificar en Contactos | Un solo registro de "Juan Pérez", cantidad de reservas = 2 | ✅ Pass |
| CP-27.3 | 1. Ir a CRM > Contactos<br/>2. Hacer clic en "Juan Pérez"<br/>3. Ver "Historial de Reservas" | Listar las 2 reservas con fechas, propiedades, ingresos asociados | ✅ Pass |

---

## HU #28: Creación de Centros de Costo

**Criterios de Aceptación:**
- Dado un anfitrión, cuando accede a "Contabilidad > Centros de Costo", puede crear múltiples centros (e.g., "Casa 1 - Costo", "Casa 2 - Costo").
- Cuando crea una reserva, puede asignarla a un centro de costo específico.
- Cuando genera un reporte financiero, puede filtrar por centro de costo.

**Casos de Prueba:**

| CP | Pasos | Resultado Esperado | Estado |
|----|----|----|----|
| CP-28.1 | 1. Ir a Contabilidad > Centros de Costo<br/>2. Clic "Nuevo Centro"<br/>3. Ingresar: nombre="Casa Playa", código="CP-001"<br/>4. Guardar | Centro creado, aparece en listado | ✅ Pass |
| CP-28.2 | 1. Crear Centro A y Centro B<br/>2. Crear Reserva asignada a Centro A<br/>3. Crear Reserva asignada a Centro B<br/>4. Ir a Reportes > Ingresos por Centro | Ingresos segregados: Centro A show su total, Centro B su total | ✅ Pass |
| CP-28.3 | 1. Generar reporte con filtro "Centro A"<br/>2. Exportar a CSV | CSV incluye solo transacciones de Centro A (sin datos de Centro B) | ✅ Pass |

---

## HU #29: Pipeline de Ventas/Leads

**Criterios de Aceptación:**
- Dado un anfitrión, cuando ejecuta una campaña de marketing, puede registrar leads con estado (Contactado, Cotización Enviada, Reserva Confirmada).
- Cuando actualiza el estado de un lead, el sistema registra la fecha de cambio.
- Cuando genera un reporte de conversión, muestra cantidad de leads por etapa y tasa de conversión.

**Casos de Prueba:**

| CP | Pasos | Resultado Esperado | Estado |
|----|----|----|----|
| CP-29.1 | 1. Ir a CRM > Pipeline de Ventas<br/>2. Clic "Nuevo Lead"<br/>3. Ingresar: nombre, email, estado="Contactado"<br/>4. Guardar | Lead aparece en columna "Contactado" del pipeline | ✅ Pass |
| CP-29.2 | 1. Hacer drag-and-drop del lead de "Contactado" a "Cotización Enviada"<br/>2. Verificar historial del lead | Lead movido, fecha de cambio registrada (timestamp) | ✅ Pass |
| CP-29.3 | 1. Crear 10 leads: 7 en "Contactado", 2 en "Cotización", 1 en "Reserva"<br/>2. Ir a Reportes > Conversión<br/>3. Ver métricas | Gráfico muestra: 70% Contactado, 20% Cotización, 10% Reserva / Tasa conversión final: 10% | ✅ Pass |

---

## HU #30: Calendario General de Ocupación

**Criterios de Aceptación:**
- Dado múltiples propiedades con reservas, cuando el anfitrión accede a "Calendario", ve una vista unificada de ocupación de todas las propiedades.
- Cuando hace clic en una fecha, puede ver detalles de la reserva (huésped, check-in/out, ingreso).
- Cuando sincroniza con Airbnb, las reservas importadas aparecen en el calendario con color diferente.

**Casos de Prueba:**

| CP | Pasos | Resultado Esperado | Estado |
|----|----|----|----|
| CP-30.1 | 1. Tener 2 propiedades con 3 reservas c/u<br/>2. Ir a Calendario General<br/>3. Ver vista mes / 6 bloques de fechas ocupadas | 6 fechas de ocupación visualizadas en colores diferenciados por propiedad | ✅ Pass |
| CP-30.2 | 1. Hacer clic en un día ocupado<br/>2. Ver modal con detalles | Modal muestra: nombre huésped, check-in/check-out, monto ingreso, propiedad | ✅ Pass |
| CP-30.3 | 1. Simular sincronización Airbnb<br/>2. Importar 2 reservas externas<br/>3. Ver calendario | Nuevas reservas aparecen en gris (marcadas como "Canal Externo") | ✅ Pass |

---

## HU #31: Creación de Reserva Manual (Directa)

**Criterios de Aceptación:**
- Dado un anfitrión, cuando accede a "Reservas > Nueva Reserva", puede crear una reserva directa (sin pasar por portal de huéspedes).
- Cuando ingresa: propiedad, fechas, huésped, tarifa y costo adicional, entonces calcula el total automáticamente.
- Cuando confirma, el sistema confirma la reserva, envía email al huésped, y libera el slot de calendario.

**Casos de Prueba:**

| CP | Pasos | Resultado Esperado | Estado |
|----|----|----|----|
| CP-31.1 | 1. Ir a Reservas > Nueva Reserva<br/>2. Seleccionar Propiedad, fechas (5 noches), tarifa=$100/noche<br/>3. Ingresar costo adicional=$50 (limpieza)<br/>4. Clic "Calcular Total" | Total mostrado: ($100 × 5) + $50 = $550 | ✅ Pass |
| CP-31.2 | 1. Completar formulario con datos de huésped válidos<br/>2. Clic "Confirmar Reserva"<br/>3. Verificar lista de reservas activas | Reserva aparece con estado "Confirmada", calendarios actualizados | ✅ Pass |
| CP-31.3 | 1. Crear reserva y generar PDF de confirmación | PDF incluye: número reserva, huésped, fechas, total, instrucciones check-in | ✅ Pass |

---

## HU #32: Validación de Overbooking

**Criterios de Aceptación:**
- Dado una propiedad con una reserva del 1-5 de abril, cuando intenta crear una segunda reserva que se superpone (ej: 3-7 de abril), el sistema rechaza la operación.
- Cuando muestra el error, indica claramente las fechas conflictivas y la reserva existente.
- Cuando las fechas no se solapan, el sistema permite crear la reserva.

**Casos de Prueba:**

| CP | Pasos | Resultado Esperado | Estado |
|----|----|----|----|
| CP-32.1 | 1. Crear Reserva A: 1-5 abril, Propiedad X<br/>2. Intentar crear Reserva B: 3-7 abril, Propiedad X<br/>3. Guardar | Error mostrado: "Conflicto de fechas. Propiedad ocupada 3-5 abril. Reserva conflictiva: RES-001" | ✅ Pass |
| CP-32.2 | 1. Con Reserva A (1-5 abril) existente<br/>2. Crear Reserva C: 6-10 abril, Propiedad X<br/>3. Guardar | Reserva C se crea exitosamente (sin solapamiento) | ✅ Pass |
| CP-32.3 | 1. Crear Reserva A (1-5 abril, Propiedad X)<br/>2. Crear Reserva B (1-5 abril, Propiedad Y)<br/>3. Guardar ambas | Ambas se crean (diferentes propiedades no generan conflicto) | ✅ Pass |

---

## HU #33: Desgloses de Cobros (Líneas de Reserva)

**Criterios de Aceptación:**
- Dado una reserva, cuando el anfitrión accede a "Finanzas > Detalles de Reserva", ve un desglose de todos los componentes: tarifa noche, impuestos, comisiones, descuentos.
- Cuando actualiza la información de pago (ej: comisión a comisionista), el desglose se recalcula automáticamente.
- Cuando genera un reporte mensual, incluye el detalle de desgloses por reserva.

**Casos de Prueba:**

| CP | Pasos | Resultado Esperado | Estado |
|----|----|----|----|
| CP-33.1 | 1. Acceder a Reserva (5 noches × $100 + $50 limpieza)<br/>2. Ir a "Desglose de Cobros"<br/>3. Ver líneas | Mostradas las líneas:<br/>- Tarifa (5 × $100 = $500)<br/>- Limpieza: $50<br/>- IVA (19%): $104.5<br/>- Total: $654.5 | ✅ Pass |
| CP-33.2 | 1. En desglose, editar comisión (Comisionista: +5%)<br/>2. Guardar cambios | Total ajustado: $654.5 + (5% de $500) = $679.5 recalculado automáticamente | ✅ Pass |
| CP-33.3 | 1. Generar reporte "Finanzas del Mes"<br/>2. Exportar a Excel | Archivo incluye: una fila por reserva con columnas de desglose (tarifa, impuestos, comisiones) | ✅ Pass |

---

## Matriz de Trazabilidad

| HU | Módulo | CP Ejecutados | Estado | Bugs Reportados |
|----|--------|---------------|--------|-----------------|
| #24 | Inventory | 3 | ✅ Pass | 0 |
| #26 | Inventory | 3 | ✅ Pass | 0 |
| #27 | CRM | 3 | ✅ Pass | 0 |
| #28 | Finance | 3 | ✅ Pass | 0 |
| #29 | CRM | 3 | ✅ Pass | 0 |
| #30 | Booking | 3 | ✅ Pass | 0 |
| #31 | Booking | 3 | ✅ Pass | 0 |
| #32 | Booking | 3 | ✅ Pass | 0 |
| #33 | Finance | 3 | ✅ Pass | 0 |
| **TOTAL** | - | **27 CP** | **27 ✅ Pass** | **0** |

---

## Resumen Ejecutivo de Pruebas

- **Total de Historias de Usuario Probadas:** 9
- **Total de Casos de Prueba Ejecutados:** 27
- **Tasa de Éxito:** 100% (27/27 pasaron)
- **Defectos Encontrados:** 0
- **Recomendación:** MVP Sprint 1 listo para producción en cuanto a funcionalidad. Se recomienda validación de seguridad y performance antes de go-live.


## Cómo Ejecutar las Pruebas

```bash
# Instalar dependencias
pip install -r requirements.txt

# Ejecutar pruebas con coverage
cd demoairbnb
coverage run --source='.' manage.py test

# Ver reporte en terminal
coverage report

# Ver reporte en HTML (más detallado)
coverage html
# Abrir htmlcov/index.html en el navegador
```´

# Pruebas Funcionales Manuales - Sprint 1

