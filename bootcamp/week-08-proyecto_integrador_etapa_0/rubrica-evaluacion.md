# Rúbrica de Evaluación — Semana 08

<!-- uso-ia:inicio -->
> [!IMPORTANT]
> **Condición para evaluar:** la entrega incluye `USO-IA.md` completo, según la
> [política de uso de IA](../../docs/uso-de-ia.md). Si falta, se devuelve sin nota y se puede corregir una vez. Ocultar
> el uso de IA se trata como plagio. Declararlo no baja la nota.
<!-- uso-ia:fin -->

## Proyecto Integrador Etapa 0

| # | Criterio | Indicador de logro | Puntaje |
|---|---|---|---|
| 1 | Diseño del esquema | Colecciones con campos apropiados y tipos BSON correctos | 15 |
| 2 | Datos de prueba | Mínimo 15 documentos coherentes con el dominio | 10 |
| 3 | Operaciones de inserción | `insertOne()` e `insertMany()` empleados correctamente | 10 |
| 4 | Operaciones de consulta | Uso de `find()`, proyecciones, `.sort()`, `.limit()`, `.skip()` | 15 |
| 5 | Operadores de filtro | Al menos 4 operadores distintos (`$gt`, `$in`, `$and`, `$elemMatch`, etc.) | 15 |
| 6 | Operaciones de actualización | `updateOne()`, `updateMany()` con operadores `$set`, `$inc`, `$push` | 15 |
| 7 | Operaciones de eliminación | `deleteOne()` o `deleteMany()` con filtro apropiado | 5 |
| 8 | Índices | Al menos 2 índices creados con justificación documentada | 10 |
| 9 | explain() | Comparación COLLSCAN → IXSCAN en al menos una query | 5 |
| | **Total** | | **100** |

## Niveles de Desempeño

| Nivel | Rango | Descripción |
|---|---|---|
| Excelente | 90–100 | Implementación completa, coherente y bien documentada |
| Satisfactorio | 70–89 | Cumple la mayoría de requisitos con errores menores |
| En desarrollo | 50–69 | Implementación parcial, requiere profundizar conceptos |
| Insuficiente | 0–49 | No alcanza los requisitos mínimos |

## Nota de Aprobación

Puntaje mínimo: **70 puntos**.
