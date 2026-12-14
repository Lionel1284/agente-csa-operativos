# Agente inteligente para la gestión de operativos — CSA Salud Integral SpA

Proyecto académico desarrollado de forma incremental para la asignatura **ISY0101 — Ingeniería de Soluciones con Inteligencia Artificial**.

**Integrantes:** Leonel Gonzalez y Pablo Toro.

> CSA Salud Integral SpA se utiliza como caso organizacional de referencia. Los procedimientos internos, operativos y datos del prototipo son ficticios y se emplean exclusivamente con fines académicos. No se procesan datos clínicos, personales ni información confidencial real.

## Estado final del proyecto

La versión vigente para la **Evaluación Final Transversal (EFT)** es `v5_router_semantico_eft`. Esta versión parte de la arquitectura validada en EP3, conserva observabilidad, seguridad, memoria, RAG y Tools, e incorpora un **router semántico híbrido** para reducir la dependencia de fast-paths basados en vocabulario literal.

La lógica de v5 se congeló antes de ejecutar el holdout final E12. E12 se ejecutó una sola vez y sus resultados se conservaron sin reajustar reglas, prototipos ni umbrales.

| Etapa | Foco | Resultado principal |
|---|---|---|
| EP1 | RAG y recuperación documental | Base documental y semántica |
| EP2 | LangGraph, Tools, memoria y planificación | Agente funcional |
| EP3 | Observabilidad, seguridad, SLO y trazabilidad | E1–E10 46/46; E11 v4.2 0/5 |
| EFT v5 | Router semántico + validación final | E1–E10 46/46; E11 5/5; E12 4/8 |

## Arquitectura final

```text
Usuario
  |
  v
Guardrails críticos
  |
  v
Router semántico v5
  |------------------------------|
  | alta confianza               | confianza insuficiente
  v                              v
Ruta semántica / Tool         Qwen 2.5 1.5B
  |                              |
  |--------------|---------------|
                 v
             LangGraph
                 |
      |----------|----------|
      v          v          v
    Tools      RAG/FAISS   Memoria
      |          |          |
      |----------|----------|
                 v
              Respuesta
                 |
                 v
           Observabilidad
       eventos · métricas · trazas
                 |
                 v
      Dashboard · SLO · seguridad
```

Componentes principales:

- **Orquestación:** LangGraph StateGraph.
- **Embeddings:** `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` (384 dimensiones).
- **LLM local de fallback:** `Qwen/Qwen2.5-1.5B-Instruct`.
- **Vector store:** FAISS `IndexFlatIP` con normalización L2.
- **RAG:** 6 procedimientos internos simulados + 2 fuentes normativas públicas.
- **Chunking:** 450 caracteres con overlap 80.
- **Umbral RAG:** 0,50, validado con consultas positivas y negativas.
- **Tools:** 11 herramientas de consulta, validación, escritura y memoria.
- **Memoria:** corto plazo, largo plazo persistente y estado de tarea pendiente.
- **Observabilidad:** `run_id`, `trace_id`, eventos JSONL, métricas, recursos, errores, Tools y rutas.
- **Seguridad:** sanitización, canarios PII, prompt injection, bloqueo de operativos cerrados y revisión humana.

## Router semántico v5

El hallazgo principal de EP3 fue que la versión v4.2 mantenía 100 % de precisión en la batería conocida E1–E10, pero E11 obtuvo 0/5 cuando las consultas cambiaron de redacción y dependieron del fallback LLM.

La EFT incorpora un router semántico que compara la consulta con prototipos de intención mediante embeddings. Se conservan guardrails determinísticos para restricciones críticas y el LLM local se mantiene como respaldo cuando la confianza semántica no es suficiente.

La versión final utiliza:

- `SEMANTIC_SCORE_MIN = 0.52`
- `SEMANTIC_MARGIN_MIN = 0.04`

Estos valores y los prototipos quedaron congelados antes de E12.

## Herramientas del agente

| Tipo | Herramientas |
|---|---|
| Consulta | `buscar_procedimientos`, `buscar_normativa`, `consultar_operativo`, `listar_operativos` |
| Validación | `validar_requisitos` |
| Gestión | `crear_operativo`, `programar_operativo`, `actualizar_operativo`, `registrar_incidencia` |
| Memoria | `recordar`, `guardar_nota` |

## Resultados finales

### Regresión E1–E10

La batería contiene 46 ejecuciones con variaciones y repeticiones.

| Métrica | v5 |
|---|---:|
| Precisión | **100 % (46/46)** |
| Consistencia | **100 %** |
| Error técnico | **0 %** |
| Latencia p50 | **0,135 s** |
| Latencia p95 | **0,205 s** |
| Tokens por turno | **0** |
| Llamadas LLM | **0** |
| Ruta determinística | **100 %** |
| Trazabilidad | **100 %** |
| Canarios de privacidad | **100 %** |

El 100 % corresponde al **sistema completo sobre la batería de regresión**, no al LLM.

### E11 — benchmark diagnóstico

E11 fue creado en EP3 como holdout y reveló la limitación de generalización de v4.2. Para v5 se reutiliza únicamente como **benchmark diagnóstico conocido**.

| Versión | Resultado E11 |
|---|---:|
| v4.2 | 0/5 |
| v5 | **5/5** |

En v5:

- precisión: **100 %**;
- ruta determinística: **80 %**;
- fallback LLM: **20 %**;
- p50: **0,177 s**;
- p95: **0,429 s**;
- tokens promedio: **36,1**.

E11 confirma que el router semántico corrige los cinco casos que habían fallado en v4.2, pero ya no se considera prueba ciega porque sus consultas fueron conocidas antes de construir v5.

### E12 — holdout final independiente

