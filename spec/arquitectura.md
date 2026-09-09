# Arquitectura y contratos

## Componentes

```text
React -> API NestJS/Node.js -> PostgreSQL
                         +-> sesiones persistidas
```

- React presenta formularios, estados y resultados; no autoriza operaciones.
- NestJS valida, autentica, autoriza y expone la API mediante Express.
- PostgreSQL almacena usuarios y sesiones.
- Prisma define el esquema, genera el cliente y ejecuta migraciones.
- `express-session` y `connect-pg-simple` gestionan sesiones persistidas.
- `argon2` genera hashes; Docker Compose proporciona el entorno local.

La base Vite/React ya existe. El backend y la persistencia se implementaran
primero; despues se conectara y completara el frontend funcional.

## Autenticacion

1. React envia credenciales por HTTPS.
2. NestJS busca el usuario y compara la contrasena con el hash.
3. Una credencial valida crea sesion y cookie `HttpOnly`; `Secure` en HTTPS y
   `SameSite` definido.
4. El backend recupera sesion y rol en cada solicitud protegida.
5. Logout invalida sesion y cookie.

El rol siempre procede del backend. La primera version no incluye recuperacion de
contrasena, OAuth ni verificacion por correo.

## API inicial

| Metodo | Ruta | Acceso | Uso |
| --- | --- | --- | --- |
| GET | `/health` | publico | disponibilidad |
| POST | `/auth/login` | publico | iniciar sesion |
| POST | `/auth/logout` | sesion | cerrar sesion |
| GET | `/auth/me` | sesion | identidad y rol |
| GET | `/users` | `ADMIN` | listar |
| POST | `/users` | `ADMIN` | crear |
| PATCH | `/users/:id` | `ADMIN` | editar |
| DELETE | `/users/:id` | `ADMIN` | eliminar |

Errores consistentes no incluyen hashes, credenciales, secretos ni detalles
internos.

## Usuario minimo

`id`, `email` unico, `passwordHash`, `role` (`ADMIN` o `USER`), `createdAt` y
`updatedAt`.

Antes del CRUD deben decidirse: politica de contrasenas, ultimo administrador,
autoeliminacion, sensibilidad a mayusculas del email, expiracion/renovacion de
sesiones, CORS por entorno y migraciones durante despliegue.

## Requisitos tecnicos

- Configuracion por variables de entorno y ningun secreto versionado.
- Validacion en backend aunque React valide.
- Logs sin datos sensibles.
- Modulos, controladores, servicios, persistencia, guards, pipes y filters solo
  cuando tengan responsabilidad real.
- Pruebas directas de autorizacion denegada contra la API.
- Las versiones aprobadas estan en `versiones.md`.
