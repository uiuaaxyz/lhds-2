# La Hermana de Shakespeare (versión para la materia de Diseño)

Página sencilla de una sola hoja, hecha solo con HTML y CSS (sin JavaScript).
Para verla, abre `index.html` en el navegador. Se publica con GitHub Pages desde la rama `main`.

## Secciones
Quiénes somos, Próximo evento, Galería, Videos, Nuestra historia y Comentarios personales.

## Cómo agregar las fotos de la clase
1. Sube tus fotos a la carpeta `img/clase/` (por ejemplo `foto-1.jpg`, `foto-2.jpg`...).
2. En `index.html`, en la sección Galería, cambia `img/clase/pendiente.svg` por el nombre de tu foto.
3. Cambia el texto de `alt` y de `figcaption`.

## Cómo agregar los videos de la clase
- **YouTube (recomendado):** sube el video, copia el código que va después de `watch?v=` y ponlo en el `<iframe>` que está comentado en la sección Videos.
- **Archivo .mp4:** ponlo en la carpeta `videos/` y usa la etiqueta `<video>` que está comentada. GitHub no acepta archivos de más de 100 MB.

## Archivos
- `index.html`: toda la página
- `css/estilos.css`: estilos
- `img/`: logos, fotos del archivo del colectivo y fotos de la clase
- `docs/kit-de-prensa-lhds.pdf`: kit de prensa
