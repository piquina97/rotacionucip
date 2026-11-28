# Rotación UCI Pediátrica · Hospital de San José

Página de la ruta de lectura para residentes y fellows que rotan por la UCIP.
Publicada en https://rotacionucip.pages.dev/
Es un sitio estático: un solo `index.html` con sus imágenes. No necesita servidor ni base de datos.

## Contenido

- `index.html`: la página completa (rutas, lecturas, preguntas, cierre de rotación).
- `img/logo-hospital.png`: logo del hospital, sin modificar.
- `img/ucip-familia.webp`: ilustración del banner.
- `img/icono.png` y `favicon.png`: ícono de la pestaña.
- `_headers`: tiempos de caché para Cloudflare Pages.

## Publicar en Cloudflare Pages

1. Crea un repositorio en GitHub (por ejemplo `rotacionucip`) y sube estos archivos.
2. En Cloudflare, Workers & Pages → Create → Pages → Connect to Git, y escoge el repositorio.
3. Framework preset: None. Build command: vacío. Build output directory: `/`.
4. Guarda y despliega. Cada cambio que subas al repositorio se publica solo.

## Notas

- Los PDF se abren desde el enlace público de la carpeta de Dropbox; no se suben al sitio.
- El avance de cada residente (lecturas, logros, bitácora, cierre) se guarda solo en su navegador.
- Las preguntas de "Ponte a prueba" cambian solas cada mes.
