# Rúbrica de Evaluación — Semana 14

<!-- uso-ia:inicio -->
> [!IMPORTANT]
> **Condición para evaluar:** la entrega incluye `USO-IA.md` completo, según la
> [política de uso de IA](../../docs/uso-de-ia.md). Si falta, se devuelve sin nota y se puede corregir una vez. Ocultar
> el uso de IA se trata como plagio. Declararlo no baja la nota.
<!-- uso-ia:fin -->

## Conocimiento 🧠 (30%)

| Criterio | Indicador | Puntos |
|----------|-----------|--------|
| Explica la diferencia entre índice text y 2dsphere | Menciona tipo de dato e índice apropiado | 10 pts |
| Describe qué es `textScore` | Explica relevancia y uso de `$meta` | 10 pts |
| Diferencia `$near` vs `$geoWithin` | Respuesta vs distancia vs área | 10 pts |

## Desempeño 💪 (40%)

| Criterio | Indicador | Puntos |
|----------|-----------|--------|
| Índice de texto con `$text` funcional | `explain()` muestra TEXT índice | 15 pts |
| Búsqueda ordenada por `textScore` | Resultados en orden de relevancia | 10 pts |
| Índice `2dsphere` creado correctamente | `getIndexes()` muestra `2dsphere` | 15 pts |

## Producto 📦 (30%)

| Criterio | Indicador | Puntos |
|----------|-----------|--------|
| Índice text aplicado al dominio | Campo descriptivo en colección propia | 10 pts |
| Consulta `$near` funcional con dominio | Resultado con `$maxDistance` real | 10 pts |
| Proyección con `textScore` incluida | Documentos ordenados por relevancia | 10 pts |

**Mínimo para aprobar: 70% en cada categoría**
