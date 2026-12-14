# Evidencias EFT — v5_router_semantico_eft

Esta carpeta resume las métricas finales publicables de la Evaluación Final Transversal.

## Conjuntos

- **E1–E10:** batería de regresión conocida; 46 ejecuciones.
- **E11:** benchmark diagnóstico heredado de EP3.
- **E12:** holdout final independiente definido después de congelar v5.

## Resultados

| Conjunto | Correctas | Total | Precisión | Determinística | Fallback LLM |
|---|---:|---:|---:|---:|---:|
| E1–E10 | 46 | 46 | 100 % | 100 % | 0 % |
| E11 v5 | 5 | 5 | 100 % | 80 % | 20 % |
| E12 | 4 | 8 | 50 % | 87,5 % | 12,5 % |

Los archivos CSV de esta carpeta contienen un resumen reproducible de los resultados finales. La evidencia detallada completa se genera desde el notebook final (dashboard, eventos, resultados, métricas, trazas sanitizadas, riesgos, oportunidades y manifiesto).

**Política metodológica:** E12 no se utiliza para reajustar v5.
