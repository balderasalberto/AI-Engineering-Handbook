# Módulo 02 · Context Engineering

> **Handbook:** AI Engineering Handbook  
> **Módulo:** 02 de 11  
> **Nivel:** Fundacional / Intermedio  
> **Audiencia:** Ingenieros de software que ya comprenden tokens, context window, embeddings, attention, inference y hallucinations  
> **Estado:** `activo` — módulo base generado

---

## Objetivo

Este módulo convierte los fundamentos del módulo anterior en una práctica de diseño: **construir deliberadamente el contexto que recibe un LLM** para obtener respuestas más predecibles, auditables y útiles.

Context Engineering no consiste en escribir prompts más largos. Consiste en decidir, para cada llamada al modelo:

- qué información entra en la context window;
- qué información queda fuera;
- en qué orden se presenta;
- con qué nivel de detalle;
- qué restricciones gobiernan la respuesta;
- cómo se recupera, comprime y actualiza el contexto entre llamadas.

La pregunta central que guía este módulo es:

> *¿Qué necesita ver exactamente el modelo, en este momento, para ejecutar la tarea con la menor ambigüedad posible?*

---

## Por qué este módulo es importante

La mayoría de los sistemas basados en LLMs no fallan porque el modelo sea incapaz. Fallan porque el modelo recibe un contexto incompleto, ambiguo, desordenado, obsoleto o demasiado grande.

Un buen modelo con mal contexto produce resultados frágiles.  
Un modelo mediano con contexto bien diseñado puede resolver tareas de forma sorprendentemente robusta.

En producción, Context Engineering impacta directamente en:

- calidad de respuesta;
- coste por llamada;
- latencia;
- tasa de alucinaciones;
- trazabilidad de decisiones;
- robustez ante conversaciones largas;
- diseño de RAG, tools, agents y evaluaciones.

Este módulo establece el puente entre entender cómo funciona un LLM y construir aplicaciones reales sobre él.

---

## Prerrequisitos

Este módulo presupone haber completado el [Módulo 01 · Fundamentos de los LLMs](../01-Fundamentos/README.md).

Se asume que el lector entiende:

| Concepto | Nivel esperado |
|----------|----------------|
| Tokens | Saber que entrada y salida consumen presupuesto de contexto y coste |
| Context Window | Entender que todo lo que el modelo puede usar debe estar dentro de la ventana actual |
| Embeddings | Comprender su rol en recuperación semántica y RAG |
| Attention | Entender por qué más contexto no siempre significa mejor resultado |
| Inference | Saber que el modelo genera tokens condicionados por el contexto recibido |
| Hallucinations | Distinguir entre error del modelo, falta de grounding y diseño deficiente de contexto |

---

## Mapa de conocimiento

Context Engineering puede entenderse como una pila de decisiones. Cada capa reduce ambigüedad antes de que el modelo genere la respuesta:

```text
┌─────────────────────────────────────────────────────────────────┐
│  08 · Práctica integrada                                        │
│  Diseño completo de una llamada LLM trazable y evaluable        │
├─────────────────────────────────────────────────────────────────┤
│  07 · Context Engineering vs Prompt Engineering                 │
│  Diferencia entre fraseo local y arquitectura de información    │
├─────────────────────────────────────────────────────────────────┤
│  06 · RAG básico                                                │
│  Recuperar contexto externo en lugar de meter todo en el prompt │
├─────────────────────────────────────────────────────────────────┤
│  05 · System prompts efectivos                                  │
│  Políticas, rol, límites, formato, prioridades                  │
├─────────────────────────────────────────────────────────────────┤
│  04 · Compresión y resumen                                      │
│  Reducir tokens preservando información operativa               │
├─────────────────────────────────────────────────────────────────┤
│  03 · Gestión de ventana de contexto                            │
│  Presupuesto, truncamiento, orden y degradación controlada      │
├─────────────────────────────────────────────────────────────────┤
│  02 · Anatomía del contexto                                     │
│  System, developer, user, historial, memoria, RAG, tools        │
├─────────────────────────────────────────────────────────────────┤
│  01 · ¿Qué es Context Engineering?                              │
│  Disciplina de diseño deliberado del contexto                   │
└─────────────────────────────────────────────────────────────────┘
```

---

## Capítulos

