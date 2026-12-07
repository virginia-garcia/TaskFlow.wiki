# Issues y Milestone

## Issues: una por error o funcionalidad

Cada cosa a hacer es una **issue**. Tiene:

- **Título** corto y claro (qué hay que hacer o qué falla).
- **Descripción**: archivo, qué pasa, mensaje de error si lo hay.
- **Criterio de aceptación**: cómo sé que está terminada.
- **Labels** para clasificarla.
- **Assignee**: quién la toma.
- **Milestone**: a qué entrega pertenece.
- **Link al PR** que la resuelve (`Closes #N` en el PR cierra la issue automáticamente al mergear).

### Labels

| Label | Uso |
|---|---|
| `bug` | Error de la consigna que impide que la app funcione |
| `enhancement` | Funcionalidad nueva o mejora |
| `documentation` | README, Wiki |
| `backend` | Django / DRF |
| `frontend` | Angular |
| `base-de-datos` | MySQL |
| `gestión` | Tablero, release, entrega |

### Lista de issues del proyecto

(En GitHub, issues y PRs comparten numeración: los PRs son #1 a #8 y las issues #9 a #26.)

**Errores de la consigna (bug)**

| Issue | Capa | PR |
|---|---|---|
| Modelo con nombre en plural: `Tareas` → `Tarea` | Backend | #1 |
| `CharField` con `max_lenght` mal escrito | Backend | #1 |
| Serializer expone `completado` en vez de `completada` | Backend | #1 |
| Falta `many=True` al serializar el listado | Backend | #1 |
| `getTareas()` usa `apiUrl` sin `this.` | Frontend | #2 |
| `crearTarea()` usa `apiUrl` sin `this.` | Frontend | #2 |
| El componente asigna a `this.tarea` en vez de `this.tareas` | Frontend | #5 |
| Componente no standalone y sin `CommonModule` | Frontend | #3 |

**Funcionalidades (enhancement)**

| Issue | PR |
|---|---|
| Estructura del frontend Angular | #4 |
| Interfaz `Tarea` en lugar de `any` | #6 |
| Formulario para crear tareas | #6 |
| Editar y eliminar tareas (API + Angular) | #6, #7 |
| Marcar tarea como completada / pendiente | #7 |
| Estilos del formulario y la lista | #8 |
| Base de datos MySQL, CORS y conexión en `settings.py` | commit inicial |

**Gestión y documentación**

| Issue |
|---|
| Documentar la gestión del proyecto en la Wiki |
| README con instrucciones de instalación y ejecución |
| Prueba integral y merge final a `main` (release v1.0) |

## Milestone "Entrega final"

Un **milestone** agrupa las issues que tienen que estar listas para una fecha. GitHub muestra el porcentaje de avance según cuántas están cerradas.

- **Nombre:** Entrega final
- **Objetivo:** errores corregidos, CRUD completo y gestión documentada.
- **Fecha límite:** 8/12/2026 (72 h antes de la mesa del 11/12), que es cuando se congela `main`.
- **Se cierra** cuando todas sus issues están en *Done* y se hizo el merge final a `main`.