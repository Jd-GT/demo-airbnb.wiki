# Resumen Ejecutivo

## 1. Descripción del Negocio
**¿Qué problema resuelve el negocio?**
Actualmente, los anfitriones y administradores de propiedades vacacionales (como alquileres de corto plazo en Cartagena y San Andrés) dependen de procesos manuales usando múltiples hojas de cálcuo de Excel para gestionar reservas y cuentas. Esto genera ineficiencias, lentitud a la hora de buscar información y dificultad para controlar qué huéspedes o canales (como comisionistas externos o WhatsApp) traen más ingresos. Al no tener la información en tiempo real y cruzada con plataformas como Airbnb y Booking, existe un alto riesgo de sobreventa (double-booking). Además, el mercado actual ofrece soluciones (PMS en la nube) que resultan muy costosas y penalizan el margen de ganancia ya que cobran por alojamiento y por reserva de manera adicional a los canales de venta.

**¿Qué hace la empresa y actividades principales?**
Somos una innovadora consultora tecnológica especializada en crear soluciones integrales para el sector proptech y alquileres a corto plazo. Nuestra principal actividad en este proyecto es el diseño, desarrollo e implementación de un Sistema de Gestión de Propiedades y Alojamientos (PMS - Property Management System) bajo un modelo Software como Servicio (SaaS). Nuestras actividades cubren desde la consultoría inicial de negocio y arquitectura, hasta el desarrollo del software con un enfoque en automatización de reservas (motor de reservas), integración con canales de venta, pasarelas de pago, finanzas por centro de costo, y gestión de clientes (CRM). 

## 2. Fundadores/Equipo de Gestión
El éxito del proyecto y la viabilidad técnica están respaldados por un equipo altamente calificado estructurado de manera estratégica para asegurar una entrega eficaz en un plazo delimitado. El equipo de gestión/desarrollo cuenta con una experiencia complementaria sólida y asume el rol de "Product Owners" durante el proceso:

- **Especialista Frontend (Frontend Lead)**: Responsable del portal web (dashboard y vistas para huéspedes) usando Next.js y React. Su experiencia en el estado global y ecosistemas API-First garantiza una interfaz moderna y personalizable para cada cliente (branding SaaS multi-tenant).
- **Arquitecto Backend (Core Builder)**: Especialista en soluciones Python/Django y servicios de nube AWS. Define la base del sistema y su seguridad, construyendo el modelo Multi-tenant que asegura que la plataforma sea escalable de forma eficiente.
- **Experto de Dominio (Domain Expert - Reservas y Precios)**: Desarrollador backend avanzado encargado del "corazón" del negocio: el motor de cálculos de precios, cotizaciones, tarifas dinámicas, y la sofisticada lógica matemática para las reservas temporales.
- **Desarrollador de Integradores (The Integrator - CRM, Finanzas y Ops)**: Encargado de todos los módulos operacionales y financieros, con habilidades sólidas en flujos CRM, control contable de caja, generación de reportes (P&L por centro de costo) y automatización de procesos posventa.

Tanto como equipo asesor tecnológico como fundadores de este producto, esta complementariedad técnica y entendimiento del ecosistema SaaS-B2B garantizan no solo el desarrollo de un Minimum Viable Product (MVP) funcional en 16 semanas, sino de una base técnica robusta, altamente escalable y enfocada en solucionar el dolor del cliente.

## 3. Productos/Servicios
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
