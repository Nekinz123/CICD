# Release y despliegue

## Staging

- El entorno de staging representa la rama `testing`.
- `testing` se actualiza mediante un pull request desde `develop`.
- Solo se despliega una version que paso CI.
- Se ejecutan migraciones compatibles con la version.
- Se comprueban `/health`, login, logout y autorizacion administrativa.
- Se revisan logs sin datos sensibles.
- El pull request `testing -> main` permanece bloqueado si fallan las pruebas.

## Produccion

- Se crea una version y sus notas de release.
- Se fusiona `testing` en `main` mediante un pull request aprobado.
- El merge en `main` dispara automaticamente el despliegue a produccion.
- No se despliega directamente a produccion desde `develop`, `testing` ni una
  rama feature; `testing` se promueve mediante su merge aprobado a `main`.
- Se ejecutan migraciones con respaldo y procedimiento de recuperacion.
- Se verifica el health check y los flujos principales.
- Si falla la aplicacion, se revierte el artefacto; si falla una migracion,
  se sigue el procedimiento especifico documentado antes de modificar datos.
