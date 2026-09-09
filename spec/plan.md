# Plan de desarrollo

Regla de cada tarea: especificar, implementar, probar, revisar seguridad,
documentar y verificar. No iniciar la siguiente etapa antes de cumplir la salida
de la anterior.

## Estado y orden principal

La base tecnica del frontend ya esta creada con Vite y React. No se rehace ni se
trata como trabajo pendiente. El trabajo funcional seguira este orden:

1. Definir alcance y contratos antes de implementar.
2. Construir el backend NestJS y la persistencia PostgreSQL.
3. Implementar autenticacion, sesiones e identidad en el backend.
4. Implementar autorizacion y CRUD de usuarios en el backend.
5. Completar y conectar el frontend con la API real.
6. Ejecutar calidad, seguridad, Docker, CI/CD y despliegue.

El backend es la fuente de verdad. React nunca sustituye sus validaciones ni su
autorizacion. No crear modulos vacios de etapas futuras.

## Etapas y salida

0. **Alcance:** roles, flujos, errores, criterios y limites comprobables.
1. **Repositorio y contratos:** estructura, versiones, scripts, `.env.example`,
   ramas, payloads, errores, estados y modelo sin ambiguedades criticas.
2. **Backend base:** NestJS, `/health`, modulos justificados, validacion,
   errores centralizados, CORS y pruebas; API predecible.
3. **Persistencia:** esquema Prisma, tablas usuario/sesion, indices,
   restricciones, migraciones, seed de desarrollo y comandos reproducibles.
4. **Autenticacion backend:** hash, login, cookie segura, sesion persistida,
   `/auth/me`, logout y pruebas de credenciales/sesion.
5. **CRUD backend:** guards de sesion/rol, `GET/POST/PATCH/DELETE /users`, reglas
   de roles y pruebas directas; `USER` no puede acceder a la API administrativa.
6. **Frontend funcional:** completar login, navegacion, formularios, cliente HTTP,
   estados de carga/exito/vacio/error, responsive y accesibilidad; conectar la
   base existente sin cambiar innecesariamente el contrato.
7. **Calidad:** pruebas unitarias, integracion, frontend, seguridad, secretos,
   dependencias, lint, formato y build sin fallos conocidos.
8. **Docker:** Dockerfiles, Compose, migraciones, persistencia, health checks y
   procedimiento local reproducible.
9. **CI:** instalacion reproducible, lint, pruebas, build, PostgreSQL si aplica,
   secretos y reglas de ramas en pull requests.
10. **Staging:** `testing` recibe `develop`; CI, integracion, E2E, seguridad,
    smoke tests, migraciones y logs seguros pasan en Azure.
11. **Produccion:** `testing -> main` aprobado; release, despliegue automatico,
    migraciones controladas, backups, rollback y verificaciones.
12. **Mantenimiento:** decisiones, especificaciones, dependencias, secretos,
    incidencias y alcance se mantienen sincronizados.

## Fin de la primera version

Backend con login/logout persistidos, identidad, autorizacion y CRUD correctos;
frontend conectado y funcional; contrasenas no expuestas; pruebas, CI y Docker
correctos; staging en `testing` y produccion automatica desde `main` mediante el
flujo obligatorio.
