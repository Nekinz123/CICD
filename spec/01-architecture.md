# Arquitectura y decisiones base

## Estado

Esta arquitectura es la base de implementacion propuesta para la primera
version. Las decisiones importantes tienen un registro en `spec/decisions/`.
Si una decision cambia, debe actualizarse su registro y este documento.

## Componentes

```text
React -> API NestJS/Node.js -> PostgreSQL
              |
              +-> sesiones persistidas en PostgreSQL
```

- React presenta formularios, estados y resultados.
- NestJS valida solicitudes, autentica usuarios, autoriza roles y expone la
  API. Se utilizara su adaptador Express para la capa HTTP.
- PostgreSQL almacena usuarios y sesiones.
- React nunca decide por si solo si una operacion esta autorizada.

## Herramientas complementarias confirmadas

- Prisma como ORM y sistema de migraciones.
- `express-session` integrado en NestJS para sesiones del backend.
- `connect-pg-simple` para persistir sesiones en PostgreSQL.
- `argon2` para hash seguro de contrasenas.
- Docker Compose para levantar PostgreSQL y los servicios locales.

Estas herramientas no sustituyen al stack confirmado; son decisiones de
implementacion confirmadas para reducir codigo accidental y mantener un flujo
educativo.

## Versiones base confirmadas

Estas son las versiones estables seleccionadas al 2026-09-01. Las versiones
exactas instaladas quedaran registradas en el lockfile del package manager.

| Componente | Version | Nota |
| --- | --- | --- |
| Node.js | `24.20.0` | LTS |
| NestJS | `12.0.1` | `@nestjs/common`, `core`, `platform-express` y `testing` |
| React | `19.2.8` | Incluye `react-dom` en la misma version |
| TypeScript | `7.0.2` | Compilador del backend y frontend |
| Vite | `8.2.2` | Build y servidor de desarrollo del frontend |
| `@vitejs/plugin-react` | `6.1.1` | Integracion React para Vite |
| `@types/react` | `19.2.18` | Tipos de React |
| `@types/react-dom` | `19.2.5` | Tipos de React DOM |
| Prisma y `@prisma/client` | `7.10.0` | ORM y migraciones |
| PostgreSQL | `18.6` | Release estable |
| Express | `5.2.1` | Adaptador HTTP utilizado por NestJS |
| `express-session` | `1.19.0` | Sesiones mediante el adaptador Express |
| `connect-pg-simple` | `10.0.0` | Almacenamiento de sesiones |
| `argon2` | `0.45.1` | Hash de contrasenas |
| `@types/express` | `5.0.6` | Tipos del adaptador Express |
| `@types/express-session` | `1.19.0` | Tipos de sesiones |
| `class-validator` | `0.15.1` | Validacion de DTOs |
| `class-transformer` | `0.5.1` | Transformacion de DTOs |
| Jest | `30.5.1` | Pruebas del backend |
| `@nestjs/testing` | `12.0.1` | Utilidades de pruebas NestJS |
| Supertest | `7.2.2` | Pruebas HTTP de integracion |
| Vitest | `4.1.11` | Pruebas del frontend |
| `@testing-library/react` | `16.3.3` | Pruebas de componentes React |
| `@testing-library/jest-dom` | `7.0.1` | Matchers para DOM con Vitest |
| jsdom | `30.0.1` | Entorno DOM para pruebas |
| ESLint | `10.9.1` | Analisis estatico |
| Prettier | `3.9.6` | Formateo |
| `@types/node` | `24.13.3` | Tipos compatibles con Node.js 24 |
| Git | `2.55.0` | Control de versiones local |
| Docker Desktop | `4.88.1` | Entorno local; incluye Docker Compose |
| Package manager | `npm` `12.0.2` | Gestor de paquetes del proyecto |

No se utilizaran versiones `alpha`, `beta`, `rc`, `canary`, `experimental` ni
otras versiones de pre-lanzamiento en los entornos del proyecto. Los parches de
seguridad se actualizaran manteniendo la compatibilidad y se validaran en CI.
Las acciones de GitHub Actions se fijaran a commits SHA completos, conservando
la version legible en un comentario. Azure usara los runtimes y las versiones de
API soportadas que se documenten en el plan de despliegue. Docker Compose usara
la especificacion moderna sin el campo de version obsoleto.

## Flujo de autenticacion

1. React envia credenciales por HTTPS a NestJS.
2. NestJS busca el usuario mediante la capa de persistencia.
3. NestJS compara la contrasena recibida con el hash almacenado.
4. Si es valida, crea una sesion y envia una cookie `HttpOnly`, `Secure` en
   entornos no locales y con politica `SameSite` definida.
5. En cada solicitud protegida, NestJS recupera la sesion y obtiene el rol desde
   el backend.
6. Al cerrar sesion, la sesion se invalida y la cookie deja de ser valida.

La primera version no incluye recuperacion de contrasena, OAuth ni verificacion
por correo.

## API inicial

Los nombres son un contrato inicial y pueden refinarse antes de implementar.

| Metodo | Ruta | Requiere rol | Proposito |
| --- | --- | --- | --- |
| `GET` | `/health` | No | Comprobar disponibilidad |
| `POST` | `/auth/login` | No | Iniciar sesion |
| `POST` | `/auth/logout` | Sesion | Cerrar sesion |
| `GET` | `/auth/me` | Sesion | Obtener identidad y rol |
| `GET` | `/users` | Administrador | Listar usuarios |
| `POST` | `/users` | Administrador | Crear usuario |
| `PATCH` | `/users/:id` | Administrador | Editar usuario |
| `DELETE` | `/users/:id` | Administrador | Eliminar usuario |

Las respuestas de error deben tener una forma consistente, sin incluir hashes,
credenciales, secretos ni detalles internos del servidor.

## Modelo minimo de usuario

- `id`.
- `email` unico.
- `passwordHash`.
- `role`: `ADMIN` o `USER`.
- `createdAt`.
- `updatedAt`.

Las reglas de eliminar al ultimo administrador, cambiar roles y editar la
propia cuenta deben confirmarse antes de crear el CRUD.

## Requisitos no funcionales

- Configuracion por variables de entorno.
- No incluir secretos en el repositorio.
- Validar datos en el backend aunque React tambien valide.
- Registrar errores sin datos sensibles.
- Separar rutas, controladores, servicios y persistencia sin crear capas
  vacias sin una responsabilidad clara.
- Probar los casos de autorizacion denegada llamando directamente a la API.

## Ambiguedades que deben resolverse antes de implementar

- Politica exacta de contrasenas.
- Si un administrador puede eliminarse o eliminar al ultimo administrador.
- Si un email se trata sin distincion entre mayusculas y minusculas.
- Tiempo de expiracion y politica de renovacion de sesiones.
- Origenes permitidos por CORS en local, staging y produccion.
- Estrategia de migraciones durante un despliegue.
