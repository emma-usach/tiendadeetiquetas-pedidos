# Formulario de pedidos · Tienda de Etiquetas

Formulario para que los clientes armen su pedido de etiquetas escolares y lo envíen por WhatsApp.

**Página online:** https://tiendadeetiquetas-pedidos.vercel.app

## Cómo editarlo

Todo el formulario está en un solo archivo: `index.html` (diseño, textos, precios y número de WhatsApp).

1. Hacé el cambio en `index.html`.
2. Guardalo en GitHub (commit + push a la rama `main`).
3. Vercel publica la página nueva sola en un minuto, con el mismo enlace.

Cosas que se cambian seguido:

- **Precios y kits:** buscá `class="kit"` en `index.html`.
- **Número de WhatsApp:** buscá `WHATSAPP` (y el enlace `wa.me` al final de la página).
- **Promo del mes:** buscá `Promo de`.
- **Temáticas de la galería:** buscá `var CATALOGO`. Cada línea es una temática: `["T250", "Nombre", "p", "archivo-de-la-foto"]`. El archivo de la foto es el nombre de la imagen en la Tiendanube, sin el `-1024-1024.webp` del final. Filtros: `n` nuevas, `p` personajes, `d` deportes, `v` variadas, `c` con diseño.
