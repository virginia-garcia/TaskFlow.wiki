# Definition of Done (DoD)

Una issue pasa a **Done** solo si cumple **todo** esto:

## Para cualquier issue

- [ ] Cumple el **criterio de aceptación** escrito en la issue.
- [ ] El cambio está en una **rama propia** y entró a `main` por **Pull Request**.
- [ ] El PR menciona la issue (`Closes #N`).
- [ ] No hay código comentado ni `console.log` / `print` de prueba olvidados.

## Backend (Django / DRF)

- [ ] `python manage.py runserver` levanta sin errores.
- [ ] `python manage.py makemigrations` dice **"No changes detected"** (o la migración nueva está commiteada).
- [ ] El endpoint responde con el código correcto: GET 200, POST 201, PUT 200, DELETE 204, datos inválidos 400.
- [ ] Los nombres de campos coinciden con la tabla `tareas_tarea` y con el frontend.

## Frontend (Angular)

- [ ] `ng build` compila sin errores ni warnings.
- [ ] La consola del navegador no muestra errores (CORS, NG0303, NullInjector).
- [ ] Se usa la interfaz `Tarea`, no `any`.
- [ ] Se ve bien en ancho de celular y de PC.

## Para cerrar el Milestone

- [ ] Todas las issues del milestone están en **Done**.
- [ ] README actualizado.
- [ ] Wiki completa.
- [ ] Release `v1.0` creada y link enviado antes del congelamiento.
