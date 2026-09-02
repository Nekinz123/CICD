# SDD: plan de desarrollo

## Proposito

Este documento define el orden real de trabajo del proyecto. Cada etapa tiene
un objetivo, actividades, entregables y un criterio de salida. No se avanza a
la siguiente etapa hasta que el criterio anterior se cumpla.

La regla general de cada tarea es: especificar, implementar, probar, revisar
seguridad, documentar y verificar. Las pruebas no se dejan exclusivamente para
el final.

## Estrategia de implementacion por bloques

Las etapas de implementacion se ejecutaran por bloques funcionales y no como
capas parcialmente inicializadas. No se crearan modulos, servicios o archivos
vacios mucho antes de que sean necesarios.

El orden de trabajo sera:

1. Completar casi todo el frontend con mocks temporales: pantallas, navegacion,
   estados, formularios y experiencia responsive.
2. Crear NestJS y PostgreSQL juntos cuando el frontend este listo para datos
   reales. En este bloque se incorporaran Prisma, migraciones y seed.
3. Implementar y conectar la autenticacion completa: login, sesiones, logout y
   consulta de identidad.
4. Implementar y conectar la autorizacion y el CRUD administrativo.
5. Ejecutar calidad, seguridad, Docker, CI/CD y despliegue.

El contrato de API, los payloads y los estados esperados deben definirse antes
de construir los mocks. Los mocks solo representan temporalmente ese contrato y
se reemplazaran por la implementacion real sin cambiar innecesariamente la
experiencia ya construida.

Las etapas 4 y 5 del plan, backend y persistencia, se consideran un unico bloque
de fundacion cuando se ejecute esta estrategia. Cada bloque puede dividirse en
tareas pequenas, pero no se inicializara el bloque siguiente hasta cumplir el
criterio de salida del anterior.

## Etapas

### 0. Descubrimiento y alcance

**Objetivo:** convertir el objetivo del producto en comportamientos
comprobables.

**Actividades:**

- Confirmar los roles administrador y usuario estandar.
- Definir los flujos de login, logout y consulta de identidad.
- Definir los flujos CRUD del administrador.
- Definir criterios de aceptacion y errores esperados.
- Confirmar limites de la primera version.

**Entregable:** requisitos funcionales y criterios de aceptacion.

**Salida:** cada funcionalidad tiene entrada, resultado esperado y errores
principales.

### 1. Preparacion del repositorio

**Objetivo:** crear una base reproducible para el equipo y los agentes.

**Actividades:**

- Confirmar estructura de frontend, backend, pruebas y documentacion.
- Usar las versiones base confirmadas en `spec/01-architecture.md` y registrar
  las versiones exactas resueltas en el lockfile.
- Verificar localmente Node.js, npm, Git y Docker Desktop en las versiones base
  confirmadas.
- Crear scripts de desarrollo, pruebas, linting y build.
- Crear `.env.example` sin secretos.
- Confirmar ramas `main`, `develop`, `testing` y `feature/<nombre>`.
- Documentar como instalar y ejecutar el proyecto.

**Entregable:** proyecto ejecutable localmente con instrucciones claras.

**Salida:** una instalacion limpia puede iniciar el proyecto y ejecutar las
verificaciones basicas.

### 2. Arquitectura y contratos

**Objetivo:** tomar decisiones antes de conectar componentes.

**Actividades:**

- Completar `spec/01-architecture.md`.
- Confirmar Prisma como acceso a PostgreSQL.
- Confirmar sesiones mediante cookie segura y almacenamiento en PostgreSQL.
- Definir endpoints, payloads, errores y estados HTTP.
- Definir modelo de usuario, roles y restricciones.
- Registrar decisiones en `spec/decisions/`.

**Entregable:** contrato de API, modelo de datos y decisiones aprobadas.

**Salida:** no quedan decisiones criticas sin resolver para comenzar la
implementacion.

### 3. Diseño de experiencia y frontend base

**Objetivo:** definir y construir la experiencia cliente antes de conectarla
con datos reales.

**Actividades:**

