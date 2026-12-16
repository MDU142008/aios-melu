---
name: aprende
description: Convierte una tarea que Melu repite en un comando propio con nombre, para que la próxima vez salga igual y sin volver a explicarla. Triggers - /aprende, "aprendé esto", "guardá cómo se hace", "que la próxima lo hagas igual", "haceme un comando para esto".
---

# /aprende: un comando nuevo para ella

Para qué existe: cuando ella explica cómo quiere algo (un presupuesto, una respuesta a un cliente, el resumen de la semana), esa explicación se pierde al cerrar la charla. Este comando la guarda como un archivo de instrucciones con nombre. La próxima vez escribe `/nombre` y sale igual, sin explicar nada.

1. Si no está claro qué tarea es, preguntá en una línea. Si se acaba de hacer en la charla, usá eso como ejemplo.
2. Preguntá solo lo que falte: qué recibe (un audio, un mensaje, un Excel…), qué tiene que salir (un mensaje, un documento, una planilla) y qué reglas sigue (tono, precios, lo que nunca va).
3. Proponé un nombre corto en castellano (`/presupuesto`, `/respuesta-cliente`) y escribí `.claude/skills/<nombre>/SKILL.md` con:
   - arriba, entre líneas `---`: `name: <nombre>` y `description: <qué hace y con qué frases ella lo pediría>` (igual que los otros comandos de esa carpeta);
   - una línea de para qué existe;
   - los pasos, en orden, como se los explicarías a alguien nuevo;
   - un ejemplo real de entrada y salida, si lo hay;
   - qué verificar antes de entregar, y qué nunca hacer sin preguntarle.
4. Probalo en el momento con el caso que tengan a mano y ajustá si salió distinto de lo que ella quería.
5. Anotá el comando nuevo en la sección "Comandos" de `CLAUDE.md` (una línea) y en `decisiones.md`.

Decile cómo se usa: "la próxima escribí /<nombre> y pegá …". Si el comando no aparece al escribir `/`, que abra una charla nueva.

Si un comando que ya existe salió mal, no hagas uno nuevo: corregí ese archivo.
