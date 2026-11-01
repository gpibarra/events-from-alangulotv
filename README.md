# Eventos de AlAnguloTV

Plugin de [Kino](https://kinotvapp.github.io/kino-plugins/) con la agenda de <https://alangulotv.st/> como canales en vivo (`kino-plugin.json` y `plugin.js` en la raíz), más una CLI de Node para scrapear los links y extraer los m3u8 (`cli/`).

## CLI (`cli/`)

Scraper con Node.js (fetch nativo + cheerio). Por defecto extrae los links `<a href="/eventos.html...">` de <https://alangulotv.st/> (incluido el iframe de la agenda).

## Uso

```bash
npm install
npm run schedule                 # alangulotv.st, prefijo /eventos.html
npm run schedule -- <url> <prefijo>   # URL y prefijo de href personalizados
```

El resultado se guarda en `output/links.json`.

```bash
npm run streams                  # abre cada embed en Chrome (sin ventana; SHOW_WINDOW=1 la muestra) y guarda los m3u8 en output/streams.json
npm run open                     # lista los streams
npm run open -- <número>         # abre uno en VLC con sus headers
npm run hosts                    # compara los dominios de output/streams.json con los del plugin
npm run all                      # schedule + streams + hosts
```

`npm run hosts` revisa tres cosas: que cada servidor de la agenda (embed) tenga métodos en `EXTRACTORS` y esté en `hosts` (si no, es un error y termina con código 1); que el reproductor (el iframe que pide el m3u8) esté en `hosts`, porque si no Kino le pregunta a la persona si lo permite. Los servidores de video solo se listan: no se declaran a propósito. Ojo: que Chrome encuentre un m3u8 no significa que el canal esté transmitiendo, porque la captura toma la petición aunque responda 404.

## Plugin de Kino

```bash
node sdk/validate.mjs .          # valida el manifiesto como lo hace Kino
node sdk/run.mjs . home          # ejecuta home() contra la agenda real
node --test test/plugin.test.mjs
```

**Estructura:** Inicio muestra una sola fila «Todos los eventos»; En vivo tiene la categoría «Todos» y una por competición (texto antes de los «:»). Cada evento es un canal con sus señales (las opciones de la agenda). Los eventos con señal van primero. **Orden:** primero los eventos que no han terminado (inicio + `duracion` horas, 3 por defecto; los terminados van al final), luego las etiquetas del ajuste `orden` (p. ej. `AR,LIB,SUD`; el resto, en el orden de la agenda), luego la hora. El botón «Ver mapa de competiciones» muestra la etiqueta de cada competición de hoy y «Ver todas las etiquetas» las 39 que conoce el sitio (con el nombre de su imagen). Cada evento lleva como miniatura (`poster` en Inicio, `logo` en En vivo) la imagen que el CSS de la agenda asigna a su etiqueta. Kino guarda las listas 6 h (Inicio) y 1 h (En vivo), así que «terminado» se recalcula cuando Kino las vuelve a pedir. **Zona horaria:** ajuste `tz` (por defecto UTC−3); la agenda viene en UTC+1. **Actualizar:** el botón «Actualizar eventos ahora» lee la agenda y vacía el ajuste `forzar`, lo que hace que Kino olvide las filas de Inicio guardadas.

### Señales y servidores

Al abrir un evento, el plugin prueba sus señales **en el orden de la agenda** y reproduce la primera que funciona. Las demás se devuelven como copias, pero Kino ignora las copias en los canales en vivo: no hay menú «Servidor» para elegirlas a mano, y si una señal falla el plugin pasa solo a la siguiente.

Cada dominio de embed tiene en `EXTRACTORS` (`plugin.js`) una **lista de métodos** que se prueban en orden:

| Embed | Métodos | Cómo |
|---|---|---|
| `spf24live.st` | `decrypt` | Lee con `kino.fetch` el iframe del reproductor (`missflight.net`, ahora `tossequip.net`; Referer `spf24live.st`, User-Agent de Chrome) y descifra el m3u8 de `window._econfig`. El navegador oculto no sirve: el reproductor rechaza el User-Agent del WebView de Android (`; wv`). |
| `streamx99.com` | `direct`, `browser` | Desde noviembre de 2026 reparte por ruta, con el mismo iframe ofuscado que latamzy: `global1.php?stream=…` va al reproductor de `streamtp99a.sbs` y `global2.php?stream=…` al de `la18hd.su`. Las páginas `/drm/…` reproducen un DASH cifrado (Bitmovin) que Kino no puede reproducir: se saltan sin abrir el navegador. |
| `vivolatam1.com` | `decrypt` | Desde octubre de 2026 reemplaza a `spf24live.st`: la misma página y el mismo reproductor, con el iframe en `traitaunt.net`. El Referer del iframe es el dominio de la página. |
| `latamzy.com` | `direct`, `browser` | `direct`: el reproductor `streamtp99a.sbs/global1.php?stream=…` trae el m3u8 en texto plano (`playbackURL`). |
| `sudamericafy.com` | `direct`, `browser` | `direct`: el reproductor `la18hd.su/vivo/canales.php?stream=…`, que solo responde a una carga que parece un iframe (`Sec-Fetch-Dest: iframe`); desde octubre de 2026 trae el m3u8 en `window.CDNPEER = {"src": …}`. |
| `streamtp99a.sbs` | `direct`, `browser` | Desde octubre de 2026 la agenda enlaza el reproductor directamente: el embed ya es el reproductor. |
| `la18hd.su` | `direct`, `browser` | Igual que el anterior. Algunos proveedores (por ejemplo, en Argentina) bloquean su DNS: si no resuelve, la señal falla y se prueba la siguiente; con DNS privado (1.1.1.1) funciona. |

El método `browser` usa `kino.browser.capture`: abre el embed en el WebView oculto y toma la petición `.m3u8`.

Si `direct` no logra conectarse con un servidor cuyo embed ya es el reproductor (`streamtp99a.sbs`, `la18hd.su`), no se prueba `browser`, que esperaría al mismo host otros 15 s: se pasa a la siguiente señal.

Todos los métodos, también `browser`, **piden el m3u8 antes de devolverlo**: los reproductores entregan la URL aunque el canal esté fuera del aire (antes de un partido, por ejemplo), el navegador la «captura» aunque no responda, y Kino reintentaría ese m3u8 sin pasar a otra señal. Si responde un error, no contesta en 8 s o no es una lista HLS, la señal se descarta (sin probar otro método de ese servidor, que vería el mismo canal apagado) y se prueba la siguiente. Los servidores de video (`*.fubo18.com`, `*.domhsd.com`…) cambian seguido, así que no están en `hosts`: reproducirlos no lo necesita (`"streamHosts": "any"`), y para la comprobación Kino le pregunta a la persona si permite cada uno (hasta 3 preguntas por llamada). Si no lo permite, el m3u8 se devuelve sin comprobar.

latamzy y sudamericafy arman el iframe con un script ofuscado, así que el dominio del reproductor está escrito en el plugin. Si cambia, `direct` falla y queda `browser`.

**Un dominio no declarado** que pide `kino.fetch` (un reproductor que cambió, como el iframe de spf24live, que pasó de `missflight.net` a `tossequip.net`) no rompe nada: Kino le pregunta a la persona si lo permite. El kit de Node no simula esa pregunta y responde `host_not_allowed`.

**Un servidor nuevo** (un dominio de embed que no está en `EXTRACTORS`) no se puede abrir: el plugin no sabe cómo sacar su m3u8, y `kino.browser.capture` solo arranca en los `hosts` del manifiesto. El plugin descarta esa señal sin intentarla, escribe `unsupported server: <dominio>` en el log y prueba la siguiente. Si todas las señales del evento son de servidores desconocidos, la persona ve «Este evento usa un servidor que el plugin todavía no conoce. Avisa al autor y comparte el registro del modo debug.» (con el «Modo debug» del plugin activado, Kino guarda ese registro y permite compartirlo). Para sumarlo hay que agregar sus métodos en `EXTRACTORS` y su host en `hosts` (un test exige que coincidan), subir la versión y aprobar la actualización en Kino (Ajustes ▸ Plugins), porque Kino no instala solo una versión que amplía `hosts`.

`kino.browser.capture` solo funciona dentro de la app; el kit de Node lo simula en los tests.

### Idioma del código y textos

El código (variables, funciones, archivos y comentarios), el log (`kino.log`), los mensajes de error técnicos de `kino.error` y la salida de la CLI están en inglés. Lo que ve la persona en Kino sale del catálogo `MESSAGES` de `plugin.js`, con su versión en castellano (`es`) y en inglés (`en`): `t("clave", { parámetros })` elige según `kino.lang` y reemplaza los `{nombre}` del texto. Para cambiar un texto o sumar un idioma se toca solo ese catálogo.

Quedan en castellano, a propósito: las claves de ajustes (`tz`, `orden`, `duracion`, `forzar`, `mapa`, `etiquetas`, `actualizar`), porque cambiarlas borraría lo que cada persona configuró; los ids y refs que Kino ya guardó (`todos`, `evt:`, `ev:`); los meses de la cabecera de la agenda, que son los del sitio; y las etiquetas y ayudas de `kino-plugin.json`, que Kino lee del manifiesto.

## Licencia

Apache 2.0 (ver `LICENSE` y `NOTICE`).
