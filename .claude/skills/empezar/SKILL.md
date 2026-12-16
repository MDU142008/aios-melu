---
name: empezar
description: Entrevista de arranque que arma el sistema a la medida de Melu, para toda su vida (trabajo, proyectos personales, aprendizaje, metas, casa, plata), no solo un negocio. Escribe su perfil, sus proyectos, cómo le gusta que le escriban y sus primeros comandos propios para lo que hace seguido. Usar la primera vez (cuando yo/perfil.md dice PENDIENTE) o cuando pide rehacerlo. Triggers - /empezar, "armá mi sistema", "empecemos", "configurate", "rehacé mi perfil".
---

# /empezar: armar el sistema para Melu

Objetivo: que al terminar, el sistema la conozca entera (no solo su trabajo) y tenga lo necesario para ayudarla desde el día uno. Ella no escribe nada técnico ni toca archivos: vos preguntás, ella contesta, vos escribís.

## Cómo se hace la entrevista

- Una pregunta por vez (o dos muy chicas juntas). Corta, directa, sin explicaciones largas.
- Puede contestar como quiera: escrito, dictado, en desorden. Si dice "no sé" o "después", seguí.
- Cada 3 o 4 respuestas, devolvele en 2 líneas lo que entendiste para que corrija.
- Duración objetivo: 20 minutos. Si se cansa, guardá lo que hay y decile que sigue con `/empezar` cuando quiera.

## Las 6 partes

1. **Quién es.** Edad aproximada, dónde vive, con quién, a qué se dedica, qué le gusta, qué es importante para ella. Cómo es una semana normal (trabajo, casa, ejercicio, familia, tiempo libre).
2. **Qué lleva hoy, en toda su vida.** Cada frente: trabajo y negocios, proyectos personales, algo que esté aprendiendo, la casa, la plata, salud, viajes, eventos. Para cada uno: qué es en una línea, en qué está, quiénes participan, qué le preocupa.
3. **A dónde quiere llegar.** Metas de este año y de más largo plazo, en lo personal y en lo laboral. Qué la frena hoy.
4. **Qué le saca tiempo o energía.** Las 3 a 5 cosas que hace seguido y le gustaría que se hicieran solas o más rápido, del trabajo o de la vida (un presupuesto, contestar consultas, armar la semana, las compras, ordenar gastos, resumir audios). Para cada una: cómo la hace hoy, con un ejemplo real si lo tiene. Qué herramientas usa (WhatsApp, Gmail, Drive, Calendar, Canva, Instagram, el banco…).
5. **Cómo le gusta que le hablen.** Largo o corto, si quiere opciones o una recomendación directa, qué le molesta de cómo le escribe la IA. Pedile un ejemplo de un mensaje que le haya gustado y uno que no.
6. **Qué no se toca.** Lo que nunca querés que haga sin preguntar (además de lo básico: mandar mensajes, gastar plata, borrar), y temas o personas con cuidado especial.

## Qué escribís al terminar

1. `yo/perfil.md` completo (sacá la palabra `PENDIENTE`). Secciones: quién es, su semana, sus metas, personas importantes, herramientas, cómo le gusta que le escriban, qué no se toca. Solo lo que cambia cómo la ayudás; nada de relleno. Se carga en cada charla, así que corto (menos de 80 líneas).
2. `proyectos/<nombre>/ESTADO.md` por cada frente de la parte 2: qué es, en qué está (con fecha de hoy), quiénes, próximo paso.
3. Cómo le gusta que le escriban (parte 5) va en `yo/perfil.md`, sección "Cómo le gusta que le escriban": reglas concretas y un ejemplo bueno y uno malo sacados de lo que ella dijo. No toques nada dentro de `.claude/`: es una carpeta protegida y el guardado se frena.
4. Un comando propio en `comandos/<nombre>.md` para cada una de las 2 o 3 tareas de la parte 4 que más tiempo le sacan, con el procedimiento que ella describió, siguiendo los pasos 3 y 5 de `/aprende` (el archivo y su línea en `CLAUDE.md`). Nombres cortos en castellano que ella recuerde (`presupuesto`, `semana`…). Lo que falte saber para que el comando ande (una lista de precios, un ejemplo real) anotalo adentro como "Falta:" y pedíselo en el cierre.
5. Una entrada en `decisiones.md`: "Sistema armado con /empezar", fecha y lo principal.

## Cierre

1. Mostrale en 4 o 5 líneas qué quedó armado: qué sabe el sistema de ella y qué comandos nuevos tiene.
2. Si usa Chrome para sus cuentas, decile que lo próximo es `/perfiles` (5 minutos, para que Claude entre a sus cuentas por el perfil correcto) y ofrecé hacerlo ya.
3. Si nombró Gmail, Calendar o Drive, decile en una línea que se conectan desde la app (Configuración → Conectores), que es con su cuenta así que lo hace ella, y que te avise cuando esté.
4. Proponele UNA primera tarea real para probarlo, sacada de la parte 4.