- Crear pantalla de login.
- Crear estados de carga, exito, vacio y error.
- Crear navegacion y pantallas base para usuario y administrador.
- Preparar cliente HTTP y configuracion por entorno.
- Validar accesibilidad basica de formularios.
- Usar mocks solo de forma temporal y documentada.

**Entregable:** flujo visual navegable.

**Salida:** el frontend puede recorrerse sin backend y sus estados principales
son comprensibles.

### 4. Fundaciones del backend

**Objetivo:** construir una API mantenible antes de implementar el negocio.

**Actividades:**

- Crear aplicacion NestJS y endpoint `/health`.
- Configurar modulos, controladores, servicios/providers y persistencia.
- Agregar validacion de solicitudes.
- Agregar manejo centralizado de errores mediante filters.
- Definir CORS segun entorno.
- Escribir pruebas basicas de salud y errores.

**Entregable:** API ejecutable con contrato de errores.

**Salida:** la API arranca, valida solicitudes y responde de forma predecible.

### 5. Persistencia y datos de desarrollo

**Objetivo:** hacer reproducible la base de datos.

**Actividades:**

- Crear esquema Prisma y migraciones PostgreSQL.
- Crear tabla de usuarios y tabla de sesiones.
- Definir unicidad, indices y restricciones.
- Crear seed exclusivo para desarrollo.
- Crear comandos para migrar y reiniciar la base local.
- Probar acceso correcto y errores de persistencia.

**Entregable:** base PostgreSQL que puede crearse desde cero.

**Salida:** el backend lee y escribe datos persistidos sin secretos en el
repositorio.

### 6. Autenticacion: primera rebanada funcional

**Objetivo:** completar login, identidad y logout de extremo a extremo.

**Actividades:**

- Aplicar hash seguro al crear o cambiar una contrasena.
- Implementar `POST /auth/login`.
- Crear sesion persistida y cookie con atributos seguros.
- Implementar `GET /auth/me` y `POST /auth/logout`.
- Conectar el formulario React con la API.
- Mostrar mensajes genericos para credenciales invalidas.
- Probar credenciales validas, invalidas, logout y sesion inexistente.

**Entregable:** login funcional con datos reales.

**Salida:** el backend identifica al usuario sin exponer contrasenas ni confiar
en datos de rol enviados por React.

### 7. Autorizacion y CRUD administrativo

**Objetivo:** permitir la gestion segura de usuarios.

**Actividades:**

- Crear guard de autenticacion.
- Crear guard de autorizacion para `ADMIN`.
- Implementar `GET`, `POST`, `PATCH` y `DELETE` de usuarios.
- Validar y hashear contrasenas nuevas.
- Definir las reglas para editar roles y eliminar administradores.
- Crear pantallas y formularios administrativos.
- Cubrir carga, vacio, exito, error y acceso denegado.
- Probar acceso directo de un usuario estandar a cada endpoint.

**Entregable:** CRUD completo protegido en backend y representado en React.

**Salida:** un usuario estandar no puede realizar operaciones administrativas
ni llamando directamente a la API.

### 8. Calidad y seguridad transversal

**Objetivo:** validar la version antes de automatizarla.

**Actividades:**

- Completar pruebas unitarias de validaciones y servicios.
- Completar pruebas de integracion de API y PostgreSQL.
- Probar los flujos de frontend relevantes.
- Revisar sesiones, cookies, CORS, logs y secretos.
- Revisar dependencias y errores de configuracion.
- Ejecutar linting, formateo y build de produccion.

**Entregable:** suite de calidad y lista de riesgos conocidos.

**Salida:** todos los criterios de aceptacion pasan y no hay fallos de
seguridad conocidos dentro del alcance.

### 9. Docker y entorno local

**Objetivo:** reproducir el entorno sin instalaciones manuales diferentes por
persona.

**Actividades:**

- Crear Dockerfiles para los servicios que se desplegaran como contenedores.
- Crear `docker-compose` para PostgreSQL y los servicios locales necesarios.
- Separar configuracion de desarrollo de la de produccion.
- Ejecutar migraciones desde un procedimiento documentado.
- Verificar persistencia, health checks y apagado de servicios.
- Documentar comandos de uso y problemas frecuentes.

