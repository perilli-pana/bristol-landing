# Bristol — landing

**Online: https://perilli-pana.github.io/bristol-landing/**

Landing de una sola página con la lata girando al scrollear.
Todo vive en `index.html` (HTML + CSS + JS en un solo archivo) más la carpeta `assets/`.

Para publicar cambios: `git add -A && git commit -m "..." && git push` — GitHub Pages
lo actualiza solo en un par de minutos.

## Verla

Desde esta carpeta:

```bash
python3 -m http.server 8777
```

y abrir http://localhost:8777

(Tiene que ser por servidor, no abriendo el archivo con doble clic: el logo y los
íconos se cargan con `fetch` y el navegador los bloquea en `file://`.)

## Lo que hay que completar

Arriba de todo del `<script>`, en el bloque **CONFIG**:

```js
const LINKS = {
  instagram: 'https://instagram.com/cervezabristol',
  facebook:  'https://facebook.com/cervezabristol',
  whatsapp:  'https://wa.me/5492235555555'   // <-- poner el número real
};
```

Los tres son provisorios. El de WhatsApp **sí o sí** hay que cambiarlo por el número
real (formato `wa.me/54911...`, sin espacios ni signos).

## Cómo está hecho el hero

El render de la lata girando se partió en 128 fotogramas. El scroll no reproduce un
video: va pasando fotograma por fotograma, como pasar las hojas de un flipbook con el
dedo. Por eso podés ir y volver y la lata gira para los dos lados.

- `assets/seq/d/` → fotogramas para pantalla horizontal (compu)
- `assets/seq/m/` → los mismos, recortados en vertical para celular

La pale ale y la IPA son PNG sueltos encima; se desenfocan y se van mientras la lager
se acerca.

Los fotogramas salieron del render original con el fondo corregido al gris de marca
(#D9DAD4), así que la lata del video y las latas planas tienen el mismo tono.

## Si algún día renderizás el giro de la pale ale y la IPA

Con eso se pueden hacer girar las tres. Pasame los videos y lo enchufo: la estructura
ya está preparada para tener más de una secuencia.

## Perillas para tocar

En el `:root` del CSS:

- `--hero-vh: 560` → cuánto scroll dura el giro (más alto = gira más lento)

En el JS:

- `START_SCALE` → qué tan chiquitas arrancan las latas
- `ZOOM_END` → en qué punto del scroll la lata termina de llenar la pantalla
- `GAP_X` → separación entre la lager y las de los costados

## Colores oficiales

- Gris de marca: `#D9DAD4`
- Azul marino: `#052F45`
