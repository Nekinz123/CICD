# ADR 0006: Flujo de implementacion por bloques

- Estado: aceptada.
- Fecha: 2026-09-01.

## Contexto

El proyecto se desarrollara de forma progresiva. Se busca evitar la creacion
anticipada de backend, base de datos o modulos que no se usaran inmediatamente,
asi como evitar avanzar un poco en cada capa sin terminar un bloque de trabajo.

## Opciones

- Inicializar frontend, backend y persistencia desde el principio y avanzar en
  todas las capas de forma horizontal.
- Completar bloques funcionales de forma secuencial, creando cada tecnologia
  cuando sea necesaria.

## Decision

Se usara un flujo por bloques funcionales:

1. Frontend casi completo con React y mocks temporales.
2. NestJS y PostgreSQL juntos, incorporando Prisma, migraciones y seed.
3. Autenticacion completa conectada al frontend.
4. Autorizacion y CRUD administrativo conectados al frontend.
5. Calidad, seguridad, Docker, CI/CD y despliegue.

Antes de implementar los mocks se definiran los contratos de API y sus estados
esperados. No se crearan modulos o archivos vacios de bloques futuros. Las
etapas de backend y persistencia se trataran como una sola fundacion porque el
backend necesita la base de datos para entregar funcionalidad real.

## Motivo

Este flujo permite concentrarse en una parte del sistema, obtener un resultado
visible y reducir el tiempo entre la creacion de una pieza y su uso. Tambien
mantiene el aprendizaje progresivo sin renunciar a la arquitectura definida.

## Consecuencias

- El frontend usara mocks de manera temporal y documentada.
- Puede existir algun ajuste al conectar la API, mitigado mediante contratos
  definidos previamente.
- NestJS, Prisma y PostgreSQL se crearan cuando el frontend requiera datos
  reales.
- La integracion entre bloques sera obligatoria antes de considerar terminada
  cada funcionalidad.

## Impacto

- `spec/02-sdd.md` define este orden como estrategia oficial de trabajo.
- El contrato de API debe estar definido antes de construir mocks.
- Las funcionalidades se validaran por bloque, incluyendo pruebas y seguridad.
