# CI/CD y despliegue

La automatizacion se implementa despues de que existan pruebas y scripts
locales confiables, pero se disena desde las primeras etapas.

## Orden

1. Verificaciones locales.
2. GitHub Actions en pull requests.
3. Construccion de artefactos o imagenes.
4. Despliegue a staging en Azure.
5. Pruebas de humo.
6. Promocion controlada a produccion.

Los detalles estan en `pipeline.md`, `environments.md`, `release.md` y
`security.md`.
