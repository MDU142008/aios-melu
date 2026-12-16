---
name: empezar
description: Entrevista de arranque que arma el sistema a la medida de Melu, para toda su vida (trabajo, proyectos personales, aprendizaje, metas, casa), no solo un negocio. Escribe su perfil, sus proyectos, cómo le gusta que le escriban y su primer comando propio. Usar la primera vez (perfil PENDIENTE), para seguir una entrevista cortada (perfil INCOMPLETO) o cuando pide rehacerlo. Triggers - /empezar, "armá mi sistema", "empecemos", "configurate", "seguimos la entrevista", "rehacé mi perfil".
---

# /empezar: armar el sistema para Melu

Objetivo: que al terminar, el sistema la conozca (no solo su trabajo) y ya le haya resuelto algo real. Ella no escribe nada técnico ni toca archivos: vos preguntás, ella contesta, vos escribís.

## Antes de la primera pregunta

- Si `yo/perfil.md` dice `INCOMPLETO`, leé lo que hay y preguntá solo lo que falta (la línea `INCOMPLETO` dice qué partes). No repitas lo que ya contestó.
- Si ya está armado y pide rehacerlo, preguntale qué cambió y tocá solo eso.
- Abrí con una línea: qué vas a hacer ("te hago unas 15 preguntas cortas para conocerte; podés escribir o dictar, en desorden, como te salga").

## Cómo se hace la entrevista

- Una pregunta por mensaje, corta. Podés juntar dos solo si son muy chicas.
- **Tope: unas 15 preguntas en total.** Si una respuesta ya contesta otra pregunta, salteala. Lo que no entre se completa con el uso en las primeras semanas: no hace falta saber todo hoy.
- Si dice "no sé" o "después", seguí. Si contesta todo junto en un mensaje largo, aprovechalo y saltá lo que ya dijo.
- Cada 4 o 5 respuestas, devolvele en 2 líneas lo que entendiste para que corrija.
- Si se tiene que ir, guardá lo que hay (ver "Qué escribís") con la primera línea del perfil `INCOMPLETO: faltan <partes>`, y decile que sigue escribiendo `/empezar`.

## Las partes, en orden de prioridad

Las tres primeras son las que más importan; las otras se pueden acortar.

1. **Quién es y cómo es su semana.** A qué se dedica, con quién vive, qué le gusta, cómo es una semana normal (trabajo, casa, familia, tiempo libre).
2. **Qué lleva hoy, en toda su vida.** Cada frente: trabajo y negocios, proyectos personales, algo que esté aprendiendo, la casa, viajes, eventos. Para cada uno: qué es, en qué está, quiénes participan, qué le preocupa.
3. **Qué le saca tiempo o energía.** Las 2 o 3 cosas que hace seguido y le gustaría que salieran solas o más rápido, del trabajo o de la vida. Para la que más le pesa: cómo la hace hoy, con un ejemplo real. Qué herramientas usa (WhatsApp, Gmail, Calendar, Drive, Excel, Canva, Instagram…).
4. **A dónde quiere llegar.** Metas de este año, personales y de trabajo. Qué la frena.
5. **Cómo le gusta que le hablen.** Corto o largo, una recomendación o varias opciones, qué le molesta de cómo escribe la IA. Si tiene a mano un ejemplo de un mensaje que le gustó y uno que no, mejor.
6. **Qué no quiere que hagas nunca sin preguntarle**, además de lo que ya está en las reglas de base (mensajes a otros, plata, borrar). Temas o personas con cuidado especial.

Salud, plata y temas de pareja o familia: anotá solo lo que ella cuente y quiera que quede; si dudás, preguntale "¿esto lo anoto?".

## Qué escribís al terminar

1. **`yo/perfil.md`** (sacá `PENDIENTE`/`INCOMPLETO`). Secciones: quién es, su semana, sus metas, personas importantes (nombre y quién es), herramientas, cómo le gusta que le escriban (reglas concretas y los ejemplos que dio). Cada línea con la fecha de hoy al final. Solo lo que cambia cómo la ayudás; nada de relleno. Menos de 80 líneas.
2. **`yo/reglas.md`**: lo de la parte 6, con sus palabras y la fecha, en "Cómo quiere que trabajes". Si dio algún permiso explícito ("a mi hermana le podés mandar sin preguntarme"), en "Permisos que dio".
3. **`proyectos/<nombre>/ESTADO.md`** por cada frente de la parte 2 (nombre de carpeta corto, sin tildes ni espacios): qué es, en qué está (con fecha de hoy), quiénes, lo que le preocupa y `PRÓXIMO PASO (fecha): …`. Lo que no sabés, como "Falta saber: …".
4. **Un comando propio**, para la tarea de la parte 3 que más le pesa, siguiendo `/aprende` (pasos 3 a 5: archivo en `comandos/`, línea en `comandos/LEEME.md`). Si tiene un caso real a mano, probalo con ella ahí mismo (paso 4 de `/aprende`). Las otras tareas quedan como propuesta en el PRÓXIMO PASO del proyecto que corresponda, para hacerlas con `/aprende` cuando aparezca un caso real.
5. **`decisiones.md`**: una línea "Sistema armado con /empezar" con la fecha.

No toques nada dentro de `.claude/`: es una carpeta protegida y el guardado se frena.

## Cierre (un solo mensaje, corto)

1. En 3 o 4 líneas: qué sabe el sistema de ella y qué comando propio quedó (cómo se pide).
2. Una línea: "Claude no se acuerda de una charla a la otra; se acuerda de lo que queda anotado acá. Lo voy anotando solo, y si querés asegurarte antes de irte, escribí /cerrar."
3. Si usa Chrome para sus cuentas (WhatsApp Web, mail, Instagram), lo próximo es `/perfiles` (5 minutos): ofrecé hacerlo ya.
4. Si nombró Gmail, Calendar o Drive: se conectan en la app, en el botón de conectores del cuadro de mensaje o en la configuración; la autorización con Google la toca ella. Que te avise cuando esté.
5. Te toca: UNA cosa concreta para probarlo ya, sacada de la parte 3.
