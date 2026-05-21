# Requerimientos

## Funcionales
1. **Menú:** Crear, editar y desactivar platos con categoría, precio y tiempo de preparación
2. **Clientes:** Registrar con datos personales y múltiples direcciones
3. **Pedidos:** Crear con varios platos, cantidades y notas
4. **Estados:** Flujo Recibido → Preparando → Listo → En camino → Entregado
5. **Repartidores:** Asignar disponibles a pedidos listos
6. **Pagos:** Registrar con múltiples métodos y estados
7. **Promociones:** Códigos con descuento porcentual o fijo
8. **Inventario:** Controlar stock de insumos y validar antes de pedir
9. **Reseñas:** Calificar pedidos entregados
10. **Auditoría:** Registrar cambios de estado

## No funcionales
- Rendimiento: consultas en menos de 2 segundos
- Integridad: CHECK, UNIQUE, FOREIGN KEY
- Seguridad: separación DDL/DML
- Escalabilidad: diseño normalizado
- Trazabilidad: tabla de auditoría
