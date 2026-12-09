# Para quien venga a trabajar en este proyecto

Lo que hay que saber antes de tocar nada. El resto está en [`README.md`](README.md).

## Qué es

Web de venta de **productos ibéricos de bellota** de Valdelarco, Huelva.

**No es una aplicación de Maderas Paco Cacharolo**, y además está en **otra cuenta de GitHub**
(`EdgarFigueirasGomez`, no `edgarfigueirasmpc`). No usa nada de la infraestructura de MPC.

- Producción: <https://edgarfigueirasgomez.github.io/ibericosjose/> (sin dominio propio: no hay
  `CNAME`)
- Sitio estático: HTML, CSS y JavaScript, sin backend ni pasarela de pago.
- **Los pedidos se envían por WhatsApp** y el pago se acuerda por Bizum o transferencia. Esa es la
  arquitectura completa: no hay carrito con servidor ni base de datos.
- Lo publica el workflow `.github/workflows/pages.yml`.

## Cómo se trabaja

Se edita y se comprueba en el navegador. Publica el workflow de Pages al empujar. Para volver atrás,
se revierte el commit.

Es una tienda: los precios, los pesos, los plazos y los datos de contacto los confirma el dueño
antes de publicarlos. Comprobar en móvil.

## Lo que no se hace

- **No añadir pasarela de pago ni formularios que recojan datos personales**: un sitio estático no
  puede protegerlos.
- **No meter nada sensible** (números de teléfono privados, cuentas bancarias, claves): GitHub Pages
  **no puede guardar un secreto**.
- **No publicar fotos ni textos con derechos** sin permiso.
- **No añadir dependencias ni un framework** sin que se pida.
