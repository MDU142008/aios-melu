---
name: perfiles
description: Registra los perfiles de Chrome de Melu (qué cuenta tiene cada uno, si tiene la extensión de Claude y su deviceId) en yo/chrome-perfiles.md, para que Claude use siempre el perfil correcto sin preguntarle. Usar la primera vez, cuando agrega un perfil, o cuando Claude se equivocó de perfil o de cuenta. Triggers - /perfiles, "registrá mis perfiles de Chrome", "agregué un perfil", "te equivocaste de cuenta", "no encuentra mi Chrome", "conectá mi Chrome".
---

# /perfiles: el mapa de sus perfiles de Chrome

Para qué existe: Chrome puede tener varios perfiles (personal, trabajo), cada uno con sus cuentas abiertas. Sin un mapa, Claude entra por el perfil equivocado, ve "iniciá sesión" o la cuenta que no es, y termina pidiéndole cosas a ella. Con el mapa, elige solo.

Ella no hace nada técnico: vos medís, abrís y anotás. Solo le preguntás para qué usa cada perfil y, si hace falta, que instale la extensión o inicie sesión en ella.

## 1. Medir qué perfiles hay (sin preguntarle)

Fijate primero si estás en Windows o en Mac.

**Windows** (PowerShell), de a un comando por vez:

```powershell
Get-Content "$env:LOCALAPPDATA\Google\Chrome\User Data\Local State" -Raw -Encoding UTF8 | ConvertFrom-Json | Select-Object -ExpandProperty profile | Select-Object -ExpandProperty info_cache | ConvertTo-Json -Depth 2
Get-ChildItem "$env:LOCALAPPDATA\Google\Chrome\User Data\*\Extensions\fcoeoabgfenejglbffodgkkbkcdhcgfn" -Directory
Get-ChildItem "$env:ProgramFiles\Google\Chrome\Application\chrome.exe","${env:ProgramFiles(x86)}\Google\Chrome\Application\chrome.exe","$env:LOCALAPPDATA\Google\Chrome\Application\chrome.exe" -ErrorAction SilentlyContinue
```

Del primero, para cada perfil, tomá la carpeta (la clave: `Default`, `Profile 1`…), `name` y `user_name` (la cuenta de Google). Si `ConvertFrom-Json` falla, buscá en el texto con `Select-String '"user_name":"[^"]*"'`. El segundo dice en qué perfiles está la extensión de Claude. El tercero, dónde está `chrome.exe` (anotá esa ruta: es la que se usa para abrir perfiles).

**Mac** (sin Python, que puede no estar):

```bash
plutil -extract profile.info_cache json -o - "$HOME/Library/Application Support/Google/Chrome/Local State"
ls -d "$HOME/Library/Application Support/Google/Chrome/"*/Extensions/fcoeoabgfenejglbffodgkkbkcdhcgfn
```

Si no existe la carpeta de Chrome, no tiene Chrome instalado: decíselo y frená acá.

## 2. Preguntarle para qué usa cada uno

Mostrale la lista en palabras simples ("Perfil 'Trabajo', con la cuenta …@gmail.com") y preguntale, en una sola pregunta, para qué usa cada uno: qué cuentas tiene abiertas ahí (WhatsApp Web, el mail del trabajo, Instagram, el banco, Canva…). Si tiene un solo perfil, igual se registra.

## 3. Que la extensión esté y conectada

Para que Claude maneje su Chrome hacen falta dos cosas, las dos con su cuenta, así que las toca ella:

1. **La extensión "Claude"** en cada perfil que use para algo importante, con la sesión iniciada con su misma cuenta de Claude. Si falta en un perfil, abrí vos ese perfil (regla 2 de Chrome en `CLAUDE.md`) en `https://chromewebstore.google.com/search/Claude%20in%20Chrome` y decile: "en la ventana que te abrí, tocá 'Agregar a Chrome' en la extensión de Claude (de Anthropic) e iniciá sesión; después decime 'listo'".
2. **El conector en la app**: si en esta charla no tenés herramientas de Chrome (`list_connected_browsers`…), decile que en el cuadro de mensaje toque el botón de conectores (el `+` o el ícono de enchufe) y prenda "Claude in Chrome", y que abra una charla nueva con `/perfiles` para terminar. Si no lo encuentra, guiala con lo que ella ve en pantalla. Antes de cortar, guardá en la tabla lo que ya mediste.

## 4. Sacar el deviceId de cada perfil con extensión

El deviceId es el código fijo con el que la extensión identifica a cada perfil; no cambia al cerrar y reabrir Chrome. Los nombres que muestra (`Browser 1`, el nombre de la compu) no sirven para distinguirlos.

Para cada perfil con la extensión, de a uno:

1. `list_connected_browsers` y anotá los deviceId que ya hay.
2. Abrí el perfil (regla 2 de Chrome en `CLAUDE.md`, con la ruta de `chrome.exe` medida), esperá unos 12 segundos y volvé a listar. El deviceId nuevo es el de ese perfil.
3. Si ya estaban todos abiertos y no podés distinguirlos así: en cada navegador conectado abrí `https://myaccount.google.com` y mirá qué cuenta aparece.
4. Si un perfil no aparece después de abrirlo dos veces, la extensión no tiene sesión iniciada: pedile, una sola vez, que toque el ícono de Claude en esa ventana e inicie sesión, y que te diga "conectado".

## 5. Escribir la tabla

Reescribí `yo/chrome-perfiles.md` (sacá `PENDIENTE`), corto porque se carga en cada charla:

```
# Perfiles de Chrome de Melu
Medido: AAAA-MM-DD · chrome.exe: <ruta> (o "Mac")

| Carpeta | Nombre | Cuenta | Extensión | deviceId | Para qué |
|---|---|---|---|---|---|

Dónde está cada cuenta: WhatsApp Web → <Carpeta> · Gmail de trabajo → <Carpeta> · …
```

Cerrá diciéndole en una línea qué perfiles quedaron listos y si alguno necesita algo de ella.
