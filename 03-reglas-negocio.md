# Reglas de Negocio

1. **Stock no negativo** — validado con trigger antes de insertar detalle
2. **Pedido mínimo un plato** — validación en aplicación
3. **Repartidor solo un pedido activo** — verificado en procedure
4. **Reseña solo en pedidos entregados** — control en app
5. **Promoción vigente** — fechas lógicas con CHECK
6. **Descuento máximo 100%** — validado en tabla promocion
7. **Total = subtotal - descuento** — CHECK en pedido
8. **Una dirección principal por cliente** — campo booleano
9. **Promoción con límite de uso** — validado en procedure
10. **Auditoría automática** — trigger en UPDATE de pedido
11. **Fecha entrega al cambiar a entregado** — automático en trigger
12. **Un pago por método por pedido** — UNIQUE en pago
