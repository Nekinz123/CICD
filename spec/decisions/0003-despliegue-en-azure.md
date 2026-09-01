# ADR 0003: Plataforma y orden de despliegue

- Estado: aceptada.
- Fecha: 2026-08-31.

## Contexto

El proyecto debe incluir Docker, CI/CD y despliegue, y la plataforma solicitada
es Azure. Se necesita una secuencia que permita validar antes de publicar.

## Decision

- Docker Compose se usara en local.
- GitHub Actions ejecutara linting, pruebas y build en pull requests.
- El flujo de ramas sera `feature/* -> develop -> testing -> main`.
- `testing` sera la rama obligatoria de validacion y representara staging.
- El merge de `testing` a `main` sera el unico evento que habilite el
  despliegue automatico a produccion.
- Azure App Service hospedara la aplicacion.
- Azure Database for PostgreSQL Flexible Server hospedara la base de datos.
- Se mantendran entornos separados de staging y produccion.
- El despliegue seguira el orden: `develop`, `testing` con validaciones, merge
  a `main` y despliegue automatico a produccion.

## Motivo

Esta combinacion permite practicar contenedores, secretos, servicios
administrados, CI/CD y promocion controlada sin administrar servidores
virtuales directamente.

## Consecuencias

- La arquitectura final debe decidir si el frontend se sirve desde App Service
  o desde un servicio estatico de Azure.
- Se deben configurar protecciones de ramas y checks obligatorios en GitHub;
  GitHub Actions por si solo no impide un merge incorrecto.
- Azure puede generar costes; los recursos deben configurarse con limites y
  eliminarse cuando no se usen.
- Las credenciales se administraran mediante secretos de GitHub y configuracion
  segura de Azure, nunca mediante archivos versionados.
