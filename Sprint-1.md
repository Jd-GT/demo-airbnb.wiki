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
