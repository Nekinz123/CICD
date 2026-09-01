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

## Herramientas complementarias propuestas

- Prisma como ORM y sistema de migraciones.
- `express-session` integrado en NestJS para sesiones del backend.
- `connect-pg-simple` para persistir sesiones en PostgreSQL.
- `bcrypt` o una alternativa equivalente para hash de contrasenas, sujeto a
  la decision de seguridad correspondiente.
- Docker Compose para levantar PostgreSQL y los servicios locales.

Estas herramientas no sustituyen al stack confirmado; son decisiones de
implementacion para reducir codigo accidental y mantener un flujo educativo.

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
- Versiones concretas de Node.js, React, PostgreSQL y dependencias.
- Estrategia de migraciones durante un despliegue.
