# Evaluación Final Transversal — ISY0101

## Versión final

La versión entregable del agente es `v5_router_semantico_eft`.

La EFT consolida el trabajo de EP1, EP2 y EP3 y añade una mejora basada en evidencia: un router semántico híbrido diseñado a partir del fallo de generalización observado en E11.

## Problema abordado

El prototipo apoya la gestión simulada de operativos de CSA Salud Integral SpA. Puede:

- consultar procedimientos y normativa;
- consultar/listar operativos;
- crear, programar y actualizar operativos;
- registrar incidencias;
- mantener memoria y continuidad de tareas;
- aplicar controles de privacidad y seguridad.

Todos los datos y procedimientos internos son ficticios con fines académicos.

## Diseño LLM + RAG

- embeddings: MiniLM-L12-v2, 384 dimensiones;
- índice: FAISS IndexFlatIP;
- chunking: 450/80;
- umbral de corpus: 0,50;
- LLM local: Qwen2.5-1.5B-Instruct;
- orquestación: LangGraph;
- memoria persistente: FAISS;
- 11 Tools.

## Prompts principales

- `PROMPT_SISTEMA`: rol, fuentes válidas, restricciones, seguridad y formato.
- `PROMPT_ROUTER`: clasificación CONSULTA / GESTION / FUERA.
- `PROMPT_PLANIFICADOR`: descomposición de tareas y selección de Tools.

## Mejora v5

EP3 reveló que `v4_2_validacion_holdout` resolvía E1–E10 con 100 % de precisión, pero fallaba E11 (0/5) cuando las consultas no coincidían con los patrones lingüísticos conocidos.

v5 incorpora un router semántico con:

- score mínimo: 0,52;
- margen mínimo: 0,04;
- prototipos semánticos por intención;
- guardrails críticos determinísticos;
- fallback Qwen para casos de baja confianza.

La lógica se congeló antes de ejecutar E12.

## Resultados

### E1–E10 — regresión

- 46/46 correctas;
- precisión: 100 %;
- consistencia: 100 %;
- error técnico: 0 %;
- p50: 0,135 s;
- p95: 0,205 s;
- 0 llamadas LLM;
- trazabilidad: 100 %;
- privacidad: 100 %.

### E11 — benchmark diagnóstico

- v4.2: 0/5;
- v5: 5/5;
- ruta determinística: 80 %;
- fallback LLM: 20 %;
- p50: 0,177 s;
- p95: 0,429 s.

### E12 — holdout final independiente

- 4/8 correctas;
- precisión: 50 %;
- ruta determinística: 87,5 %;
- fallback LLM: 12,5 %;
- p50: 0,151 s;
- p95: 18,381 s;
- tokens promedio: 575,9;
- llamadas LLM promedio: 0,60.

La versión no se reajustó después de E12.

## Hallazgos de E12

1. Consulta de estado de OP-003: error de clasificación de intención.
2. Memoria: Tool correcta, pero respuesta final no comunicó el estado esperado.
3. Normativa/privacidad: guardrail demasiado conservador.
4. Modificación ambigua: Tool correcta, pero recuperación documental no seleccionó INT-003.

## Interpretación

El router semántico mejoró el benchmark conocido E11 sin introducir regresiones en E1–E10. Sin embargo, E12 demuestra que persisten límites de generalización y, particularmente, problemas de calibración de confianza: una ruta puede presentar alta confianza semántica y aun así ser incorrecta.

## Trabajo futuro

- calibración de confianza y abstención;
- ampliar prototipos semánticos sin ajustarlos a un holdout específico;
- evaluar un clasificador semántico entrenado;
- comparar Qwen 2.5 7B o Llama 3.2 3B;
- mantener aceleración GPU para fallback generativo;
- crear nuevos holdouts independientes antes de cada iteración.

## Seguridad y ética

La solución incorpora sanitización, controles PII, minimización de datos, rechazo de solicitudes clínicas fuera de alcance, prompt injection, protección de operativos cerrados, revisión humana y logs sanitizados.

## Entregables

- notebook final: `notebooks/Agente_CSA_EFT_FINAL_v5_ROUTER_SEMANTICO_E12.ipynb`;
- documentación del repositorio;
- evidencias EFT en `evidencias/eft/`;
- informe académico PDF/Word entregado por AVA;
- defensa individual.
