# Pipeline de GitHub Actions

## Flujo obligatorio de ramas

```text
feature/<nombre> -> develop -> testing -> main -> produccion
```

- `feature/* -> develop`: integra una funcionalidad aprobada.
- `develop -> testing`: prepara una version candidata y dispara la validacion
  completa.
- `testing -> main`: solo se permite si todas las comprobaciones de testing
  pasan y el pull request tiene las aprobaciones requeridas.
- `main -> produccion`: el merge a `main` dispara automaticamente el
  despliegue de produccion.
- `develop -> main`: esta ruta esta prohibida.

## Pull requests

El pipeline debe:

1. Instalar dependencias de forma reproducible.
2. Ejecutar linting y formateo en modo verificacion.
3. Levantar PostgreSQL si las pruebas lo requieren.
4. Ejecutar pruebas unitarias e integracion.
5. Construir frontend y backend.
6. Publicar el resultado en el pull request.

## Reglas por rama

- `feature/*` valida antes de fusionar a `develop`.
- `develop` no despliega a produccion ni puede fusionarse directamente con
  `main`.
- `testing` ejecuta las pruebas de integracion, extremo a extremo, seguridad,
  build y pruebas de humo de staging.
- `main` requiere pull request desde `testing`, aprobaciones y todos los
  checks obligatorios antes del merge.
- Un push o merge en `main` ejecuta el workflow de despliegue a produccion.

Los nombres concretos de workflows y acciones se definiran al implementar CI,
sin guardar tokens ni contrasenas en el repositorio.
