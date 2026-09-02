# Contexto del producto

## Proposito

Construir una aplicacion web educativa para aprender desarrollo moderno,
seguridad, pruebas, Git, CI/CD, contenedores y despliegue.

## Alcance de la primera version

La aplicacion permitira:

- Iniciar sesion con credenciales.
- Reconocer la identidad y el rol del usuario.
- Mostrar un mensaje de acceso correcto al usuario estandar.
- Permitir al administrador listar usuarios.
- Permitir al administrador crear usuarios.
- Permitir al administrador editar usuarios.
- Permitir al administrador eliminar usuarios.

## Roles

### Administrador

Puede realizar las operaciones de gestion de usuarios. El backend debe
comprobar su identidad y rol en cada endpoint administrativo.

### Usuario estandar

Puede iniciar sesion correctamente, pero no tiene funciones administrativas en
la primera version.

## Reglas funcionales y de seguridad

- Ocultar botones en React no es un mecanismo de seguridad.
- Las contraseñas se almacenan unicamente mediante un hash seguro.
- Las respuestas y los logs no deben exponer contraseñas ni credenciales.
- Los errores visibles para el usuario no deben revelar informacion sensible.
- Cada cambio de comportamiento debe reflejarse en `spec/`.

## Fuera del alcance de la primera version

- Recuperacion de contraseña.
- Inicio de sesion con Google u otros proveedores.
- Verificacion por correo electronico.
- Perfiles avanzados.
- Auditoria avanzada.
- Multiples organizaciones o permisos complejos.
- Funcionamiento multi-tenant.

Docker, CI/CD y despliegue no estan fuera del proyecto: se implementaran en
las etapas indicadas por `spec/02-sdd.md`. El mecanismo concreto de
autenticacion, la persistencia de sesiones y las herramientas complementarias
se definen en `01-architecture.md` y `decisions/`.

## Stack confirmado

- React para el frontend.
- Node.js y NestJS sobre el adaptador Express para el backend.
- PostgreSQL para la base de datos.
- Git y GitHub para control de versiones y colaboracion.
- GitHub Actions para CI/CD.
- Docker y Docker Compose para el entorno local.
- Microsoft Azure para staging y produccion.

## Estrategia de ramas

- `main`: codigo listo para produccion.
- `develop`: integracion de cambios aprobados.
- `testing`: rama obligatoria de validacion previa a produccion.
- `feature/<nombre>`: trabajo de una funcionalidad, creado desde `develop`.

El flujo obligatorio es `feature/* -> develop -> testing -> main`. No se debe
fusionar `develop` directamente con `main`. El paso de `develop` a `testing`
ejecuta las pruebas y validaciones de preproduccion. Solo despues de que pasen
se permite el pull request de `testing` hacia `main`; un merge aceptado en
`main` inicia automaticamente el despliegue a produccion.
