# Linogejuy

Sitio estático de Bruno (linogejuy.com.ar): proyectos personales y de venta.

## Archivos

- `index.html` — página principal
- `privacy.html` — política de privacidad
- `terms.html` — términos
- `styles.css` — estilos
- `favicon.svg` — ícono

Sin build: HTML/CSS puro.

## Publicación (Cloudflare Workers Builds)

El sitio se publica en el Worker `linogejuy` de Cloudflare, conectado a este repositorio.

- Cada push a `main` publica en producción (linogejuy.com.ar).
- Las otras ramas arman una versión de prueba, sin tocar producción.
