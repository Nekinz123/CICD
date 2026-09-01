# ADR 0002: Autenticacion basada en sesiones

- Estado: aceptada como alcance de la primera version.
- Fecha: 2026-08-31.

## Contexto

El producto necesita login y reconocimiento de roles. Ocultar informacion en
React no protege una operacion, por lo que la identidad debe ser validada en
NestJS.

## Decision

Se usaran sesiones gestionadas por NestJS mediante `express-session` y
persistidas en PostgreSQL. El servidor enviara una cookie de sesion con
`HttpOnly`, `SameSite` y `Secure` en entornos HTTPS. El rol se obtendra del
usuario asociado a la sesion y no de datos enviados por el frontend.

## Motivo

Es un flujo claro para aprender autenticacion web, cookies, invalidacion y
autorizacion del lado del servidor. Evita introducir JWT como requisito sin
necesidad para este proyecto.

## Consecuencias

- Login, logout y consulta de identidad forman parte de la primera version.
- Recuperacion de contrasena, OAuth y verificacion por correo siguen fuera del
  alcance.
- Se deben definir expiracion, renovacion y proteccion CSRF antes de exponerlo
  en produccion.
