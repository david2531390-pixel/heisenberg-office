# TemperIA — lanzamiento comercial

Precio: PEN 9.90 (990 céntimos). Test gratis: 5 respuestas. Ampliado: 50. Herramienta de reflexión, no evaluación psicológica validada.

## Estado
Frontend estático de demostración. No hay cobro real, base de datos, autenticación administrativa ni entrega premium protegida. El botón de pago permanece deshabilitado. El PDF de resultado gratuito usa impresión del navegador. No desplegar como tienda hasta completar pruebas.

## Producción
- Crear repositorio privado separado y alojamiento que admita comercio; el repositorio actual es público. El código enviado al navegador siempre es visible.
- Configurar subdominio en el DNS del dominio Llévatelo Perú una vez confirmado el nombre exacto y proveedor.
- Contratar proveedor autorizado que admita pago desde Yape/Plin y abono a Scotiabank. Confirmar específicamente las condiciones, comisiones y cuenta receptora. QR personal no prueba que una orden esté pagada.
- Mantener credenciales solo en secretos del servidor. Nunca subir claves bancarias o API al repositorio.
- Backend: crear orden única con importe 990, moneda PEN, estado pendiente y respuestas; verificar webhook autenticado y consultar transacción al proveedor; comprobar importe, moneda, comercio, ID y estado; procesar idempotentemente; entregar informe solo tras confirmación real.
- Administrador autenticado: métricas de órdenes y pagos confirmados; autorización en servidor.
- Minimizar datos personales, publicar términos, política de privacidad, contacto, condiciones de entrega y devolución, y cumplir obligaciones tributarias aplicables.
- Pruebas: empate, cuestionario incompleto, navegación móvil, doble pago/webhook repetido, pago rechazado, importe incorrecto, acceso no autorizado, descarga PDF y compra de extremo a extremo.

## Bloqueos
Nombre exacto del dominio, acceso autorizado DNS/alojamiento, alta en proveedor de pagos y credenciales de prueba/producción. No compartir contraseñas ni secretos en chat ni GitHub.
