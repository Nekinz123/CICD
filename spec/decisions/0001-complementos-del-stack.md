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
- `argon2` `0.45.1` para hash seguro de contrasenas.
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
- Argon2 se debe validar mediante pruebas y documentacion de seguridad antes de
  publicar; la version base esta fijada en la ADR 0005.
