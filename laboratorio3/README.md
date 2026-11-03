# Laboratorio 3 · Expedición Pixel: galería multimedia

## Captura objetivo

![Galería](img/laboratorio3.png)

## Reto

Reconstruye una página de expedición con **figuras, imágenes alternativas, audio y vídeo nativos del navegador**, a partir de la captura. La actividad se centra en representar recursos correctamente, no en maquetar con CSS.

## Recursos proporcionados

```text
img/aurora.png
img/desierto.png
img/oceano.png
img/oceano-movil.png
audio-demo.wav
video-demo.mp4
```

Los archivos son ficticios y sirven para practicar las rutas de recursos multimedia.

## Extras

Importa la siguiente hoja de estilos para conseguir un aspecto como el de la imagen

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/water.css@2/out/water.css">
```

## Requisitos

- Documento HTML completo con título y metadatos.
- Dos figuras con `figure`, `img` y `figcaption`.
- Textos alternativos `alt` descriptivos y apropiados.
- Atributos `src`, `width` y `loading` en imágenes donde corresponda.
- Un `picture` con `source` y una imagen de reserva `img`; prueba el atributo `media` y `srcset`.
- Un reproductor `audio` con `controls` y un `source` con tipo MIME.
- Un reproductor `video` con `controls`, `poster`, dimensiones y `source`.
- Un mensaje alternativo dentro de los reproductores para navegadores incompatibles.
- Títulos, párrafos y separación temática coherentes con la captura.


## Etiquetas utilizadas

| Categoría | Etiquetas |
| --- | --- |
| Estructura básica | `html`, `head`, `meta`, `title`, `link`, `body` |
| Estructura semántica | `header`, `main`, `footer` |
| Encabezados | `h1`, `h2` |
| Texto y contenido | `p`, `small`, `code` |
| Multimedia e imágenes | `img`, `picture`, `source`, `figure`, `figcaption` |
| Multimedia de audio y vídeo | `audio`, `video`, `source` |
| Separación y formato | `hr` |
