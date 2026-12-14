# Evidencias del proyecto

Este directorio conserva las evidencias históricas del proyecto y separa las salidas de cada etapa para mantener trazabilidad metodológica.

## EP2

Se mantienen las evidencias históricas de la versión basada en Mistral y del agente funcional inicial.

## EP3

La carpeta `evidencias/ep3/` conserva la ejecución de observabilidad, trazabilidad, seguridad y el holdout E11 original de `v4_2_validacion_holdout`.

Resultado principal:

- E1–E10: 46/46;
- precisión: 100 %;
- E11: 0/5;
- limitación detectada: baja generalización del fallback LLM frente a paráfrasis inéditas.

## EFT

La carpeta `evidencias/eft/` corresponde a la versión final `v5_router_semantico_eft`.

Resultados finales:

- E1–E10: **46/46 (100 %)**;
- E11 diagnóstico: **5/5 (100 %)**;
- E12 holdout final independiente: **4/8 (50 %)**;
- seguridad y privacidad: **100 % de cumplimiento en controles definidos**;
- trazabilidad: **100 %**;
- SLO de regresión: **todos cumplidos**.

E12 se ejecutó después de congelar la lógica de v5 y no se utilizó para reajustar umbrales, prototipos, guardrails ni prompts.
