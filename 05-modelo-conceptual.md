# Modelo Conceptual

## Entidades principales
- **CLIENTE**: quien pide
- **DIRECCION**: dónde entregar
- **CATEGORIA**: tipo de comida (entradas, platos fuertes, etc.)
- **PLATO**: lo que se vende
- **INSUMO**: ingredientes
- **RECETA**: cuánto de cada insumo lleva un plato
- **PROMOCION**: descuentos
- **ESTADO_PEDIDO**: pasos del pedido
- **REPARTIDOR**: quien lleva la comida
- **METODO_PAGO**: cómo pagan
- **PEDIDO**: la orden completa
- **DETALLE_PEDIDO**: cada plato dentro del pedido
- **PAGO**: el dinero
- **RESENA**: qué opinó el cliente
- **USUARIO** / **ROL**: quienes usan el sistema

## Relaciones clave
- Cliente tiene muchas direcciones
- Pedido tiene muchos detalles
- Plato usa muchos insumos (vía receta)
- Pedido puede tener un repartidor y una promoción
- Pedido genera un pago y opcionalmente una reseña
