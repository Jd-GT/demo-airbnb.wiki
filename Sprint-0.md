# Definición del Producto

## Sección 1. Generalidades del Proyecto

### Descripción del problema y su solución software

El problema identificado es la gestión desorganizada y fragmentada de alojamientos cuando se utilizan múltiples plataformas de reservas como Airbnb, Booking y similares. Durante la clase se evidenció que administrar reservas desde diferentes sistemas genera errores de disponibilidad, cruces de fechas, pérdida de información y mayor carga operativa, lo que dificulta una gestión eficiente del alojamiento.
Como solución, se propone el desarrollo de una plataforma centralizada de administración de alojamientos, que permita integrar y gestionar en un solo lugar las reservas provenientes de distintas plataformas. El software incluirá como requisito funcional principal un calendario unificado, donde se visualicen de forma clara y sincronizada todas las reservas, mostrando fechas ocupadas, disponibilidad y origen de cada reserva. Esta herramienta busca optimizar la administración, reducir errores y mejorar la toma de decisiones, dando respuesta directa a la necesidad detectada en los retos planteados durante la clase.


---

### Personas y roles del proyecto

| Integrante | Correo Institucional | Foto | Rol |
|------------|---------------------|------|-----|
| [Nombre 1] | [email1@institucion.edu] | ![Foto 1](url_foto_1) | [Rol 1] |
| [Nombre 2] | [email2@institucion.edu] | ![Foto 2](url_foto_2) | [Rol 2] |
| [Juan David Salas] | [jdsalasc@eafit.edu.co] | ![Foto 3](url_foto_3) | [Rol 3] |
| [Cristian Cabarcas] | [cccabarcal@eafit.edu.co] | ![Foto 3](url_foto_3) | [Rol 3] |

---

### Público objetivo y contexto

#### Tipos de usuarios que interactuarán con el sistema:

1. **[Tipo de usuario 1]**: [Descripción detallada]
2. **[Tipo de usuario 2]**: [Descripción detallada]
3. **[Tipo de usuario 3]**: [Descripción detallada]

#### Sistemas de software y hardware que interactuarán con el sistema:

- [Sistema/Hardware 1]
- [Sistema/Hardware 2]
- [Sistema/Hardware 3]

&gt; **RECOMENDACIÓN:** Elaborar un diagrama de contexto.

![Diagrama de Contexto] 
<img width="1703" height="603" alt="image" src="https://github.com/user-attachments/assets/ce8e161a-e717-4f62-a6af-d461ddbb890c" />


---

### Descripción del proceso de interacción

Descripción textual o a través de un diagrama de flujo que demuestra cómo **CADA TIPO DE USUARIO** interactúa con el sistema.

Tipos de usuarios

Administrador / Propietario

Asistente de gestión

Huésped (indirecto, a través de plataformas externas)

Descripción textual de interacción

Administrador / Propietario

Registra propiedades.

Conecta plataformas como Airbnb y Booking.

Gestiona precios, disponibilidad y reglas.

Visualiza reportes de ocupación e ingresos.

Supervisa todas las reservas en el calendario unificado.

Asistente de gestión

Consulta el calendario de reservas.

Actualiza estados de reservas.

Registra reservas manuales.

Atiende cambios y cancelaciones.

Huésped

Realiza reservas desde Airbnb, Booking u otras plataformas.

El sistema recibe y sincroniza automáticamente su reserva.
![Diagrama de Flujo](url_diagrama_flujo)

---

### Glosario de términos

Propiedad: Alojamiento registrado en el sistema.

Reserva: Bloque de fechas asociadas a un huésped.

Calendario Unificado: Vista central que muestra todas las reservas de todas las plataformas.

Sincronización: Proceso automático de intercambio de datos entre plataformas.

Disponibilidad: Fechas libres u ocupadas de una propiedad.

Overbooking: Conflicto por reservas simultáneas en la misma fecha.

MVP: Versión mínima viable del sistema.

Plataformas externas: Servicios como Airbnb y Booking.

---

## Sección 2. Determinación de necesidades

### Requisitos Funcionales

#### Técnicas utilizadas para la Elicitación de Requerimientos:

Técnicas utilizadas

Entrevistas con usuarios (propietarios).

Lluvia de ideas en clase.

Análisis de sistemas existentes.

Escenarios de uso.

Participantes

Equipo de desarrollo.

Propietarios de alojamientos (usuarios potenciales).

Docente del curso.

Momento

Fase inicial del proyecto (semana de levantamiento de requisitos).

Evidencias

Listado de requisitos funcionales.

Diagramas de contexto.

Historias de usuario.

#### Requisitos Funcionales identificados:

1. **RF-001**: [Descripción del requisito]
2. **RF-002**: [Descripción del requisito]
3. **RF-003**: [Descripción del requisito]

---

### Análisis de la competencia

| Aplicación | Empresa | Costo | Factor diferenciador de nuestra solución |
|------------|---------|-------|------------------------------------------|
| [Aplicación 1] | [Empresa 1] | [Costo/Gratuito/Precio] | [Breve descripción del diferenciador] |
| [Aplicación 2] | [Empresa 2] | [Costo/Gratuito/Precio] | [Breve descripción del diferenciador] |
| [Aplicación 3] | [Empresa 3] | [Costo/Gratuito/Precio] | [Breve descripción del diferenciador] |

