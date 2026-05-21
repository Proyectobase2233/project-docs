# Diagramas

## ER Conceptual

```
CLIENTE ──1:N──► DIRECCION
   │
   └──1:N──► PEDIDO ──1:N──► DETALLE_PEDIDO ──N:1──► PLATO ──N:1──► CATEGORIA
      │                                              │
      ├──N:1──► REPARTIDOR                          └──1:N──► RECETA ──N:1──► INSUMO
      ├──N:1──► PROMOCION
      ├──1:N──► PAGO ──N:1──► METODO_PAGO
      └──1:N──► RESENA
```

## Flujo de estados

```
Recibido → Preparando → Listo → En camino → Entregado
   │                                          ▲
   └──────────── Cancelado ←──────────────────┘
```
