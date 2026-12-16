---
name: ordenar
description: Puesta al día del sistema de Melu, cada dos semanas - corrige estados viejos, archivos sueltos y comandos que fallaron, y le pregunta qué le molestó o qué repitió para mejorarlo. Triggers - /ordenar, "ordená todo", "limpiá el sistema", "está todo desordenado", "poné al día el sistema".
---

# /ordenar: poner al día el sistema

Para qué existe: con el uso, lo escrito queda viejo (un proyecto que terminó, un dato que cambió) y el sistema empieza a contestar con información vieja. Esta pasada lo corrige. Regla: **arregla, no informa**. No termina en una lista de cosas para que ella lea después. Nada se borra: lo que sobra va a `archivo/`.

1. **Estados.** Revisá cada `proyectos/*/ESTADO.md`. Lo que se pueda corregir con lo que ya sabés (`decisiones.md`, otros archivos), corregilo. Si la fecha tiene más de 3 semanas y no sabés si sigue igual, guardalo para el paso 5. Proyecto terminado: su carpeta a `archivo/`.
2. **Archivos sueltos.** Lo que esté fuera de lugar va a la carpeta de su proyecto o a `archivo/`.
3. **Perfil y reglas.** `yo/perfil.md` y `yo/reglas.md`: que no se contradigan y no tengan relleno. Si dos líneas chocan, vale la de fecha más nueva. Perfil de menos de 80 líneas: cada línea tiene que cambiar cómo la ayudás; si no, a `archivo/perfil-viejo.md`.
4. **Comandos.** La lista de `comandos/LEEME.md` tiene que coincidir con los archivos de `comandos/`. Revisá las líneas `Falta:` de cada comando: si ya sabés el dato, completalo; si no, guardalo para el paso 5. Si `yo/chrome-perfiles.md` tiene más de 2 meses, volvé a medir (paso 1 de `/perfiles`) y corregí si cambió.
5. **Preguntas, de a una.** Lo que solo ella puede contestar (¿este proyecto sigue?, el dato de un `Falta:`): una por mensaje, con tu recomendación primero. Máximo 5. Si dice "después", no insistas.
6. **Una mejora.** Una sola pregunta: "¿Algún comando salió mal, o hiciste algo a mano varias veces estas semanas?". Si un comando salió mal, corregí su archivo. Si es algo que Claude hace mal, una regla en `yo/reglas.md`. Si es una tarea repetida, `/aprende` con ella. Si no sale nada, seguí.
7. Agregá en `decisiones.md`: `- AAAA-MM-DD · /ordenar` y lo principal que cambió, en una línea.

Respuesta final: qué cambiaste (máximo 5 líneas, en palabras simples).
