# ADR 0005: Versiones base del stack

- Estado: aceptada.
- Fecha: 2026-09-02.

## Contexto

El proyecto necesita una instalacion reproducible y compatible entre desarrollo,
CI, staging y produccion. Usar siempre la etiqueta `latest` podria introducir
cambios incompatibles o versiones de pre-lanzamiento sin una decision explicita.

## Decision

Se usaran estas versiones estables base:

- Node.js `24.20.0` (instalacion local).
- NestJS `12.0.1` con `@nestjs/platform-express`.
- React `19.2.8` y `react-dom` `19.2.8`.
- Babel React Compiler: `1.0.0`.
- TypeScript `6.0.3`.
- Vite `8.2.2` y `@vitejs/plugin-react` `6.1.1`.
- `@types/react` `19.2.18` y `@types/react-dom` `19.2.5`.
- Prisma y `@prisma/client` `7.10.0`.
- PostgreSQL `18.6`.
- Express `5.2.1` como adaptador HTTP de NestJS.
- `express-session` `1.19.0`.
- `connect-pg-simple` `10.0.0`.
- `argon2` `0.45.1`.
- `@types/express` `5.0.6` y `@types/express-session` `1.19.0`.
- `class-validator` `0.15.1` y `class-transformer` `0.5.1`.
- Jest `30.5.1`, `@nestjs/testing` `12.0.1` y Supertest `7.2.2`.
- Vitest `4.1.11`, `@testing-library/react` `16.3.3`,
  `@testing-library/jest-dom` `7.0.1` y jsdom `30.0.1`.
- ESLint `10.9.1` y Prettier `3.9.6`.
- `@types/node` `26.4.1`.
- Git `2.48.1.windows.1` (instalacion local).
- Docker Desktop `4.88.1`, usando el Compose incluido.
- `npm` `11.19.0` (instalacion local) como package manager.

Las dependencias se instalaran mediante un lockfile versionado y CI usara una
instalacion reproducible. No se usaran versiones `alpha`, `beta`, `rc`,
`canary`, `experimental` ni otras de pre-lanzamiento. Las actualizaciones de
seguridad compatibles se incorporaran y se probaran antes de integrarlas.

## Motivo

Node.js 24.20.0 y npm 11.19.0 se conservan porque son las versiones instaladas
localmente. Git 2.48.1.windows.1 tambien se conserva por la misma razon. NestJS, React, Vite y
las herramientas de calidad y pruebas se fijan en sus releases estables
actuales. Prisma `7.10.0` se elige porque la etiqueta
`latest` apunta a una release candidate de Prisma 8, que no cumple el criterio
de estabilidad adoptado para este proyecto. PostgreSQL `18.6` es una release
estable, mientras que PostgreSQL 19 aun se encuentra en beta.

## Consecuencias

- Las versiones mayores no se cambiaran automaticamente.
- Los parches de seguridad pueden actualizarse despues de ejecutar las pruebas.
- Una actualizacion mayor requiere revisar compatibilidad, actualizar la ADR y
  ejecutar las verificaciones del proyecto.
- Las versiones exactas resueltas deben mantenerse en el lockfile.

## Impacto

- Actualizar `spec/01-architecture.md` y `spec/02-sdd.md`.
- Crear el lockfile al preparar el repositorio.
- Configurar CI para instalar desde el lockfile y comprobar dependencias.
- Fijar cada GitHub Action a un commit SHA completo cuando se creen los
  workflows; no existe una version global de GitHub Actions que fijar.
- Documentar runtimes y versiones de API de Azure en el plan de despliegue.
