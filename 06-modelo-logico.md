# Modelo Lógico

## Tablas y claves

```
rol(id_rol PK, nombre UK, descripcion, activo)
usuario(id_usuario PK, id_rol FK, nombre, email UK, password_hash, telefono, activo, fecha_creacion)
cliente(id_cliente PK, nombre, apellido, email UK, telefono, fecha_registro, activo)
direccion(id_direccion PK, id_cliente FK, alias, calle, numero, ciudad, codigo_postal, referencia, es_principal, activo)
categoria(id_categoria PK, nombre UK, descripcion, orden_menu, activo)
plato(id_plato PK, id_categoria FK, nombre, descripcion, precio, tiempo_preparacion, disponible, es_destacado, activo, fecha_creacion)
insumo(id_insumo PK, nombre UK, unidad_medida, stock_actual, stock_minimo, precio_unitario, proveedor, activo)
receta(id_receta PK, id_plato FK, id_insumo FK, cantidad, UNIQUE(id_plato, id_insumo))
promocion(id_promocion PK, codigo UK, descripcion, tipo_descuento, valor_descuento, id_categoria FK, fecha_inicio, fecha_fin, uso_maximo, uso_actual, activo)
estado_pedido(id_estado PK, nombre UK, descripcion, orden UK, color)
repartidor(id_repartidor PK, nombre, apellido, telefono UK, email UK, vehiculo, placa, activo, fecha_registro)
metodo_pago(id_metodo_pago PK, nombre UK, descripcion, requiere_referencia, activo)
pedido(id_pedido PK, id_cliente FK, id_direccion FK, id_repartidor FK, id_promocion FK, id_estado FK, numero_pedido UK, subtotal, descuento, total, notas_cliente, fecha_pedido, fecha_entrega, calificacion)
detalle_pedido(id_detalle PK, id_pedido FK, id_plato FK, cantidad, precio_unitario, subtotal, notas)
pago(id_pago PK, id_pedido FK, id_metodo_pago FK, monto, referencia, estado_pago, fecha_pago, UNIQUE(id_pedido, id_metodo_pago))
resena(id_resena PK, id_pedido FK, id_cliente FK, calificacion, comentario, fecha_resena, UNIQUE(id_pedido, id_cliente))
auditoria_estado(id_auditoria PK, id_pedido FK, estado_anterior, estado_nuevo, fecha_cambio, usuario_cambio)
```

## Normalización
- 1NF: atributos atómicos
- 2NF: no hay dependencias parciales
- 3NF: no hay dependencias transitivas
- BCNF: todo determinante es superclave
