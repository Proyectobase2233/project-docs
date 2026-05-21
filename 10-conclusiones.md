# Conclusiones

## Qué aprendimos
- Diseñar un modelo relacional desde cero pensando en el negocio real
- Normalizar elimina redundancia pero hay que pensar bien las relaciones
- Docker + Liquibase hacen que todo sea reproducible
- Los triggers y procedures son útiles para reglas que siempre deben cumplirse

## Problemas y cómo los resolvemos
| Problema | Solución |
|----------|----------|
| Validar stock en tiempo real | Trigger antes de insertar detalle |
| Asignar repartidor justo | Procedure que busca quién está libre |
| Aplicar promos correctamente | Procedure con validaciones de vigencia y uso |
| Saber qué pasó con un pedido | Trigger de auditoría automático |

## Distribución del trabajo
- **Juan Pablo Rojas Calderón:** Tablas 1-9, trigger stock, procedure repartidor, function total, JOIN pedidos
- **Robert Andrés Osorio Patiño:** Tablas 10-17, trigger auditoría, procedure promoción, function ranking, JOIN ventas
- **Ambos:** Datos, Docker, documentación, pruebas

## Qué mejoraríamos
- Particionar pedidos por fecha si crece mucho
- Agregar búsqueda de texto en descripciones de platos
- Cache para catálogos que no cambian mucho
