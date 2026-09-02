# Especificaciones del proyecto

## Proposito

Este es un proyecto educativo con una estructura cercana a la de un proyecto
web profesional. El objetivo no es solo obtener una aplicacion funcional, sino
comprender sus decisiones, su seguridad, su automatizacion y su despliegue.

## Fuente de autoridad

- `AGENTS.md` contiene las instrucciones que los agentes deben seguir.
- Este archivo contiene el contexto global y el indice de especificaciones.
- `00-context.md` define el producto y su alcance.
- `01-architecture.md` define la arquitectura y las decisiones tecnicas base.
- `02-sdd.md` define el orden de ejecucion y los criterios de salida.
- `decisions/` contiene decisiones tecnicas confirmadas.
- `cicd/` contiene las especificaciones de automatizacion y despliegue.

Si dos documentos contradicen el alcance o el comportamiento, el trabajo se
detiene y la contradiccion debe resolverse actualizando la especificacion.
Una decision confirmada debe registrarse en `decisions/`.

## Reglas para los agentes

- Leer `AGENTS.md` y las especificaciones indicadas alli antes de trabajar.
- Responder siempre en español, de forma clara, progresiva y orientada a un
  estudiante.
- No inventar requisitos. Si falta una decision, señalarlo, explicar las
  opciones y pedir confirmacion antes de implementarla.
- No inferir requisitos a partir del prompt. Si algo no esta claro, preguntar
  antes de sugerir cambios.
- Basar las sugerencias en los objetivos del proyecto, sin ocultar soluciones
  mejores; explicar sus ventajas, costes y motivo.
- Explicar las decisiones tecnicas importantes y su motivo.
- Actualizar la especificacion cuando cambie el comportamiento del sistema.
- Priorizar la comprension sobre la brevedad.
- Revisar el proyecto completo solo ante cambios estructurales,
  contradicciones o falta de contexto; en los demas casos leer lo relacionado
  con la tarea.
- Antes de ejecutar un comando, mostrarlo completo y explicar su funcion
  general, cada opcion y argumento, la carpeta y rama desde donde se ejecuta,
  el resultado esperado y los errores posibles y su verificacion.
- Indicar si una operacion modifica el repositorio local, GitHub o ambos.
- Advertir antes de recomendar `git reset --hard`, `git push --force` o
  `git branch -D`.
- No asumir commits, ramas, secretos, servicios o configuraciones existentes.

## Stack confirmado

- Frontend: React.
- Backend: Node.js con NestJS sobre el adaptador Express.
- Base de datos: PostgreSQL.
- Control de versiones: Git y GitHub.
- Automatizacion: GitHub Actions.
- Contenedores locales: Docker y Docker Compose.
- Despliegue: Microsoft Azure.

Las herramientas complementarias confirmadas y sus motivos estan en
`01-architecture.md` y `decisions/`.

## Orden de lectura

1. `spec/README.md`.
2. `spec/00-context.md`.
3. `spec/01-architecture.md`.
4. `spec/02-sdd.md`.
5. El documento especifico relacionado con la tarea.
