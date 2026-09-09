# Contexto del producto

## Objetivo

Aplicacion web educativa para aprender desarrollo moderno, seguridad, pruebas,
Git, CI/CD, contenedores y despliegue.

## Primera version

Debe permitir iniciar sesion, reconocer identidad y rol, mostrar acceso correcto
al usuario estandar y permitir al administrador listar, crear, editar y eliminar
usuarios.

Roles:

- `ADMIN`: gestiona usuarios.
- `USER`: inicia sesion, sin funciones administrativas.

El backend valida identidad y rol en cada endpoint administrativo. Ocultar
botones en React no es seguridad. Las contrasenas usan hash seguro; respuestas,
logs y errores no exponen credenciales, secretos ni detalles sensibles.

## Fuera de alcance

Recuperacion de contrasena, OAuth, verificacion por correo, perfiles avanzados,
auditoria avanzada, multi-organizacion, permisos complejos y multi-tenant.

## Stack

React; Node.js con NestJS sobre Express; PostgreSQL; Git/GitHub; GitHub Actions;
Docker Compose en local; Microsoft Azure en staging y produccion. Las versiones
exactas estan solo en `versiones.md`.

## Estado actual

La base tecnica del frontend ya esta creada con Vite y React. No se debe rehacer
ni considerar pendiente como bloque inicial; el frontend funcional se completara
despues de que el backend y sus contratos reales esten listos.

## Ramas y promocion

`feature/<nombre>` nace de `develop`. El flujo obligatorio es:

```text
feature/* -> develop -> testing -> main -> produccion
```

`develop` integra cambios, `testing` valida en staging y `main` contiene codigo
de produccion. Nunca se fusiona `develop` directamente con `main`.
