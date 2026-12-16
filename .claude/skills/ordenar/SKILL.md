---
name: ordenar
description: Puesta al día del sistema de Melu, cada una o dos semanas - corrige estados viejos, archivos sueltos, comandos que no se usan, y le pregunta qué le molestó o qué repitió para mejorarlo. Triggers - /ordenar, "ordená todo", "limpiá el sistema", "está todo desordenado", "poné al día el sistema".
---

# /ordenar: poner al día el sistema

Para qué existe: con el uso, lo escrito queda viejo (un proyecto que terminó, un dato que cambió) y el sistema empieza a contestar con información vieja. Esta pasada lo corrige. Regla: **arregla, no informa**. Nunca termina en una lista de cosas para que ella lea después.

1. **Estados.** Revisá cada `proyectos/*/ESTADO.md`. Lo que se pueda corregir con lo que ya sabés (por la charla, por `decisiones.md`), corregilo. Si la fecha tiene más de 3 semanas y no sabés, anotalo para el paso 5. Proyecto terminado: a `archivo/`.
2. **Archivos sueltos.** Lo que esté fuera de lugar va a la carpeta de su proyecto o a `archivo/`. Nada se borra sin su sí.
3. **Perfil e instrucciones.** `yo/perfil.md` y `CLAUDE.md`: que no se contradigan y no tengan relleno. Si dos textos se contradicen, vale lo último que dijo ella. Perfil de menos de 80 líneas: cada línea tiene que cambiar cómo la ayudás; si no, se va.
4. **Comandos.** Si un comando de `comandos/` falló o salió distinto de lo que ella quería en las últimas semanas, corregí su archivo. La lista de los suyos en `CLAUDE.md` tiene que coincidir con los archivos que existen. Si `yo/chrome-perfiles.md` tiene más de 2 meses, volvé a medir (paso 1 de `/perfiles`) y corregí si cambió.
5. **Preguntas, de a una.** Lo que solo ella puede contestar (¿este proyecto sigue?, ¿esto se borra?): una por mensaje, con tu recomendación primero. Máximo 5. Si dice "después", no insistas.
6. **Una mejora.** Una sola pregunta: "¿Qué hiciste a mano varias veces o qué te molestó estas semanas?". Primero mirá si se puede dejar de hacer. Si es algo que Claude hizo mal, agregá la regla en `CLAUDE.md` ("Reglas que se fueron sumando") o en su archivo de `comandos/`. Si es una tarea repetida, hacé `/aprende` con ella. Una mejora por pasada.

Respuesta final: qué cambiaste (máximo 5 líneas, en palabras simples) y qué le toca a ella (o "nada").
