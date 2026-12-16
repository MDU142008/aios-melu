---
name: perfiles
description: Registra los perfiles de Chrome de Melu (qué cuenta tiene cada uno, si tiene la extensión de Claude y su deviceId) en yo/chrome-perfiles.md, para que Claude use siempre el perfil correcto sin preguntarle. Usar la primera vez, cuando agrega un perfil, o cuando Claude se equivocó de perfil o de cuenta. Triggers - /perfiles, "registrá mis perfiles de Chrome", "agregué un perfil", "te equivocaste de cuenta", "no encuentra mi Chrome".
---

# /perfiles: el mapa de sus perfiles de Chrome

Para qué existe: Chrome puede tener varios perfiles (personal, trabajo), cada uno con sus cuentas abiertas. Sin un mapa, Claude entra por el perfil equivocado, ve "iniciá sesión" o la cuenta que no es, y termina pidiéndole cosas a ella. Con el mapa, elige solo.

Ella no hace nada técnico: vos medís, abrís y anotás. Solo le preguntás para qué usa cada perfil y, si hace falta, que inicie sesión en la extensión.

## 0. ¿Están las herramientas de Chrome?

Si en esta charla no tenés herramientas de Claude in Chrome (`list_connected_browsers`, `select_browser`, `navigate`…), el mapa se arma igual hasta el paso 2 (sin deviceId). Para que Claude maneje su Chrome hacen falta dos cosas, y las dos son de ella porque usan su cuenta:

1. La extensión "Claude" instalada en Chrome (Chrome Web Store) con la sesión iniciada con su misma cuenta de Claude. Abrile vos la página de la extensión en su perfil principal.
2. En la app de Claude: Configuración → Conectores → "Claude in Chrome" activado. Viene apagado y puede haber que prenderlo en cada charla desde el menú de conectores del cuadro de mensaje.

Decíselo en dos líneas, esperá su "listo" y seguí. Si los nombres de los menús cambiaron, guiala con lo que ella vea en pantalla.

## 1. Medir qué perfiles hay (sin preguntarle)

Windows (PowerShell):

```powershell
$ud = "$env:LOCALAPPDATA\Google\Chrome\User Data"
$ls = Get-Content "$ud\Local State" -Raw -Encoding UTF8 | ConvertFrom-Json
$ls.profile.info_cache.PSObject.Properties | % { "$($_.Name) | $($_.Value.name) | $($_.Value.user_name)" }
Get-ChildItem $ud -Directory | ? { Test-Path "$($_.FullName)\Extensions\fcoeoabgfenejglbffodgkkbkcdhcgfn" } | % Name
(Get-Command chrome.exe -ErrorAction SilentlyContinue).Source; Get-ChildItem "$env:ProgramFiles\Google\Chrome\Application\chrome.exe","${env:ProgramFiles(x86)}\Google\Chrome\Application\chrome.exe","$env:LOCALAPPDATA\Google\Chrome\Application\chrome.exe" -ErrorAction SilentlyContinue | % FullName
```

Mac: lo mismo leyendo `~/Library/Application Support/Google/Chrome/Local State` (es JSON; con `python3` o `plutil`) y buscando la carpeta `Extensions/fcoeoabgfenejglbffodgkkbkcdhcgfn` dentro de cada perfil.

La primera lista da carpeta, nombre y cuenta de Google de cada perfil; la segunda, en cuáles está instalada la extensión de Claude; la tercera, dónde está `chrome.exe` en su compu (anotá esa ruta en la tabla: es la que se usa para abrir perfiles).

## 2. Preguntarle para qué usa cada uno

Mostrale la lista en palabras simples ("Perfil 'Trabajo', con la cuenta …@gmail.com") y preguntale, en una sola pregunta con la lista entera, para qué usa cada uno: qué sitios y cuentas tiene abiertas ahí (WhatsApp Web, el mail del trabajo, Instagram, el banco, Canva…). Si tiene un solo perfil, igual se registra.

Si en un perfil que usa para algo importante no está la extensión, abrí vos la página de la extensión en ese perfil y decile que toque "Agregar a Chrome" e inicie sesión.

## 3. Sacar el deviceId de cada perfil con extensión

El deviceId es el código fijo con el que la extensión identifica a cada perfil; no cambia al cerrar y reabrir Chrome. Los nombres que muestra (`Browser 1`, el nombre de la compu) no sirven para distinguirlos.

Para cada perfil con la extensión, de a uno:

1. `list_connected_browsers` y anotá los deviceId que ya hay.
2. Abrí el perfil (regla 2 de Chrome en `CLAUDE.md`, con la ruta de `chrome.exe` medida), esperá ~12 s y volvé a listar. El deviceId nuevo es el de ese perfil.
3. Si ya estaban todos abiertos y no podés distinguirlos así: en cada navegador conectado abrí `https://myaccount.google.com` y mirá qué cuenta aparece.
4. Si un perfil no aparece después de abrirlo dos veces, la extensión no tiene sesión iniciada: pedile, una sola vez, que toque el ícono de Claude en esa ventana e inicie sesión, y que te diga "conectado".

## 4. Escribir la tabla

Reescribí `yo/chrome-perfiles.md` (sacá `PENDIENTE`): arriba la fecha de hoy y la ruta de `chrome.exe`; la tabla con una fila por perfil (carpeta, nombre, cuenta, si tiene la extensión, deviceId, para qué lo usa); y debajo, una línea por cada sitio importante con su perfil ("WhatsApp Web: Profile 1"). Corta: se carga en cada charla.

Cerrá diciéndole en una línea qué perfiles quedaron listos y si alguno necesita algo de ella.
