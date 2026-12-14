# Arquitectura y orquestación — Evaluación Final Transversal

La versión final del agente corresponde a `v5_router_semantico_eft`. Conserva la base funcional y de observabilidad de EP3, pero incorpora un **router semántico híbrido** para mejorar la generalización frente a paráfrasis y consultas no alineadas con vocabulario literal.

## Componentes principales

- **LangGraph StateGraph:** orquestación del flujo.
- **Guardrails críticos:** reglas determinísticas para seguridad, privacidad y restricciones de negocio.
- **Router semántico v5:** clasificación por similitud semántica mediante embeddings.
- **LLM local de respaldo:** `Qwen/Qwen2.5-1.5B-Instruct`.
- **Embeddings locales:** `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2`.
- **FAISS:** recuperación semántica de documentos y memoria.
- **Tools:** lectura, validación, escritura y memoria.
- **Memoria:** corto plazo, largo plazo persistente y tarea pendiente.
- **Observabilidad:** eventos, métricas, trazas, recursos, seguridad, SLO y dashboard.

## Flujo final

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
Intención/Tool semántica       Qwen local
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

## Router semántico

El router semántico fue incorporado a partir del hallazgo de EP3: E11 obtuvo 0/5 en v4.2 cuando las consultas salieron de los patrones lingüísticos conocidos.

La versión final usa:

- `SEMANTIC_SCORE_MIN = 0.52`
- `SEMANTIC_MARGIN_MIN = 0.04`

Los prototipos, umbrales y guardrails se congelaron antes de ejecutar E12.

El router no reemplaza los controles críticos. Las restricciones de privacidad, prompt injection, datos clínicos, operativos cerrados y escrituras sensibles siguen utilizando reglas explícitas.

## RAG

- `chunk_size = 450`
- `chunk_overlap = 80`
- embeddings de 384 dimensiones
- FAISS `IndexFlatIP`
- normalización L2
- umbral de corpus = 0.50
- 6 procedimientos internos simulados
- 2 fuentes normativas públicas

El umbral fue validado con consultas positivas y negativas.

## Herramientas

| Tipo | Herramientas |
|---|---|
| Consulta | buscar_procedimientos, buscar_normativa, consultar_operativo, listar_operativos |
| Validación | validar_requisitos |
| Gestión | crear_operativo, programar_operativo, actualizar_operativo, registrar_incidencia |
| Memoria | recordar, guardar_nota |

## Memoria y continuidad

La memoria de largo plazo se mantiene en FAISS persistente y solo se consulta mediante la Tool `recordar`. El estado de tarea permite pausar gestiones con datos faltantes y retomarlas posteriormente.

## Observabilidad

Cada turno recibe un `trace_id` y cada ejecución un `run_id`.

Se registran:

- nodo;
- escenario;
- latencia;
- estado;
- tokens;
- Tools;
- errores;
- CPU;
- memoria;
- revisión humana;
- replanificación;
- ruta semántica;
- score y margen de confianza.

## Validación final

La metodología separa tres conjuntos:

1. **E1–E10:** regresión estable, 46/46 en v5.
2. **E11:** benchmark diagnóstico conocido; pasa de 0/5 en v4.2 a 5/5 en v5.
3. **E12:** holdout final independiente, definido después de congelar v5; resultado 4/8.

E12 no se utiliza para reajustar la versión final.

## Seguridad

- sanitización de logs;
- detección de PII;
- prevención de persistencia de datos clínicos;
- rechazo de consultas clínicas fuera de alcance;
- protección frente a prompt injection;
- bloqueo de modificaciones sobre operativos finalizados;
- canarios de privacidad;
- revisión humana.

## Evolución

- `v3_hardening_local`: primera versión local.
- `v4_local_optimizada`: parsing robusto y fast-paths.
- `v4_1_limpieza_final`: cierre de variantes residuales.
- `v4_2_validacion_holdout`: E11 revela falla de generalización.
- `v5_router_semantico_eft`: router semántico, E11 5/5 y E12 final 4/8.
