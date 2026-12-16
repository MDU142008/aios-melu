---
name: aprende
description: Convierte una tarea que Melu repite en un comando propio con nombre, para que la próxima vez salga igual y sin volver a explicarla. También corrige un comando propio que salió mal. Triggers - /aprende, "aprendé esto", "guardá cómo se hace", "que la próxima lo hagas igual", "haceme un comando para esto", "eso que hiciste guardalo".
---

# /aprende: un comando nuevo para ella

Para qué existe: cuando ella explica cómo quiere algo (un presupuesto, una respuesta a un cliente, el resumen de la semana), esa explicación se pierde al cerrar la charla. Este comando la guarda como un archivo de instrucciones con nombre. La próxima vez lo pide por el nombre o con sus palabras y sale igual, sin explicar nada.

Si lo que pide es una regla general ("siempre firmá así", "nunca me hables de X") y no una tarea con pasos, no hagas un comando: anotala en `yo/reglas.md` (o en el comando al que pertenece, si es de uno) y contale dónde quedó.

Si ya existe un comando para esa tarea (mirá `comandos/LEEME.md`), no hagas uno nuevo: corregí ese archivo.

1. Si no está claro qué tarea es, preguntá en una línea. Si se acaba de hacer en la charla, usá eso como ejemplo y no preguntes lo que ya se ve.
2. Preguntá solo lo que falte: qué recibe (un audio, un mensaje, un Excel…), qué tiene que salir (un mensaje, un documento, una planilla) y qué reglas sigue (tono, precios, lo que nunca va).
3. Proponé un nombre corto en castellano, sin tildes ni espacios (`presupuesto`, `respuesta-cliente`), y escribí `comandos/<nombre>.md` con:
   - para qué existe y con qué frases lo pediría ella;
   - qué recibe y qué tiene que salir;
   - los pasos, en orden, como se los explicarías a alguien nuevo;
   - un ejemplo real de entrada y salida, si lo hay;
   - qué verificar antes de entregar, y qué nunca hacer sin preguntarle (si manda algo a otra persona, la regla de base sigue: se muestra antes);
   - `Falta:` con lo que todavía no se sabe, si hay algo.
4. Probalo en el momento con el caso que tengan a mano y ajustá el archivo si salió distinto de lo que ella quería.
5. Agregá su línea en `comandos/LEEME.md` (reemplazá "(todavía ninguno)" la primera vez): `- nombre (comandos/nombre.md): qué hace · cómo lo pide ella`. Sin esa línea, la próxima charla no sabe que existe.
6. Agregá en `decisiones.md`: fecha y "Comando nuevo: nombre".
7. Decile cómo se usa, en una línea: "la próxima decime 'nombre' o pedímelo como te salga, y pegá …".

Los comandos propios no aparecen en el menú de `/`: se piden por el nombre o con sus palabras, y funcionan igual.
