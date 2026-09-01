# ADR 0001: Herramientas complementarias

- Estado: aceptada como base educativa.
- Fecha: 2026-08-31.

## Contexto

El stack confirmado define React, Node.js/NestJS, PostgreSQL, Git/GitHub y
GitHub Actions, pero no define ORM, hash de contrasenas, sesiones ni entorno
local.

## Decision

Se usara:

- Prisma para acceso a PostgreSQL y migraciones.
- Una libreria de hash segura para contrasenas, preferentemente Argon2 si la
  compatibilidad del entorno lo permite; bcrypt es la alternativa educativa.
- `express-session` integrado en NestJS, con `connect-pg-simple`, para sesiones
  persistidas.
- Docker Compose para levantar PostgreSQL y los servicios locales.

## Motivo

Estas herramientas permiten practicar migraciones, persistencia, seguridad y
configuracion reproducible sin introducir una arquitectura innecesariamente
grande.

## Consecuencias

- Se deben aprender Prisma, sesiones y configuracion de Docker.
- Las sesiones requieren una tabla adicional en PostgreSQL.
- La libreria de hash se debe confirmar mediante pruebas y documentacion de
  seguridad antes de publicar.
