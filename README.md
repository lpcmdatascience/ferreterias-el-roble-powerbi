# Ferreterías El Roble: análisis de ventas en Power BI

Informe del tercer trimestre de 2026 para una cadena de ferreterías (caso ficticio con fines didácticos).

## Preguntas que responde
Cuánto se vendió, qué margen quedó, cuánto se descontó y si cada local cumplió su meta.

## Resultados
| Indicador | Valor |
|---|---|
| Ventas totales | $11.849.155 |
| Boletas | 70 |
| Ticket promedio | $169.274 |
| Descuento | $594.925 (4,78 %) |
| Margen conocido | $3.545.184 (30,23 % de las ventas con costo) |
| Cumplimiento de meta | 103,94 % |

## Qué incluye
- Modelo con 5 relaciones y tabla calendario.
- Columnas calculadas y 11 medidas DAX (fórmulas de Power BI).
- Informe: tarjetas, ventas por mes, margen por familia y cumplimiento por local y mes.

## Hallazgos
- El código SIL-09 no está en la lista de productos (6 líneas, $123.371): su margen queda vacío.
- El ticket se calcula por boleta, no por línea.
- Linares tiene meta 0 en julio y agosto.

## Cómo abrirlo
Descarga `ferreterías El Roble.pbix` y ábrelo con Power BI Desktop.
