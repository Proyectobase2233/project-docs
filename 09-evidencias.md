# Evidencias

## Docker
```bash
docker compose up -d postgres
docker compose ps
# restaurante-db Up
```

## Liquibase
```bash
docker compose run --rm liquibase update
# 46 changesets aplicados

docker compose run --rm liquibase status
# Database is up to date

docker compose run --rm liquibase rollback-count --count=1
# Rollback exitoso
```

## Datos
```sql
SELECT COUNT(*) FROM cliente;     -- 15
SELECT COUNT(*) FROM plato;        -- 21
SELECT COUNT(*) FROM pedido;       -- 20
SELECT COUNT(*) FROM detalle_pedido; -- 24
-- Total volumétrico: ~190 registros
```

## Trigger Juan Pablo
```sql
-- Intentar pedir 1000 hamburguesas (no hay suficiente carne)
INSERT INTO detalle_pedido (...) VALUES (...);
-- ERROR: No hay suficiente Carne molida
```

## Procedure Juan Pablo
```sql
CALL sp_asignar_repartidor(1, NULL);
-- NOTICE: Repartidor 1 asignado
```

## Function Juan Pablo
```sql
SELECT * FROM fn_calcular_total(1);
-- subtotal | descuento | total
--   44500  |   8900    | 35600
```

## Trigger Robert
```sql
UPDATE pedido SET id_estado = 4 WHERE id_pedido = 1;
SELECT * FROM auditoria_estado WHERE id_pedido = 1;
-- Registra el cambio de estado automáticamente
```

## Procedure Robert
```sql
CALL sp_aplicar_promo(2, 'BIENVENIDO20');
-- NOTICE: Promo BIENVENIDO20 aplicada, ahorraste $5600
```

## Function Robert
```sql
SELECT * FROM fn_ranking_platos('2025-05-01', '2025-05-31', 5);
-- Top 5 platos más vendidos con calificaciones
```

## JOIN Juan Pablo (8 tablas)
```sql
-- Info completa de pedidos entregados
-- pedido + cliente + direccion + repartidor + estado + promocion + pago + metodo_pago
```

## JOIN Robert (7 tablas)
```sql
-- Análisis de ventas por plato
-- categoria + plato + detalle_pedido + pedido + estado + resena + repartidor
```
