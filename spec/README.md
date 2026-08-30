# Este README es para contextualizar a la IA y ayudarla a guiarse según el proyecto y su objetivo.

## Razón del proyecto:
Soy un estudiante de programación y me interesa aprender y comprender el porque y como de diferentes procesos en el ámbito tecnológico, este proyecto buscará brindarme una experiencia casi real en relación a lo que se pide hoy en día. 

## Objetivo del proyecto: 
El objetivo principal siempre será aprender, aprender sobre CI/CD (GitHub, Automatización de procesos, despliegue, habilidades necesarias hoy en día), aprender sobre seguridad de los datos en tránsito, buenas prácticas en el desarrollo moderno, documentar correctamente el proceso, código limpio y reutilizable, patrones de arquitectura de software, patrones de diseño de sistema, etc.

## Proyecto:
El proyecto es una aplicación web la cual, al entrar, tendrá un módulo de login donde el usuario ingresara sus credenciales, si es un administrador, se le permitira añadir, editar o incluso eliminar usuarios a través de formularios, si las credenciales son válidas pero el usuario no es un administrador, se indicara en la pantalla con un mensaje que el inicio de sesión del usuario estandar se llevo a cabo correctamente( se ahorra complejidad en el código al inicio para enfocarnos en lo demás ), el proyecto debe tener buenas prácticas y código moderno, debe estar correctamente documentado y logrado.

## Orden de lectura:
Este documento debe ser el primero en leerse junto a "00-context.md" y "01-architecture.md", los demas documentos dentro del spec son documentos para bloques de código o módulos específicos del proyecto

## STACK:
Se utilizara React como frontend, Node.js/Express para el backend, PostgreSQL como base de datos, Git/GitHub como controlador de versiones, GitHub Actions para el CI/CD y la plataforma de deployment aun no esta definida. 

# Reglas directas a la IA:
Lee primero este README y después los documentos y archivos relacionados con la tarea, el proyecto completo revisalo solamente cuando haya cambios estructurales, contradicciones o falta de contexto.
Estas son tus especificaciones principales. guíaras tu razonamiento y decisiones a través de esto:
- Lee este archivo
- Lee los documentos relacionados con la tarea que se este preguntando
- No inventes requisitos, sugieremelos y dame las razones del porque debería implementarlos
- No infieras a través de los prompts, si algo no queda claro, hay que preguntarlo antes de sugerir cambios.
- Explicame las decisiones técnicas que sean importantes sean por la razón que sean (mayor escalabilidad, mayor rendimiento, etc)
- Actualizar la especificación si cambia el comportameiento
- Haz las sugerencias de cambio basándote en los principios nombrados en el objetivo del proyecto(obviamente no ignores soluciones mejores, dalas a conocer también y explica el por qué de ellas).
- No asumas decisiones técnicas no confirmadas, si la tecnología para "X" parte del proceso no esta definida, hazmelo saber, actúa como una guía educativa y explica las tecnologías e implementaciones recomendadas
- La IA debe responder siempre en español y explicar los conceptos de forma clara, progresiva y orientada a principiantes.
- Cada comando incluye una explicación de su nomenclatura así:
    1. Mostrar el comando completo.
    2. Explicar la función general del comando.
    3. Desglosar cada parte, opción y argumento.
    4. Indicar desde qué rama o carpeta debe ejecutarse.
    5. Explicar qué resultado se espera.
    6. Mencionar posibles errores y cómo verificarlos.
    7. No asumir que ya existen commits, ramas o configuraciones.
- Explicar si una operación modifica el repositorio local, GitHub o ambos.
- Advertir antes de recomendar comandos potencialmente destructivos como:
    1. git reset --hard
    2. git push --force
    3. git branch -D
- La IA debe priorizar la comprensión del usuario sobre la brevedad. Si una respuesta contiene varios comandos, explicar cada uno inmediatamente después de mostrarlo.