---

## Sección 3. User Story Mapping y Backlog del Producto

### Story Mapping

&gt; Realizado en herramienta externa.

**Enlace:** [Ver Story Mapping en Miro/Canva](url_story_mapping)

![Captura del Story Mapping](url_imagen_story_mapping)

---

### Backlog del Producto

&gt; Diligenciado en plataforma de gestión de proyectos.

**Enlace al backlog:** (https://github.com/users/Jd-GT/projects/2/views/2)

**Resumen:**
- **Total historias de usuario:** [Número, mínimo 20]
- **Total épicas:** [Número, mínimo 3]

| Épica | ID | Historia de Usuario | Prioridad |
|-------|----|---------------------|-----------|
| [Épica 1] | HU-001 | [Como... quiero... para...] | Alta/Media/Baja |
| [Épica 1] | HU-002 | [Como... quiero... para...] | Alta/Media/Baja |
| [Épica 2] | HU-003 | [Como... quiero... para...] | Alta/Media/Baja |

---

### Sprint 1 Planning

#### Historia de Usuario: [HU-XXX] - [Título]

| Campo | Detalle |
|-------|---------|
| **Historia** | Como [rol], quiero [funcionalidad], para [beneficio] |
| **Estimación** | [X story points / X horas] |
| **Responsable** | [Nombre del integrante] |

**Lista de tareas:**
- [ ] [Tarea 1]
- [ ] [Tarea 2]
- [ ] [Tarea 3]

**Criterios de aceptación:**
1. [Criterio 1]
2. [Criterio 2]
3. [Criterio 3]

---

#### Historia de Usuario: [HU-XXX] - [Título]

| Campo | Detalle |
|-------|---------|
| **Historia** | Como [rol], quiero [funcionalidad], para [beneficio] |
| **Estimación** | [X story points / X horas] |
| **Responsable** | [Nombre del integrante] |

**Lista de tareas:**
- [ ] [Tarea 1]
- [ ] [Tarea 2]
- [ ] [Tarea 3]

**Criterios de aceptación:**
1. [Criterio 1]
2. [Criterio 2]
3. [Criterio 3]

---

# Diseño de la Arquitectura

## Alcance

| Aspecto | Descripción |
|---------|-------------|
| **MVP** | [Alcance del MVP a desarrollar] |
| **Solución completa** | [Visión completa del producto final] |
| **Diferencias** | [Qué queda fuera del MVP para futuras iteraciones] |

---

## Dimensiones del sistema y Requisitos no funcionales

### Dimensiones esperadas:

| Métrica | Valor esperado |
|---------|----------------|
| Tiempo de respuesta | [X segundos/milisegundos] |
| Usuarios concurrentes | [Número estimado] |
| Peticiones por segundo | [Número estimado] |
| Volumen de datos | [GB/TB estimados] |
| Disponibilidad | [99.X%] |

### Requisitos No Funcionales:

| Categoría | Requisito | Descripción |
|-----------|-----------|-------------|
| Seguridad | [RNF-001] | [Descripción] |
| Accesibilidad | [RNF-002] | [Descripción] |
| Usabilidad | [RNF-003] | [Descripción] |
| Escalabilidad | [RNF-004] | [Descripción] |
| Rendimiento | [RNF-005] | [Descripción] |

---

## Modelado del dominio

### Entidades principales:

1. **[Entidad 1]**: [Descripción de la entidad y su propósito en el dominio]
2. **[Entidad 2]**: [Descripción de la entidad y su propósito en el dominio]
3. **[Entidad 3]**: [Descripción de la entidad y su propósito en el dominio]

### Diagrama del dominio:

![Diagrama de Clases/Entidad-Relación/Contextos Acotados](url_diagrama_dominio)

---

## Descripción de los componentes

| Componente | Descripción | Función específica | Tecnologías |
|--------------|-------------|-------------------|-------------|
| [Componente 1] | [Breve descripción] | [Función específica] | [Lista de tecnologías] |
| [Componente 2] | [Breve descripción] | [Función específica] | [Lista de tecnologías] |
| [Componente 3] | [Breve descripción] | [Función específica] | [Lista de tecnologías] |

---

## Diagrama de componentes del sistema

![Diagrama de Componentes](url_diagrama_componentes)

### Justificación del diseño:

[Explicación de por qué se eligió esta arquitectura, considerando:]
- Tipo de aplicación ([Web/Móvil/Escritorio/Distribuida])
- Requisitos no funcionales prioritarios ([Seguridad/Escalabilidad/Rendimiento/etc.])
- [Otras consideraciones relevantes]

---

# Diseño de Interfaces

## Prototipo

**Herramienta utilizada:** [Figma/Adobe XD/Balsamiq/Marvel/etc.]

**Enlace al prototipo interactivo:** [URL del prototipo](url_prototipo)

![Capturas del prototipo](url_capturas_prototipo)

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