# ITCOM: sitio web

Landing de ITCOM, agencia de comunicación: manejo de redes, comunidad y dirección creativa.

Publicada en https://maximogibaut.github.io/itcom/

Es un solo `index.html` (HTML, CSS y JS sin librerías) con las imágenes en `assets/`. Lo único externo son las fuentes de Google Fonts (Montserrat e Inter).

## Secciones
Inicio · Marcas · Servicio · Comunidad (demo de comentarios) · Trabajos (piezas de ejemplo) · Resultados · Quién está detrás · Contacto (abre WhatsApp).

## Dónde cambiar cosas
Arriba de todo en el `<script>` hay arrays con los textos que rotan:
`WORDS` (título), `TICK` (datos del inicio), `DECK` (mazo del inicio), `WORKS` (carrusel de trabajos), `BIG`, `BARS`, `THUMBS` (resultados) y `CONV` (conversaciones de ejemplo).

Para sumar un trabajo: poné la imagen en `assets/work/` (en .webp) y agregá una línea en `WORKS`.

Contacto: WhatsApp `5491172535215` (constante `WA`) · maximo.gibaut@gmail.com
