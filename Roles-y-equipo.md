# Roles y equipo

Como la  consigna pide trabajar **como si fuera junto a otro desarrollador**. El proyecto lo hice yo, pero lo organicé con roles separados para simular un equipo real.

| Rol | Responsabilidad | En TaskFlow |
|---|---|---|
| **Product Owner** | Define qué se hace y en qué orden. Prioriza el backlog. | Representado por la consigna del tribunal (enunciado + información adicional). Yo traduzco cada pedido en issues. |
| **Desarrolladora Backend** | Modelo, serializer, vistas, URLs, conexión a MySQL, CORS. | Issues con label `backend` y `base-de-datos`. |
| **Desarrolladora Frontend** | Servicio, componentes, templates y estilos en Angular. | Issues con label `frontend`. |
| **Revisor/a (code review)** | Revisa el Pull Request antes de mergear: que compile, que cumpla el criterio de aceptación y la [[Definition of Done]]. | Rol que cumple el "otro desarrollador". Al trabajar sola, hago la revisión del PR con la checklist antes de mergear. |
| **Scrum Master** | Cuida que el proceso se cumpla y saca bloqueos. | Mantengo el tablero al día y respeto el límite de WIP. |

## Cómo se reparte el trabajo entre dos desarrolladores

Si el equipo fuera de dos personas:

- Dev 1 toma las issues de **backend** (#1 a #4, #15) y Dev 2 las de **frontend** (#5 a #11).
- Cada uno **se asigna la issue** (Assignees) antes de moverla a *In progress*, así no se pisan.
- Cada uno trabaja en su **propia rama** y abre un PR.
- **El PR lo revisa el otro** (no se aprueba el propio). Recién ahí se mergea a `main`.
- El contrato entre los dos es la **API**: nombres de campos (`id`, `titulo`, `descripcion`, `completada`, `fecha_creacion`) y endpoints (`/api/tareas/`, `/api/tareas/<id>/`). Varios errores de la consigna eran justamente un desfase de nombres entre capas, por eso este acuerdo es clave.