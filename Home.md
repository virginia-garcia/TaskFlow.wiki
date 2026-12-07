# TaskFlow · Wiki de gestión del proyecto

**TaskFlow** es un sistema de gestión de tareas con backend en **Django REST Framework + MySQL** y frontend en **Angular 18**.
Se desarrolló como examen final regular del Módulo Programador Web (ISPC).

Esta Wiki responde la **Parte 4 – Desarrollo de Software** de la consigna:

> ¿En base a lo trabajado en la cursada, cómo estructurar la gestión de este proyecto?

La gestión se organizó con **GitHub como si trabajara junto a otro desarrollador**: cada cambio nace en una issue, se desarrolla en una rama propia, entra a `main` por Pull Request y se sigue en un tablero Kanban.

## Resumen en una tabla

| Pieza | Cómo se usó en TaskFlow |
|---|---|
| Metodología | Ágil: Kanban con prácticas de Scrum (backlog priorizado, iteraciones cortas, review) |
| Requerimientos | Una **issue** por error o funcionalidad, con criterio de aceptación |
| Planificación | **Milestone "Entrega final"** que agrupa todas las issues |
| Seguimiento | **Project Kanban**: Backlog → To do → In progress → Review → Done |
| Código | Git con ramas `fix/...` y `feature/...`, **Pull Request** a `main` |
| Calidad | **Definition of Done** que se revisa antes de cerrar cada issue |
| Entrega | Merge final a `main`, release `v1.0` y **`main` congelada 72 h antes de la mesa** |

## Páginas

1. [[Metodología]]
2. [[Roles y equipo]]
3. [[Issues y Milestone]]
4. [[Tablero Kanban]]
5. [[Flujo de trabajo con Git]]
6. [[Definition of Done]]
7. [[Cronograma]]

## Links rápidos

- Código: [repositorio](https://github.com/virginia-garcia/TaskFlow)
- Issues: [lista de issues](https://github.com/virginia-garcia/TaskFlow/issues)
- Milestone: [Entrega final](https://github.com/virginia-garcia/TaskFlow/milestones)
- Pull Requests: [PRs](https://github.com/virginia-garcia/TaskFlow/pulls?q=is%3Apr)
- Tablero: pestaña **Projects** del repositorio
