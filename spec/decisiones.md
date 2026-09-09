# Decisiones tecnicas aceptadas

Una decision es un requisito. Si cambia, no se borra: se agrega una nueva que
la reemplace y se actualizan los documentos afectados.

## 0001. Herramientas complementarias (aceptada, 2026-08-31)

Prisma gestiona PostgreSQL y migraciones; `argon2` hashes; `express-session` y
`connect-pg-simple` sesiones persistidas; Docker Compose el entorno local. Motivo:
practica reproducible con poca arquitectura. Costes: aprender estas herramientas,
probar seguridad y mantener tabla de sesiones. Versiones en `versiones.md`.

## 0002. Autenticacion por sesiones (aceptada, 2026-08-31)

NestJS gestiona sesiones en PostgreSQL y envia cookie `HttpOnly`, `SameSite` y
`Secure` en HTTPS. El rol proviene de la sesion del backend, no de React. Se
elige para aprender cookies, invalidacion y autorizacion sin introducir JWT.
Expiracion, renovacion y CSRF deben definirse antes de produccion.

## 0003. Azure y promocion (aceptada, 2026-08-31)

Docker Compose es local; GitHub Actions valida PR; `testing` es staging; solo el
merge aprobado `testing -> main` despliega a produccion. Azure usa App Service y
Database for PostgreSQL Flexible Server con entornos separados. GitHub debe
proteger ramas y exigir checks. Falta decidir si el frontend se sirve desde App
Service o un servicio estatico; Azure puede generar costes.

## 0004. NestJS sobre Express (aceptada, 2026-09-01)

NestJS organiza modulos, controladores, providers, guards, pipes y filters solo
cuando correspondan; Express es su adaptador y Prisma conserva esquema y
migraciones. Motivo: estructura, inyeccion, validacion, autorizacion y pruebas
educativas sin cambiar API ni datos.

## 0005. Versiones base (aceptada, 2026-09-02)

Se fijan las versiones exactas de `versiones.md` para instalaciones reproducibles
entre local, CI, staging y produccion. No usar `latest` ni pre-releases. Parches
compatibles se prueban; cambios mayores requieren revisar compatibilidad y esta
decision. Prisma `7.10.0` se mantiene porque `latest` apunta a una release
candidate de Prisma 8; PostgreSQL `18.6` es estable y PostgreSQL 19 era beta.

## 0006. Implementacion por bloques (aceptada, 2026-09-01)

La base tecnica Vite/React ya existe. Se implementan primero contratos, backend y
persistencia; despues autenticacion, autorizacion y CRUD en el backend; finalmente
se completa y conecta el frontend con la API real. Luego siguen calidad,
seguridad, Docker, CI/CD y despliegue. No se crean piezas vacias de etapas
futuras.
