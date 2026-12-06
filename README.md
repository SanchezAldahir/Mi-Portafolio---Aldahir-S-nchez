# Portafolio · Aldahir Sánchez

Portafolio web de una sola página (HTML, CSS y JavaScript en un único archivo, sin dependencias que instalar).

## Cómo publicarlo en GitHub Pages

1. Crea un repositorio nuevo en GitHub (por ejemplo `portafolio`).
2. Sube estos archivos, **conservando la carpeta `videos`**: `index.html`, `README.md` y `videos/lyrics.mp4` y `videos/uts.mp4`.
   - El nombre `index.html` es obligatorio para que GitHub Pages lo reconozca.
   - Los videos deben quedar en una carpeta llamada `videos`, junto a `index.html`, o no se verán.
3. Ve a **Settings → Pages**.
4. En **Build and deployment**, elige **Deploy from a branch**, la rama `main` y la carpeta `/ (root)`.
5. Guarda y espera uno o dos minutos. Tu página quedará en `https://TU-USUARIO.github.io/portafolio/`.

## Cosas a tener en cuenta

- `index.html` lleva las imágenes incrustadas y pesa menos de 1 MB; los videos van aparte en `videos/` (unos 3 MB en total). GitHub lo acepta sin problema (el límite es de 100 MB por archivo).
- Las tipografías vienen de Google Fonts, por lo que se necesita internet para verlas bien.
- Las rutas internas usan `#inicio`, `#redes`, `#trabajos` y `#otros`, que funcionan sin configuración extra.

## Pendiente

- Activar los enlaces de las tarjetas de **4ldax** y **Dos Mil Seis** en la sección Otros Proyectos.