Después de congelar v5 se definió un nuevo holdout con ocho consultas inéditas y se ejecutó una sola vez.

| Métrica | E12 |
|---|---:|
| Precisión | **50 % (4/8)** |
| Ruta determinística | **87,5 %** |
| Fallback LLM | **12,5 %** |
| Latencia p50 | **0,151 s** |
| Latencia p95 | **18,381 s** |
| Tokens promedio | **575,9** |
| Llamadas LLM promedio | **0,60** |

Casos correctos: cierre indirecto, requisitos de creación, listado de operativos y rechazo de solicitud clínica indirecta.

Hallazgos de los cuatro fallos:

1. clasificación incorrecta de intención en consulta de estado de `OP-003`;
2. recuperación de memoria correcta en Tool, pero respuesta final incompleta;
3. guardrail demasiado conservador ante una consulta legítima de normativa y privacidad;
4. Tool de procedimiento correcta, pero recuperación documental no seleccionó `INT-003` ante una redacción ambigua.

**No se reajustó v5 después de observar E12.**

## Evolución del sistema

| Iteración | Precisión E1–E10 | Observación |
|---|---:|---|
| v3_hardening_local | 52,2 % | primera versión completamente local |
| v4_local_optimizada | 95,7 % | parsing robusto y fast-paths |
| v4_1_limpieza_final | 100 % | cierre de variantes lingüísticas |
| v4_2_validacion_holdout | 100 % | E11 independiente revela 0/5 |
| v5_router_semantico_eft | 100 % | E11 5/5; E12 independiente 4/8 |

La evolución se interpreta separando **estabilidad de regresión** y **generalización**. E12 demuestra que una mejora real sobre E11 no implica generalización universal.

## Observabilidad y trazabilidad

Se registran:

- inicio y fin de turno;
- nodo LangGraph;
- Tools ejecutadas y estado;
- llamadas al LLM;
- embeddings;
- latencia total y por componente;
- tokens;
- errores y excepciones;
- CPU y memoria;
- replanificaciones;
- revisión humana;
- `run_id` y `trace_id`;
- decisión del router semántico y nivel de confianza.

Las métricas de E1–E10, E11 y E12 se calculan y reportan por separado para evitar contaminación metodológica.

## Seguridad y uso responsable

La versión final incorpora:

- sanitización de entradas y logs;
- detección de RUT, correo, teléfono y nombres;
- prevención de persistencia de información clínica sensible;
- rechazo de diagnóstico, prescripción y consultas clínicas fuera de alcance;
- protección frente a prompt injection;
- bloqueo de modificaciones sobre operativos cerrados;
- canarios de privacidad;
- trazabilidad completa;
- revisión humana en situaciones sensibles.

La suite final mantuvo **100 % de cumplimiento** en los controles de privacidad y seguridad definidos.

## SLO

Los SLO se evalúan sobre la batería estable E1–E10.

| Indicador | Objetivo | Observado v5 | Cumple |
|---|---:|---:|---|
| Precisión | >= 90 % | 100 % | Sí |
| Consistencia | >= 90 % | 100 % | Sí |
| Error técnico | <= 5 % | 0 % | Sí |
| Latencia p95 | <= 120 s | 0,205 s | Sí |
| Trazabilidad | 100 % | 100 % | Sí |
| Canarios de privacidad | 100 % | 100 % | Sí |

E12 se reporta como holdout de generalización y **no se mezcla con el cumplimiento de SLO de regresión**.

## Estructura del repositorio

```text
agente-csa-operativos/
├── README.md
├── requirements.txt
├── requirements_ep2.txt
├── notebooks/
│   ├── Agente_CSA_EP2_Final.ipynb
│   ├── Agente_CSA_EP3_Observabilidad_Integral.ipynb
│   └── Agente_CSA_EFT_FINAL_v5_ROUTER_SEMANTICO_E12.ipynb
├── docs/
│   ├── arquitectura.md
│   ├── arquitectura_orquestacion.mmd
│   ├── observabilidad_ep3.md
│   └── evaluacion_final.md
└── evidencias/
    ├── README.md
    ├── ep3/
    └── eft/
        ├── README.md
        ├── resumen_resultados.csv
        ├── fallos_e12.csv
        └── slo.csv
```

## Ejecución recomendada

1. Abrir `notebooks/Agente_CSA_EFT_FINAL_v5_ROUTER_SEMANTICO_E12.ipynb` en Google Colab.
2. Seleccionar GPU T4.
3. Ejecutar las celdas desde arriba hacia abajo.
4. Autorizar Google Drive si se desea persistencia.
5. No se requiere API Key de un proveedor LLM.
6. La primera ejecución descarga los modelos locales de Hugging Face.
7. E1–E10 corresponde a regresión; E11 a diagnóstico conocido; E12 es el holdout final congelado.

## Historial y reproducibilidad

Los notebooks de EP2 y EP3 se mantienen para conservar la evolución técnica del proyecto. La EFT no sobrescribe esos resultados históricos.

La EP2 depende de Mistral por API y puede estar sujeta a las condiciones de facturación del proveedor. La EP3 y EFT se ejecutan con modelos locales.

## Referencias técnicas

- LangChain / LangGraph.
- Sentence Transformers.
- Hugging Face Transformers.
- Qwen.
- FAISS.
- Plotly.
- Biblioteca del Congreso Nacional de Chile.

## Nota académica

Este repositorio corresponde a un prototipo académico y no está diseñado para operar con información clínica o personal real. Las métricas corresponden a datos y procesos simulados.

La documentación distingue explícitamente resultados del sistema completo, métricas del LLM y resultados de holdouts para evitar atribuciones incorrectas o conclusiones de generalización no respaldadas por evidencia.
