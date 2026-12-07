# Metodología

## Qué elegí y por qué

Usé una metodología **ágil**, combinando **Kanban** con algunas prácticas de **Scrum** vistas en la cursada.

| Opción | ¿Por qué sí o por qué no? |
|---|---|
| Cascada | No conviene: la consigna trae errores que aparecen de a uno al ejecutar, y después llegan requerimientos nuevos (info adicional, cambios en la defensa). Hace falta poder adaptarse. |
| Scrum completo | Pensado para equipos de 3 a 9 personas con sprints de 2 a 4 semanas, daily, retro, etc. Para un proyecto chico y con plazo corto es demasiada ceremonia. |
| **Kanban + prácticas de Scrum** | **Elegida.** El tablero muestra en qué estado está cada tarea, limita el trabajo en curso y se adapta bien a un equipo chico. De Scrum tomo el backlog priorizado, las iteraciones cortas y la revisión antes de entregar. |

## Principios que apliqué

- **Trabajo visible:** todo lo que hay que hacer es una issue y está en el tablero.
- **Entregas pequeñas:** cada rama resuelve una cosa concreta y se mergea rápido (8 PR chicos en lugar de uno gigante).
- **Límite de trabajo en curso (WIP):** máximo **2 issues en In progress** a la vez. Así termino lo que empiezo.
- **Revisión antes de integrar:** nada entra a `main` sin Pull Request.
- **Mejora continua:** si algo falla en la prueba, se abre una issue nueva en lugar de "arreglarlo por fuera".

## Prácticas de Scrum adaptadas

| Práctica Scrum | Adaptación en TaskFlow |
|---|---|
| Product Backlog | Columna **Backlog** del tablero con todas las issues |
| Sprint | Iteraciones cortas: 1) corrección de errores, 2) CRUD, 3) documentación y entrega (ver [[Cronograma]]) |
| Sprint Goal | Cada iteración tiene un objetivo claro (ej.: "la API lista tareas sin errores") |
| Daily | Revisión rápida del tablero al empezar a trabajar: qué terminé, qué sigo, qué me bloquea |
| Sprint Review | Probar la app completa al cerrar cada iteración (columna **Review**) |
| Incremento | Cada PR mergeado deja `main` funcionando |
| Definition of Done | Ver [[Definition of Done]] |
