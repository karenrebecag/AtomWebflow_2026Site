# Popups de anuncio

Los popups de anuncio del sitio (webinar, lanzamiento, feature nueva) no son un componente de Webflow
ni del DS. Son un snippet HTML autocontenido, con estilos inline, que se pega al final del Footer Code
del sitio y se retira cuando caduca.

- Plantilla: [`docs/popups/template.html`](popups/template.html) (ultima instancia publicada).
- Comando: `/atom-popup crear <tema>` o `/atom-popup retirar <nombre>`.

## Por que un snippet y no un componente

- Vive pocos dias. Un componente en el Designer deja clases, estilos y una instancia que alguien
  tiene que acordarse de borrar; el snippet se quita de un solo bloque.
- Estilos inline con valores literales: no depende de `tokens.css` ni de clases del DS, asi que se ve
  igual en cualquier pagina y no puede reestilizar nada del sitio.
- El custom code de pagina rechaza `<script>` por API (HTTP 406). El Footer Code del sitio si lo
  acepta, por eso va ahi y el alcance se limita con una guarda de `location.pathname`.

## Anatomia

La estructura no se cambia, solo el contenido.

1. Imagen arriba, recortada a 16:10 desde arriba. Lo importante del arte va en la mitad superior.
2. Etiqueta pill ("Webinar en vivo", "Nuevo en Atom").
3. Titulo con una sola palabra resaltada en verde `#25d366`.
4. Subtitulo de una o dos lineas.
5. Tres bullets con marcador naranja.
6. Un solo boton negro (CTA). La imagen enlaza al mismo destino.
7. Tres datos (cifra grande + descripcion) bajo una linea.

## Que se cambia por popup

| Que | Donde en la plantilla |
|---|---|
| id del popup | `id="atom-popup-voice"`, `aria-labelledby`, el id del `<h2>` y `getElementById(...)` |
| Llave de "ya visto" | `KEY`: unica por popup, o el nuevo hereda el "ya visto" del anterior |
| Fecha de apagado | `END_AT`, en UTC (Colombia = UTC-5). Si no hay fecha de fin real, se pide una |
| Cooldown tras cerrar | `SNOOZE_MS` (hoy 2 horas) |
| Paginas donde sale | la guarda `location.pathname !== '/'` (hoy: solo home ES) |
| Imagen | `src` del `<img>`: URL del asset subido a Webflow, nunca un archivo local |
| Textos y link | etiqueta, titulo, subtitulo, bullets, boton, datos y el `href` (aparece dos veces) con UTM |
| Comentario de cabecera | que es, hasta cuando vive y la orden de borrarlo |

Convencion de UTM del CTA: `utm_source=web&utm_medium=popup&utm_campaign=<slug-del-anuncio>`.

## Comportamiento

Ya esta resuelto en la plantilla; no se reescribe.

- Sale a los 1.5 s de cargar (`DELAY_MS`). Bloquea el scroll de la pagina; si no cabe en pantalla,
  scrollea por dentro.
- Cierra con la X, clic en el velo o Escape. Tras cerrar no vuelve hasta pasado `SNOOZE_MS`.
- Clic en el CTA: abre el destino en pestana nueva, cierra el popup y no vuelve a salir.
- Pasado `END_AT` no se muestra nunca, ni forzado.
- `?popup=1` en la URL ignora el "ya visto" para probar.
- El "ya visto" vive en `localStorage`: es por navegador, no por persona.
- Velo: gris `rgba(137,137,137,0.6)` con blur de 10px; entra en .3s y sale en .15s. Respeta
  `prefers-reduced-motion`.
- Foco: entra al boton de cerrar, queda atrapado en el dialogo y vuelve a su sitio al cerrar.

## Reglas que ya costaron un bug

- El contenedor se oculta con `display:none` inline y el JS lo pasa a `flex`. El atributo `hidden`
  no sirve: un `display` inline le gana y el popup queda siempre visible.
- La imagen lleva `height:auto` junto al `aspect-ratio`. Sin eso, el atributo `height` la deja a 800px.
- Todo `<script>` lleva `data-cfasync="false"`: el zone corre Rocket Loader y lo difiere.
- `set_site_freeform_code` reemplaza el bloque entero. Siempre: leer el footer actual, anadir o quitar
  solo el bloque del popup y mandar todo junto. Mandar solo el snippet borra GTM, WhatsApp y los
  inits del DS.
- Una llamada de `data_scripts_tool` no puede llevar la accion de publicar: publicar es
  `data_sites_tool`, en una llamada aparte.
- Cambiar `SNOOZE_MS` no afecta a quien ya cerro el popup: su navegador guarda la fecha calculada con
  el valor anterior.
- Sin guarda de `pathname`, un popup en espanol sale tambien en las paginas PT/EN y en las landings
  de pauta.

## Crear

1. Reunir: textos, link con UTM, imagen, fecha de fin y en que paginas sale.
2. Copiar la plantilla a una carpeta de trabajo fuera del repo y cambiar lo de la tabla.
3. Probar en local (`python3 -m http.server`) con `?popup=1`: desktop y movil; cerrar con X, velo y
   Escape; clic en el CTA; y que no reaparece al recargar sin `?popup=1`.
4. Aprobacion visual de Karen sobre la version local.
5. Subir la imagen a los assets de Webflow (`create_asset` + POST multipart a S3) y poner su
   `hostedUrl` en el `src`.
6. Leer el Footer Code del sitio, anadir el snippet al final y guardar.
7. Publicar solo a staging (`publishToWebflowSubdomain: true`, sin `customDomains`) y revisar en
   `https://atomchat-staging.webflow.io/?popup=1`.
8. Produccion solo con OK explicito de Karen: misma llamada con los ids de los dos dominios.
9. Crear un recordatorio para el dia siguiente a `END_AT`: retirar el bloque.
10. Guardar la nueva instancia como `docs/popups/template.html` y anotarla en el historial.

## Retirar

1. Leer el Footer Code del sitio y quitar el bloque completo, del comentario de cabecera al
   `</script>` final.
2. Guardar y publicar a staging y produccion.
3. Verificar que el id del popup ya no esta en el HTML de staging.
4. La imagen queda en assets. Borrarla es manual y solo si Karen lo pide.
5. Anotar la fecha de retiro en el historial.

## Publicar: lo que hay que saber

- La publicacion es de sitio completo: saca tambien cualquier cambio pendiente del Designer.
- Es asincrona. `publish_site` devuelve un task id; se confirma con `get_site`, cuando `lastPublished`
  de cada dominio cambia. Puede tardar varios minutos.
- Limite: una publicacion por sitio por minuto.
- Cloudflare bloquea `curl` contra atomchat.io (403). El HTML servido solo se puede comprobar por
  script en staging; produccion se revisa en el navegador.

## Historial

| Popup | id | Alcance | Activo | Retirado |
|---|---|---|---|---|
| Webinar voz ("Llamadas con IA por WhatsApp") | `atom-popup-voice` | home ES | 2026-12-07 a 2026-12-09 11:40 COL | 2026-12-09 |

Asset del webinar voz: `popup-webinar-voz-2026-12.avif` (sigue en los assets del sitio).
