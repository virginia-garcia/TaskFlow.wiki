# Flujo de trabajo con Git

Se usa un flujo simple basado en **GitHub Flow**: una rama principal estable (`main`) y ramas cortas para cada issue.

## Ramas

| Rama | Para qué | Ejemplos en el repo |
|---|---|---|
| `main` | Producción. Siempre funciona. **No se commitea directo**: solo entra por PR. | `main` |
| `fix/<descripcion>` | Corregir un error | `fix/error-clase-models-serializers`, `fix/error-components`, `fix/error-list-content` |
| `feature/<descripcion>` | Funcionalidad nueva | `editar-eliminar-tarea`, `estilos` |
| `docs/<descripcion>` | Documentación | `docs/readme` |

## Paso a paso de cada issue

```bash
git checkout main
git pull origin main                      # partir de lo último
git checkout -b fix/error-many-true       # rama nueva para la issue
# ... cambios ...
git add .
git commit -m "fix: agrega many=True en TareaListView (#12)"
git push -u origin fix/error-many-true
```

Después, en GitHub:

1. Abrir **Pull Request** hacia `main`, con `Closes #12` en la descripción.
2. Mover la tarjeta a **Review**.
3. Revisar: que compile, que cumpla el criterio de aceptación.
4. **Merge** → la issue se cierra sola y la tarjeta pasa a **Done**.
5. Borrar la rama ya mergeada.

## Mensajes de commit

Formato *Conventional Commits*, en español:

| Prefijo | Uso | Ejemplo |
|---|---|---|
| `fix:` | Corrección | `fix: corrige max_length en modelo Tarea (#10)` |
| `feat:` | Funcionalidad | `feat: agrega editar y eliminar tarea (#20)` |
| `style:` | Estilos / formato | `style: estilos responsive en formulario (#22)` |
| `docs:` | Documentación | `docs: actualiza README con endpoints (#25)` |
| `refactor:` | Cambio interno sin cambiar comportamiento | `refactor: reemplaza any por interfaz Tarea (#18)` |

Poner el número de la issue en el commit deja todo enlazado.

## Entrega: `main` congelada 72 h antes

La consigna dice que el link del repo se envía hasta **72 h antes de la mesa** y que después **no se puede modificar la rama de producción (`main`)**.

Plan de cierre:

1. Mergear todos los PR pendientes a `main` (merge final).
2. Probar la app completa desde `main` recién clonada.
3. Crear el tag / release **`v1.0`** sobre ese commit: queda marcado exactamente qué se entregó.
4. Enviar el link del repositorio.
5. Desde ese momento, **no se hace push a `main`**. Opcional: activar *Branch protection* en `main` (Settings → Branches) para que GitHub lo impida.
6. Si en la defensa piden una **modificación en vivo**, se hace en una rama nueva (ej.: `feature/cambio-defensa`) y se muestra el PR, sin tocar `main`.
