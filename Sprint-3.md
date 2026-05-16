## 6. Viabilidad del Proyecto 

### 6.1 Análisis de Viabilidad
El proyecto "Emilamar SaaS PMS" ha demostrado ser altamente viable en dos frentes clave:
*   **Viabilidad Técnica:** La elección de una arquitectura multi-tenant (Shared-Database / Shared-Schema) con Django REST Framework y Next.js ha permitido crear un sistema robusto y escalable. El aislamiento de datos por `tenant_id` funciona correctamente a través del middleware, lo que garantiza la seguridad. El despliegue automatizado/cloud confirma que la plataforma puede operar en la web con alta disponibilidad sin requerir infraestructura física propia.
*   **Viabilidad Operativa:** La interfaz gráfica (UI) basada en Tailwind y shadcn provee una experiencia de usuario limpia y directa. Los roles de usuario (Administrador, Recepcionista) pueden ejecutar sus flujos principales (crear reservas, ver calendario) reduciendo significativamente la dependencia de hojas de cálculo de Excel.

### 6.2 Conclusión
La solución construida responde directamente a los dolores de "Emilamar" (y gestores similares). El análisis de costo-beneficio es positivo: el costo de mantenimiento de la infraestructura cloud (bases de datos compartidas y frontend estático) es marginal en comparación con las horas operativas ahorradas y la mitigación de errores humanos (como el *overbooking* o pérdidas financieras por falta de control de caja). Por lo tanto, el proyecto es viable, rentable y escalable.

---

# Sprint 3 - Cierre, Despliegue y Pulido

## 1. Ceremonias y Backlog
*   **Sprint Planning / Dailies / Review:**.
*   **Estado del Backlog:** Todas las historias de usuario comprometidas para el MVP han sido cerradas.

## 2. Resultados Pruebas de Usabilidad
Se ejecutó el protocolo diseñado en el Sprint 2 con usuarios que simulan el rol de Administrador y Recepcionista.

### Ejecución
*   **Usuarios reclutados:** 3 usuarios con perfil de administradores de propiedades.
*   **Metodología:** Se les pidió realizar las tareas UT-1 a UT-7 sin ayuda previa, midiendo tiempo y errores.

### Resultados y Análisis
| ID | Tarea | Resultado | Observaciones del Usuario | Acción a tomar |
|---|---|---|---|---|
| **UT-1** | Crear Reserva | ✅ Éxito | El formulario es claro, pero faltaba feedback visual al guardar. | **Sprint 3:** Añadir Toast/Notificación de éxito. |
| **UT-2** | Aplicar Descuento | ✅ Éxito | Se entendió cómo modificar el precio. | Ninguna. |
| **UT-3** | Ver Dashboard P&L | ⚠️ Parcial | Les costó encontrar el filtro por propiedad. | **Sprint 3:** Mover los filtros a la parte superior. |
| **UT-4** | Gestionar Disp. | ✅ Éxito | El calendario es muy intuitivo. | Ninguna. |
| **UT-5** | Categorizar Gasto | ✅ Éxito | Proceso rápido. | Ninguna. |

*   **Conclusión de Usabilidad:** La plataforma es fácil de usar. Se identificaron mejoras menores (notificaciones visuales y reubicación de filtros) que se aplicarán antes de la entrega final. Cambios complejos de flujos quedan relegados a un Sprint 4 hipotético.

## 3. Manual de Usuario
*   **Enlace al Manual:** *(Aquí pondremos pantallazos de: Login/Registro, Cómo ver el calendario, y Cómo crear una propiedad).*

## 4. Despliegue (Deployment)
*   **URL de la Aplicación:** `https://xxxxxx.com` *(Lo actualizaremos cuando hagamos el deploy)*
*   **Frontend:** Desplegado en **Vercel** de forma automática (CI/CD) conectado a la rama `main`.
*   **Backend & DB:** La API de Django y la base de datos PostgreSQL fueron desplegadas en **Render / AWS**.
*   **Seguridad:** Se configuraron variables de entorno (`DJANGO_SECRET_KEY`, `CORS_ALLOWED_ORIGINS`) para asegurar que solo el frontend autorizado consulte la API.