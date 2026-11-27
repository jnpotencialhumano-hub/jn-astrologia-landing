# JN Astrología — Landing page

Página de aterrizaje de alta conversión para JN Astrología.

## Estructura
- `index.html` — la página completa (diseño y estilos incluidos).
- `assets/img/` — las 9 imágenes en formato .webp (2048x1152; `informe-sobre.webp` es vertical 1080x1350) `logo-jn.png` (el monograma real de JN con fondo transparente, usado como favicon), `logo-completo-horizontal.png` (monograma + "JN Astrología", usado en el encabezado y el pie) y `logo-completo-vertical.png` (versión centrada, usada en el hero y en el cierre).
- `Dockerfile` — sirve la página con Nginx, listo para Easypanel.

## Despliegue en Easypanel (Docker)
1. Sube este repositorio a GitHub.
2. En Easypanel crea un servicio desde el repositorio (tipo Dockerfile).
3. Easypanel construye la imagen y publica el puerto 80.

## Datos clave
- WhatsApp de contacto: +57 321 4607575 (wa.me/573214607575).
- Video principal: reel de Facebook incrustado en el hero.
- Cada producto tiene botón de tarjeta débito/crédito y botón de PayPal, con precios en USD (principal) y en COP, ARS, PEN y USD-Ecuador con banderas.
