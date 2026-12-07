# Issues y Milestone


## Labels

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

(En GitHub, issues y PRs comparten numeración: los PRs son #1 a #8 y las issues van de #15 a #31.)

**Errores de la consigna (bug)**

| Issue | Título | Capa | PR |
|---|---|---|---|
| #15 | Modelo con nombre en plural: Tareas en vez de Tarea | Backend | #1 |
| #16 | Error de escritura en el largo máximo del título | Backend | #1 |
| #17 | El estado de la tarea tiene un nombre distinto en el serializer | Backend | #1 |
| #18 | La API no puede devolver la lista de tareas | Backend | #1 |
| #19 | El servicio de Angular no encuentra la dirección de la API al listar | Frontend | #2 |
| #20 | El servicio de Angular no encuentra la dirección de la API al crear | Frontend | #2 |
| #21 | El componente guarda las tareas en una variable equivocada | Frontend | #5 |
| #22 | El componente de la lista no puede recorrer las tareas | Frontend | #3 |

**Funcionalidades (enhancement)**

| Issue | Título | PR |
|---|---|---|
| #23 | Armar la estructura base del frontend en Angular | #4 |
| #24 | Definir cómo es una tarea en el frontend | #6 |
| #25 | Agregar un formulario para crear tareas | #6 |
| #26 | Poder editar y eliminar tareas | #6, #7 |
| #27 | Marcar una tarea como completada o pendiente | #7 |
| #28 | Mejorar el diseño de la pantalla | #8 |
| #29 | Conectar la base de datos y permitir el acceso desde Angular | commit inicial |

**Gestión y documentación**

| Issue | Título | Estado |
|---|---|---|
| #30 | Documentar la gestión del proyecto en la Wiki | In progress |
| #31 | Prueba final y entrega de la versión definitiva | To do |

#### Milestone "Entrega final"

- **Nombre:** Entrega final
- **Objetivo:** errores corregidos, CRUD completo y gestión documentada.
- **Fecha límite:** 8/12/2026 (72 h antes de la mesa del 11/12), que es cuando se congela `main`.
- **Se cierra** cuando todas sus issues están en *Done* y se hizo el merge final a `main`.