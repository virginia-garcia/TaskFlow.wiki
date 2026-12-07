# Flujo de trabajo con Git

Se usa un flujo simple basado en **GitHub Flow**: una rama principal estable (`main`) y ramas cortas para cada issue.

## Ramas

| Rama | Para qué | Ejemplos en el repo |
|---|---|---|
| `main` | Producción. Siempre funciona. **No se commitea directo**: solo entra por PR. | `main` |
| `fix/<descripcion>` | Corregir un error | `fix/error-clase-models-serializers`, `fix/error-components`, `fix/error-list-content` |
| `feature/<descripcion>` | Funcionalidad nueva | `editar-eliminar-tarea`, `estilos` |


Plan de cierre:

1. Probar la app completa desde `main` recién clonada.
2. Enviar el link del repositorio.
3. Desde ese momento, **no se hace push a `main`**. Opcional: activar *Branch protection* en `main` (Settings → Branches) para que GitHub lo impida.