**Entregable:** entorno local reproducible con Docker.

**Salida:** un colaborador puede levantar el entorno desde cero sin depender
de una base de datos instalada manualmente.

### 10. Integracion continua con GitHub Actions

**Objetivo:** verificar automaticamente cada pull request.

**Actividades:**

- Ejecutar instalacion reproducible.
- Ejecutar linting, pruebas y build.
- Levantar PostgreSQL como servicio de CI cuando sea necesario.
- Validar que no se incluyan secretos.
- Definir reglas para `feature/*`, `develop`, `testing` y `main`.
- Prohibir el paso directo de `develop` a `main`.
- Ejecutar el flujo `develop -> testing -> main` mediante pull requests.
- Documentar los workflows en `spec/cicd/`.

**Entregable:** workflows de CI visibles en GitHub.

**Salida:** un pull request no puede aprobarse si fallan las verificaciones
obligatorias.

### 11. Testing y staging en Azure

**Objetivo:** validar una version integrada antes de permitir su entrada a
produccion.

La rama `testing` es la frontera obligatoria de validacion. Su entorno
asociado sera staging.

**Plataforma definida:** Azure App Service para la aplicacion y Azure
Database for PostgreSQL Flexible Server para la base de datos. La separacion
exacta entre frontend y backend se documentara en el plan de despliegue.

**Actividades:**

- Crear recursos de staging separados de produccion.
- Actualizar `testing` desde `develop` mediante pull request.
- Ejecutar pruebas completas, de integracion, de extremo a extremo y de humo
  sobre el estado de `testing`.
- Bloquear el pull request `testing -> main` si falla cualquier comprobacion
  obligatoria.
- Configurar secretos mediante configuracion segura de Azure.
- Ejecutar migraciones de forma controlada.
- Configurar HTTPS, dominios, CORS y health checks.
- Desplegar una version aprobada por CI.
- Ejecutar pruebas de humo y verificar logs.

**Entregable:** entorno de staging accesible y documentado.

**Salida:** los flujos principales funcionan en staging sin secretos en el
repositorio y el pull request hacia `main` cumple sus comprobaciones.

### 12. Release y produccion

**Objetivo:** publicar de forma controlada y poder recuperar una version.

**Actividades:**

- Definir version y notas de release.
- Fusionar `testing` en `main` mediante un pull request aprobado.
- Desplegar automaticamente a produccion solo como consecuencia del merge en
  `main`.
- Ejecutar migraciones compatibles con la version desplegada.
- Configurar backups y retencion segun las capacidades disponibles.
- Definir rollback de aplicacion y procedimiento ante fallo de migracion.
- Verificar health checks, logs y flujos principales despues del despliegue.

**Entregable:** aplicacion en produccion con procedimiento operativo.

**Salida:** otra persona puede desplegar, verificar y recuperar la aplicacion.

### 13. Mantenimiento

**Objetivo:** mantener sincronizados el codigo, el comportamiento y las
especificaciones.

**Actividades:**

- Registrar nuevas decisiones como ADR.
- Actualizar specs al cambiar comportamiento.
- Revisar dependencias, secretos y logs.
- Registrar incidencias y acciones correctivas.
- Incorporar nuevas funcionalidades solo despues de redefinir el alcance.

## Criterio de finalizacion de la primera version

- Login y logout funcionan con usuarios persistidos.
- El backend reconoce identidad y rol.
- El usuario estandar no puede acceder al CRUD administrativo.
- El administrador puede completar el CRUD definido.
- Las contrasenas y credenciales no se exponen.
- Las pruebas y CI pasan.
- El proyecto se ejecuta con Docker localmente.
- `testing` valida en staging y `main` despliega automaticamente a produccion.
- El flujo `develop -> testing -> main` se respeta sin fusiones directas a
  `main`.
- Las decisiones relevantes y los procedimientos estan documentados.
