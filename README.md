# Saval Agency · Landing

Página de Saval Agency: lives en TikTok, restricciones de cuenta, planes, asesorías, guías descargables y cursos.

- En línea: https://saval-agency.netlify.app
- Contacto: WhatsApp 313 699 2754 · Instagram @saval.agency

## Archivos

- `index.html`: la página completa (HTML, CSS y JS en un solo archivo).
- `img/`: imágenes. Las de servicios (`gen-*.webp`) fueron generadas con IA; el resto son fotos libres de Wikimedia Commons, con sus créditos en el pie de la página y en `creditos-fotos.json`.

## Cambiar precios, textos y links de pago

Todo está en `index.html`, en el bloque `var CATALOGO` (cerca del final). Cada plan, asesoría y guía tiene:

- `cop` y `usd`: precio en pesos y en dólares (el visitante cambia la moneda con el botón COP / USD).
- `pagoCO`: link de pago de Wompi para Colombia (PSE, Nequi, Bancolombia, tarjeta).
- `pagoIntl`: link para pagar desde otro país (link de Wompi con tarjeta, PayPal o Hotmart).

Si un link queda vacío (`""`), el botón abre WhatsApp con el pedido listo, así nada queda roto.

## Cambiar el número de WhatsApp

En `index.html`, busca `var WA_NUMBER` y pon el número con código de país, sin "+" (ej. `573136992754`).

## Publicar cambios

```
netlify deploy --prod --dir .
```
