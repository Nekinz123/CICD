# Operacion, CI/CD y despliegue

## Flujo

```text
feature/* -> develop -> testing -> main -> produccion
```

- `feature/* -> develop`: funcionalidad aprobada y checks correctos.
- `develop -> testing`: version candidata y validacion completa.
- `testing -> main`: solo con checks, aprobaciones y PR requeridos.
- Merge en `main`: unico evento que despliega a produccion.
- `develop -> main` esta prohibido.

## CI y entornos

Cada PR instala desde lockfile, verifica formato/lint, levanta PostgreSQL si
aplica, ejecuta pruebas unitarias e integracion, construye frontend/backend y
publica resultados. `feature/*` se valida antes de `develop`; `testing` agrega
integracion, E2E, seguridad, build y smoke tests.

Local usa React, NestJS, PostgreSQL y Docker Compose; permite seeds que nunca
llegan a Azure. Staging representa `testing`, usa Azure App Service y Azure
Database for PostgreSQL Flexible Server separados de produccion, secretos y
datos propios, y recibe solo versiones que pasaron CI. Produccion no usa seeds.

## Seguridad

No versionar `.env`, contrasenas, tokens, certificados ni cadenas de conexion.
Usar secretos de GitHub/Azure, permisos minimos, HTTPS, credenciales separadas,
logs sin secretos y revision de vulnerabilidades. CORS, migraciones, sesiones,
backups y rollback deben ser controlados por entorno. GitHub debe proteger ramas
y exigir checks/aprobaciones; Actions por si solo no impide merges incorrectos.

## Release

En staging verificar `/health`, login, logout, autorizacion, migraciones y logs.
En produccion crear notas de release, fusionar `testing` en `main`, desplegar,
verificar health y flujos principales. Si falla la aplicacion, revertir el
artefacto; si falla una migracion, seguir su procedimiento antes de modificar
datos.
