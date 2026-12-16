---
name: cerrar
description: Guarda lo que se hizo en la charla para que la próxima arranque sabiendo todo sin que Melu lo vuelva a explicar - actualiza el ESTADO del proyecto, anota decisiones y deja el próximo paso concreto. Triggers - /cerrar, "guardá todo", "me voy", "cerremos", "anotá lo que hicimos", "seguimos otro día".
---

# /cerrar: guardar la charla

Para qué existe: cada charla nueva empieza sin recordar la anterior. Lo único que pasa de una charla a la otra es lo que queda escrito en esta carpeta. `/cerrar` es el momento de escribirlo.

Sin preguntas salvo que algo sea ambiguo. Hacé esto y contale el resultado:

1. Por cada proyecto que se tocó, actualizá `proyectos/<nombre>/ESTADO.md`: en qué está ahora (con fecha de hoy), lo que se aprendió que no hay que volver a averiguar, y una línea `PRÓXIMO PASO (fecha): …`. Reemplazá lo que quedó viejo; no acumules historia ahí. Si se trabajó en algo que no tiene carpeta, creala.
2. Si se decidió algo, agregá al final de `decisiones.md`: fecha, qué se decidió, por qué, qué otra opción había, en 2-4 líneas. Si no se decidió nada, no inventes una entrada.
3. Si aprendiste algo estable de ella (preferencia, persona, regla de su trabajo), anotalo en `yo/perfil.md`.
4. Archivos que se crearon y ya no sirven: a `archivo/`.

Antes de contestar, revisá:

- **El próximo paso es concreto**: "llamar a X por el presupuesto", no "seguir con el tema". Uno solo, no una lista.
- **Nada de claves, contraseñas ni datos de tarjeta** en lo que escribiste. Si apareció alguno en la charla, se nombra ("la clave del banco"), no se copia.
- **Honesto**: si la charla no avanzó nada, decilo; no inventes progreso.

Si en la charla se hizo dos veces algo que se va a repetir, sugerile `/aprende` en una línea.

Respuesta final, 3 líneas: qué quedó guardado, cuál es el próximo paso, y qué le toca a ella (o "nada").
