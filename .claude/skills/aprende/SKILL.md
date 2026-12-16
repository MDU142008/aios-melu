---
name: aprende
description: Convierte una tarea que Melu repite en un comando propio con nombre, para que la próxima vez salga igual y sin volver a explicarla. Triggers - /aprende, "aprendé esto", "guardá cómo se hace", "que la próxima lo hagas igual", "haceme un comando para esto".
---

# /aprende: un comando nuevo para ella

Para qué existe: cuando ella explica cómo quiere algo (un presupuesto, una respuesta a un cliente, el resumen de la semana), esa explicación se pierde al cerrar la charla. Este comando la guarda como un archivo de instrucciones con nombre. La próxima vez lo pide por el nombre o con sus palabras y sale igual, sin explicar nada.

1. Si no está claro qué tarea es, preguntá en una línea. Si se acaba de hacer en la charla, usá eso como ejemplo.
2. Preguntá solo lo que falte: qué recibe (un audio, un mensaje, un Excel…), qué tiene que salir (un mensaje, un documento, una planilla) y qué reglas sigue (tono, precios, lo que nunca va).
3. Proponé un nombre corto en castellano (`presupuesto`, `respuesta-cliente`) y escribí `comandos/<nombre>.md` con:
   - una línea de para qué existe y con qué frases lo pediría ella;
   - qué recibe y qué tiene que salir;
   - los pasos, en orden, como se los explicarías a alguien nuevo;
   - un ejemplo real de entrada y salida, si lo hay;
   - qué verificar antes de entregar, y qué nunca hacer sin preguntarle;
   - "Falta:" con lo que todavía no se sabe, si hay algo.
4. Probalo en el momento con el caso que tengan a mano y ajustá el archivo si salió distinto de lo que ella quería.
5. Anotalo en `CLAUDE.md`, sección "Comandos", en la lista de los suyos (reemplazá "(todavía ninguno)" la primera vez): "- nombre (comandos/nombre.md): qué hace · cómo lo pide ella". Sin esa línea, la próxima charla no sabe que existe.
6. Decile cómo se usa: "la próxima decime 'nombre' o pedímelo como te salga, y pegá …".

Si un comando que ya existe salió mal, no hagas uno nuevo: corregí ese archivo.

Los comandos propios no van en `.claude/skills/`: esa carpeta está protegida y el guardado se frena. Solo si ella pide que el comando aparezca en el menú al escribir `/`, avisale antes que le va a aparecer un cartel pidiendo permiso para guardar en `.claude`, que es normal y que toque "Permitir"; ahí creá `.claude/skills/<nombre>/SKILL.md` con `name`, una `description` con sus frases y una sola instrucción: "Leé `comandos/<nombre>.md` y seguilo". Si el guardado se frena igual, no insistas: el comando ya funciona por el nombre.
