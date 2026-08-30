# Contexto del proyecto

## Propósito
Este proyecto es una aplicación web educativa para aprender prácticas
modernas de desarrollo, seguridad, documentación y CI/CD.

## Objetivo
Construir una aplicación de login que permita distinguir entre usuarios
administradores y usuarios estándar.

El proyecto también servirá para aprender progresivamente:

- Git y GitHub.
- Integración y entrega continua.
- Automatización de procesos.
- Seguridad de datos.
- Pruebas automatizadas.
- Arquitectura de software.
- Despliegue de aplicaciones.

## Alcance inicial
La aplicación deberá permitir:

- Iniciar sesión con credenciales.
- Identificar el rol del usuario.
- Mostrar un mensaje a los usuarios estándar.
- Permitir a los administradores listar usuarios.
- Permitir a los administradores crear usuarios.
- Permitir a los administradores editar usuarios.
- Permitir a los administradores eliminar usuarios.

## Roles

### Administrador
Puede realizar operaciones de gestión de usuarios.

### Usuario estándar
Puede iniciar sesión correctamente, pero no tendrá funcionalidades
administrativas en la primera versión.

## Reglas importantes
- Las operaciones administrativas deberán protegerse en el backend.
- Ocultar botones en el frontend no será suficiente como mecanismo de seguridad.
- Las contraseñas no deberán almacenarse en texto plano.
- No se deben inventar requisitos no definidos.
- Las decisiones técnicas importantes deberán explicarse antes de implementarse.
- Las decisiones confirmadas deberán documentarse en "spec/decisions/".


## Fuera del alcance inicial(En un futuro)
- Recuperación de contraseña.
- Inicio de sesión con Google u otros proveedores.
- Verificación por correo electrónico.
- Perfiles avanzados.
- Auditoría avanzada.
- Múltiples organizaciones o permisos complejos.
- Manejo de sesiones
- Método de autenticación.
- Rama "Testing".

## Stack conocido
- Frontend: React.
- Backend: Node.js con Express.
- Base de datos: PostgreSQL.
- Control de versiones: Git y GitHub.
- CI/CD: GitHub Actions.
- Estructura de ramas: develop, feature y main(principal)

## Decisiones pendientes
Todavía no se han definido:

- ORM o estrategia de acceso a PostgreSQL.
- Estructura de ramas.
- Entorno local.
- Plataforma de despliegue.
- Entornos de staging y producción.