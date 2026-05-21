# Diccionario de Datos

Ver archivo `07-modelo-fisico.md` para estructura completa. Aquí los campos más importantes:

| Tabla | Campo | Tipo | Descripción |
|-------|-------|------|-------------|
| cliente | email | VARCHAR(100) UK | Correo único |
| plato | precio | DECIMAL(10,2) | Precio de venta |
| insumo | stock_actual | DECIMAL(10,2) | Lo que hay en bodega |
| pedido | total | DECIMAL(10,2) | Subtotal - descuento |
| detalle_pedido | subtotal | DECIMAL(10,2) | Cantidad × precio |
| promocion | tipo_descuento | VARCHAR(20) | PORCENTAJE o FIJO |
| estado_pedido | orden | INTEGER UK | Secuencia del flujo |
| pago | estado_pago | VARCHAR(20) | PENDIENTE, COMPLETADO, RECHAZADO |
| resena | calificacion | INTEGER | 1 a 5 estrellas |
