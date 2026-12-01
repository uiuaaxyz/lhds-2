# La Hermana de Shakespeare (versión para la materia de Diseño)

Página sencilla de una sola hoja, hecha solo con HTML y CSS (sin JavaScript).
Para verla, abre `index.html` en el navegador. Se publica con GitHub Pages desde la rama `main`.

## Secciones
Quiénes somos, Próximo evento, Galería, Video, Nuestra historia y Comentarios personales.

## Cómo agregar las fotos de la clase
1. Sube tus fotos a la carpeta `img/clase/` (por ejemplo `foto-1.jpg`, `foto-2.jpg`...).
2. En `index.html`, en la sección Galería, cambia `img/clase/pendiente.svg` por el nombre de tu foto.
3. Cambia el texto de `alt` y de `figcaption`.

## Cómo agregar el video de la clase
Sube el video a YouTube, ve a Compartir > Insertar, copia el link que sale en `src="..."` y ponlo en lugar de `PEGA_AQUI_EL_LINK` en la sección Video de `index.html`. Luego quita el comentario del `<iframe>` y borra el div "pendiente".

## Archivos
- `index.html`: toda la página
- `css/estilos.css`: estilos
- `img/`: logos, fotos del archivo del colectivo y fotos de la clase
- `docs/kit-de-prensa-lhds.pdf`: kit de prensa
