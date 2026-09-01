# ADR 0004: Framework del backend

- Estado: aceptada.
- Fecha: 2026-09-01.

## Contexto

El proyecto necesita un backend Node.js organizado por responsabilidades, con
validacion, autenticacion, autorizacion, pruebas, persistencia y despliegue
reproducible. El stack inicial mencionaba Express directamente, pero el
proyecto requiere una estructura modular que facilite el aprendizaje y el
mantenimiento.

## Opciones

- Usar Express directamente y organizar manualmente la arquitectura.
- Usar NestJS sobre su adaptador Express.

## Decision

Se usara NestJS como framework del backend, ejecutado sobre Node.js y su
adaptador Express. La aplicacion se organizara mediante modulos, controladores,
servicios/providers, guards, pipes y filters cuando cada responsabilidad lo
justifique.

NestJS no gestionara directamente el esquema de PostgreSQL. Prisma continuara
siendo la herramienta para definir el esquema, generar el cliente y ejecutar
migraciones versionadas.

## Motivo

NestJS ofrece una estructura explicita, inyeccion de dependencias y patrones
integrados para validacion, autorizacion y pruebas. Esto encaja con el objetivo
educativo y con la separacion de responsabilidades definida para el proyecto,
sin cambiar el contrato de la API ni la base de datos.

## Consecuencias

- Se deben aprender los conceptos principales de NestJS y TypeScript.
- `express-session` continuara utilizandose mediante la integracion de NestJS
  con Express.
- El contrato de endpoints, el modelo de datos y las reglas de seguridad no
  cambian por adoptar NestJS.
- La etapa de fundaciones del backend debe crear modulos NestJS y sus pruebas.

## Impacto

- Actualizar `spec/README.md`, `spec/00-context.md`, `spec/01-architecture.md`,
  `spec/02-sdd.md` y `spec/cicd/environments.md`.
- Mantener Prisma y sus migraciones como mecanismo de persistencia.
