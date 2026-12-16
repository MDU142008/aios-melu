---
name: actualizar
description: Baja la versión más nueva del sistema desde GitHub y reemplaza solo los archivos de base (instrucciones y comandos de base), sin tocar nada de lo de Melu (perfil, reglas, proyectos, comandos propios, decisiones). Triggers - /actualizar, "actualizate", "hay versión nueva", "Manuel mejoró el sistema".
---

# /actualizar: traer la versión nueva sin perder nada

Para qué existe: el sistema se mejora en `https://github.com/MDU142008/aios-melu`. Esto baja esa versión y reemplaza solo la base. Lo de ella nunca se toca.

**Base (se reemplaza):** `CLAUDE.md`, `README.md`, `.gitignore`, `.claude/settings.json`, `.claude/output-styles/`, y las carpetas de `.claude/skills/` que vienen en el ZIP.
**Lo de ella (nunca se toca):** `yo/`, `proyectos/`, `comandos/`, `decisiones.md`, `archivo/`, y cualquier otro archivo que no esté en la lista de base.

1. Avisale en una línea: "bajo la versión nueva; lo tuyo no se toca. Te pueden aparecer carteles pidiendo permiso para guardar en la carpeta de configuración: tocá Permitir".
2. Bajá y descomprimí en una carpeta temporal (no en la carpeta de ella):
   - Windows: `Invoke-WebRequest https://github.com/MDU142008/aios-melu/archive/refs/heads/main.zip -OutFile "$env:TEMP\aios-melu.zip"` y `Expand-Archive "$env:TEMP\aios-melu.zip" "$env:TEMP\aios-melu-nuevo" -Force`.
   - Mac: `curl -sL -o /tmp/aios-melu.zip https://github.com/MDU142008/aios-melu/archive/refs/heads/main.zip && rm -rf /tmp/aios-melu-nuevo && unzip -q /tmp/aios-melu.zip -d /tmp/aios-melu-nuevo`.
   La versión nueva queda en `aios-melu-main/` adentro de esa carpeta temporal.
3. Antes de copiar, guardá una copia de la base actual en `archivo/base-AAAA-MM-DD/` (los mismos archivos de la lista de base), para poder volver atrás.
4. Copiá solo los archivos de base desde la versión nueva a la carpeta de ella, pisando los viejos (Windows: `Copy-Item -Recurse -Force`; Mac: `cp -R`).
5. Si en la versión nueva hay un archivo de `yo/` o `comandos/LEEME.md` que en la carpeta de ella no existe, copialo (es una plantilla nueva). Si ya existe, no lo toques.
6. Leé el `CLAUDE.md` nuevo. Si pide algo que lo de ella no tiene (una sección nueva en el perfil, un archivo nuevo en `yo/`), adaptalo sin perder nada.
7. Agregá en `decisiones.md`: `- AAAA-MM-DD · /actualizar` y qué cambió, en una línea.

Si algún paso falla (sin internet, sin permiso), no dejes la base a medias: devolvé la copia del paso 3 y decile qué pasó.

Respuesta: qué hay de nuevo, en 2 o 3 líneas simples, y "abrí una charla nueva para que tome los cambios".
