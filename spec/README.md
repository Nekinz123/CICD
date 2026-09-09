# Especificaciones

Proyecto educativo de una aplicacion web profesional: React, NestJS, PostgreSQL,
seguridad, pruebas, Git, CI/CD, Docker y Azure.

## Autoridad y lectura

- `AGENTS.md`: reglas operativas para agentes.
- `contexto.md`: producto, alcance, seguridad y ramas.
- `arquitectura.md`: componentes, contratos y requisitos tecnicos.
- `plan.md`: orden de implementacion y criterios de salida.
- `versiones.md`: unica fuente de versiones; no cambiar valores sin una nueva
  decision aprobada.
- `operacion.md`: CI/CD, entornos y releases.
- `decisiones.md`: decisiones tecnicas aceptadas y sus consecuencias.

Lee siempre los cuatro primeros documentos. Lee los demas solo cuando la tarea
los necesite. Si hay contradiccion, detente y corrige la especificacion antes
de implementar. Todo cambio de comportamiento debe reflejarse aqui o en el
documento tematico correspondiente.

## Reglas de trabajo

- Responde en espanol, claro y orientado a un estudiante.
- No inventes requisitos ni decidas ambiguedades sin explicarlas y pedir
  confirmacion.
- Prioriza la comprension y las soluciones pequenas.
- Especifica, implementa, prueba, revisa seguridad, documenta y verifica.
- Antes de comandos, muestra el comando completo, explica su efecto, carpeta,
  rama, resultado esperado, riesgos y como verificarlo.
- Indica si una operacion modifica el repositorio local, GitHub o ambos.
- Advierte antes de recomendar `git reset --hard`, `git push --force` o
  `git branch -D`.
- No asumas commits, ramas, secretos, servicios ni configuraciones existentes.