| # | Título | Conceptos clave | Estado |
|---|--------|-----------------|--------|
| 01 | [¿Qué es Context Engineering?](./01-Que-es-Context-Engineering.md) | Definición, modelo mental, señales de mal contexto, trade-offs | ✅ Publicado |
| 02 | [Anatomía del contexto](./02-Anatomia-del-Contexto.md) | System prompt, historial, memoria, RAG, tools, outputs, jerarquía de instrucciones | ✅ Publicado |
| 03 | [Gestión de ventana de contexto](./03-Gestion-de-Ventana-de-Contexto.md) | Presupuesto, truncamiento, lost-in-the-middle, degradación, orden | ✅ Publicado |
| 04 | [Compresión y resumen de contexto](./04-Compresion-y-Resumen.md) | Resumen progresivo, extracción, normalización, densidad informativa | ✅ Publicado |
| 05 | [System prompts efectivos](./05-System-Prompts-Efectivos.md) | Rol, políticas, restricciones, contratos de salida, anti-patrones | ✅ Publicado |
| 06 | [RAG básico](./06-RAG-Basico.md) | Retrieval, chunking, embeddings, ranking, grounding, citas | ✅ Publicado |
| 07 | [Context Engineering vs Prompt Engineering](./07-Context-vs-Prompt-Engineering.md) | Diferencias, responsabilidades, cuándo usar cada disciplina | ✅ Publicado |
| 08 | [Práctica integrada](./08-Practica-Integrada.md) | Diseño end-to-end, checklist, evaluación manual, refactor de contexto | ✅ Publicado |

---

## Roadmap del módulo

```text
 INICIO
   │
   ▼
┌──────────────────────────────────────┐
│  01 · ¿Qué es Context Engineering?   │  ← Modelo mental base
└──────────────────┬───────────────────┘
				   │
				   ▼
┌──────────────────────────────────────┐
│  02 · Anatomía del contexto          │  ← Componentes de una llamada
└──────────────────┬───────────────────┘
				   │
				   ▼
┌──────────────────────────────────────┐
│  03 · Gestión de context window      │  ← Presupuesto y límites
└──────────────────┬───────────────────┘
				   │
				   ▼
┌──────────────────────────────────────┐
│  04 · Compresión y resumen           │  ← Reducir sin perder señal
└──────────────────┬───────────────────┘
				   │
				   ▼
┌──────────────────────────────────────┐
│  05 · System prompts efectivos       │  ← Control de comportamiento
└──────────────────┬───────────────────┘
				   │
				   ▼
┌──────────────────────────────────────┐
│  06 · RAG básico                     │  ← Contexto externo recuperado
└──────────────────┬───────────────────┘
				   │
				   ▼
┌──────────────────────────────────────┐
│  07 · Context vs Prompt Engineering  │  ← Separación de responsabilidades
└──────────────────┬───────────────────┘
				   │
				   ▼
┌──────────────────────────────────────┐
│  08 · Práctica integrada             │  ← Diseño completo
└──────────────────┬───────────────────┘
				   │
		┌──────────┴──────────┐
		▼                     ▼
┌──────────────┐       ┌──────────────┐
│  Módulo 03   │       │  Módulo 05   │
│  Tools       │       │  Agents      │
└──────────────┘       └──────────────┘
```

---

## Qué podrás hacer al terminar este módulo

Al completar este bloque, serás capaz de:

**Conceptual**
- Explicar la diferencia entre prompt, contexto, memoria y conocimiento del modelo.
- Justificar por qué Context Engineering es una disciplina de arquitectura, no solo escritura de instrucciones.
- Identificar cuándo un fallo proviene de falta de contexto, exceso de contexto, instrucciones ambiguas o recuperación deficiente.

**Técnico**
- Diseñar la anatomía de una llamada LLM con system prompt, historial, datos recuperados, tool outputs y prompt actual.
- Aplicar presupuestos de tokens y estrategias de degradación controlada.
- Comprimir conversaciones o documentos preservando decisiones, restricciones y hechos relevantes.
- Construir un flujo RAG básico con chunking, embeddings, retrieval, ranking y ensamblado del contexto.

**Arquitectónico**
- Separar responsabilidades entre prompt engineering, context engineering, RAG, tools y agents.
- Diseñar contextos trazables y evaluables.
- Preparar la base para módulos posteriores sobre Tools, Structured Outputs, Agents, Harness y Evaluations.

---

## Recursos del módulo

| Tipo | Ruta | Contenido |
|------|------|-----------|
| 📊 Diagramas | [`/diagrams/`](../../diagrams/README.md) | Ciclo de vida de agentes, flujo de tokenización y anatomía de llamadas LLM |
| 🧪 Ejercicios | [`/exercises/`](../../exercises/README.md) | Ejercicios para diseñar, comprimir y evaluar contexto |
| 💻 Ejemplos | [`/examples/`](../../examples/README.md) | Snippets reutilizables para estimación de tokens, RAG y armado de prompts |
| 🧭 Prompts | [`/prompts/`](../../prompts/README.md) | Plantillas para generar, revisar y mejorar capítulos del handbook |

---

## Navegación del handbook

```text
docs/
├── 01-Fundamentos/
├── 02-Context-Engineering/   ◄── estás aquí
├── 03-Tools/
├── 04-Structured-Outputs/
├── 05-Agents/
├── 06-Skills/
├── 07-Specs/
├── 08-Harness/
├── 09-Evaluations/
├── 10-MCP/
└── 11-Patrones/
```

---

## Siguiente módulo

[**03 — Tools →**](../03-Tools/README.md)

Una vez que puedes diseñar el contexto de una llamada LLM, el siguiente paso es permitir que el sistema actúe sobre el mundo externo mediante herramientas controladas, observables y evaluables.
