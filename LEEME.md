# Cómo ponerlo en línea (Vercel)

1. Subí esta carpeta a un proyecto de Vercel (desde GitHub, o con `npx vercel` dentro de la carpeta).
2. En el proyecto, Storage / Marketplace: agregá **Upstash Redis** (tiene plan gratis) y conectalo. Carga sus variables solo.
3. En https://www.mercadopago.com.ar/developers creá una aplicación (Checkout Pro) y copiá el Access Token.
4. En Settings → Environment Variables agregá:
   - `MP_ACCESS_TOKEN`: tu token. Nunca lo pegues en el HTML ni lo compartas.
   - `SITE_URL`: la dirección de tu página, por ejemplo https://tu-tienda.vercel.app
5. Volvé a desplegar.

## Probar
Usá primero las credenciales de prueba y un usuario comprador de prueba. Después cambiá al token de producción.
Si la prueba marcó la prenda como vendida, borrá la clave `vendido:drop02-cyclone-grey` en Upstash.

## Agregar prendas
Además de sumarlas en `index.html`, agregá id y precio en `api/_lib.js`.

## Ver tus ventas
En Upstash, las claves `pagada:...` indican las órdenes pagadas; `orden:...` tiene los datos de envío.
