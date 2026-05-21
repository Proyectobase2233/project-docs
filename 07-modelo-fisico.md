# Modelo Físico

## Motor
PostgreSQL 16 via Docker

## Tipos de datos
- IDs: SERIAL
- Nombres: VARCHAR(50-200)
- Precios: DECIMAL(10,2)
- Cantidades: DECIMAL(10,3)
- Fechas: TIMESTAMP o DATE
- Booleanos: BOOLEAN

## Índices principales
- Emails (UNIQUE)
- Códigos de promoción (UNIQUE)
- Números de pedido (UNIQUE)
- FKs para JOINs frecuentes
- Índices parciales para filtros comunes (destacados, disponibles, dirección principal)

## Constraints CHECK
- Precios > 0
- Stock >= 0
- Fecha inicio <= fecha fin
- Calificación 1-5
- Total = subtotal - descuento
