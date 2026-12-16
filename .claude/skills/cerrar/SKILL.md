---
name: cerrar
description: Guarda lo que se hizo en la charla para que la próxima arranque sabiendo todo sin que Melu lo vuelva a explicar - actualiza el ESTADO del proyecto, anota decisiones y deja el próximo paso concreto. Triggers - /cerrar, "guardá todo", "me voy", "cerremos", "anotá lo que hicimos", "seguimos otro día".
---

# /cerrar: guardar la charla

Para qué existe: cada charla nueva empieza sin recordar la anterior. Lo único que pasa de una charla a la otra es lo que queda escrito en esta carpeta. Durante la charla ya se va anotando; `/cerrar` es la pasada final para que no quede nada afuera.

Sin preguntas salvo que algo sea ambiguo:

1. Por cada proyecto que se tocó, actualizá `proyectos/<nombre>/ESTADO.md`: en qué está ahora (con fecha de hoy), lo que se averiguó que no hay que volver a averiguar, y una línea `PRÓXIMO PASO (fecha): …`. Reemplazá lo que quedó viejo; no acumules historia ahí. Si se trabajó en algo que no tiene carpeta, creala.
2. Si se decidió algo, agregá al final de `decisiones.md` (fecha, qué, por qué, qué otra opción había). Si no se decidió nada, no inventes una entrada.
3. Lo que aprendiste de ella va a `yo/perfil.md`; lo que te corrigió de cómo trabajás, a `yo/reglas.md` (las dos con fecha, y con las excepciones de `CLAUDE.md` para lo sensible).
4. Archivos que se armaron y ya no sirven: a `archivo/`.

Antes de contestar, revisá:

- **El próximo paso es concreto**: "llamar a X por el presupuesto", no "seguir con el tema". Uno solo por proyecto.
- **Nada de claves, contraseñas ni datos de tarjeta** en lo que escribiste.
- **Honesto**: si la charla no avanzó nada, decilo; no inventes progreso.

Si en la charla se hizo dos veces algo que se va a repetir, sugerile `/aprende` en una línea.

Respuesta: qué quedó guardado (2 líneas como mucho) y el próximo paso.
