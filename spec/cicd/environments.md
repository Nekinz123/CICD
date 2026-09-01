# Entornos

## Local

- React, Express y PostgreSQL se ejecutan con la configuracion de desarrollo.
- Docker Compose proporciona PostgreSQL y los servicios necesarios.
- Se permiten seeds y datos de prueba que nunca se usan en Azure.

## Staging

- Este entorno corresponde a la rama `testing`.
- Recibe cambios unicamente mediante el flujo `develop -> testing`.
- Azure App Service y Azure Database for PostgreSQL Flexible Server separados
  de produccion.
- Usa secretos y datos propios.
- Recibe una version que ya paso CI.
- Ejecuta pruebas de humo antes de promocionar.

## Produccion

- Recursos y secretos separados de staging.
- No se cargan seeds de desarrollo.
- Las migraciones se ejecutan mediante un procedimiento controlado.
- HTTPS, logs y health checks son obligatorios.
