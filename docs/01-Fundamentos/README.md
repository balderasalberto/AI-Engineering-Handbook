# Módulo 01 · Fundamentos de los LLMs

> **Handbook:** AI Engineering Handbook
> **Módulo:** 01 de 11
> **Nivel:** Fundacional
> **Audiencia:** Ingenieros de software con experiencia en desarrollo de producto que inician su transición a AI Engineering
> **Estado:** `activo` — 1 capítulo publicado y 9 borradores iniciales

---

## Objetivo

Este módulo establece la **base conceptual obligatoria** para cualquier ingeniero que quiera construir sistemas basados en LLMs de forma deliberada y predecible.

No se trata de una introducción divulgativa. El objetivo es construir un **modelo mental de ingeniería** sobre cómo funcionan los Large Language Models: qué hacen, qué no hacen por sí solos, cuáles son sus límites fundamentales y por qué esos límites condicionan cada decisión de arquitectura que tomarás en los módulos siguientes.

La pregunta central que guía este módulo es:

> *¿Qué ocurre exactamente desde que un usuario escribe un mensaje hasta que el modelo emite su primera palabra de respuesta?*

Responder esa pregunta con precisión técnica —sin simplificaciones que generen falsas expectativas— es el único objetivo de este bloque.

---

## Por qué este módulo es importante

La mayoría de los problemas que aparecen en sistemas de IA en producción —alucinaciones, respuestas inconsistentes, comportamiento impredecible, costes disparados, latencia excesiva— no son errores aleatorios. Son **consecuencias directas y predecibles** de no entender la mecánica interna de los modelos.

Un ingeniero que no comprende qué es un token no puede diseñar prompts eficientes.
Un ingeniero que no comprende la context window no puede diseñar agentes que escalen.
Un ingeniero que no entiende qué hace realmente el modelo no puede diagnosticar por qué su sistema falla.

Este módulo elimina esas lagunas conceptuales antes de que se conviertan en deuda técnica en producción.

---

## Prerrequisitos

Este módulo no requiere conocimientos previos de inteligencia artificial ni de machine learning.

Se asume que el lector:

| Requisito | Nivel esperado |
|-----------|---------------|
| Programación general | Capacidad de leer y entender código en al menos un lenguaje (Python, Java, TypeScript o similar) |
| Sistemas distribuidos | Familiaridad con el concepto de llamadas a API REST y manejo de latencia |
| Experiencia con LLMs | Haber usado ChatGPT, GitHub Copilot u otro asistente basado en lenguaje al menos de forma casual |
| Matemáticas | No se requieren. Las referencias a álgebra lineal y probabilidad son conceptuales, no operativas |

---

## Mapa de conocimiento

Este módulo cubre nueve capas de comprensión que se construyen de forma secuencial. La arquitectura actúa como el mapa general del bloque; los capítulos posteriores visitan cada componente del mapa con mayor profundidad:

```
┌────────────────────────────────────────────────────────────────┐
│  09 · Context Engineering                                      │
│  Diseño deliberado del contexto como disciplina de ingeniería  │
├────────────────────────────────────────────────────────────────┤
│  08 · Hallucinations                                           │
│  Por qué el modelo genera respuestas plausibles pero falsas    │
├────────────────────────────────────────────────────────────────┤
│  07 · Inference                                                │
│  Cómo el modelo genera tokens en tiempo de ejecución           │
├────────────────────────────────────────────────────────────────┤
│  06 · Attention                                                │
│  Mecanismo que conecta tokens dentro del contexto              │
├────────────────────────────────────────────────────────────────┤
│  05 · Embeddings                                               │
│  Representaciones vectoriales de tokens y significado          │
├────────────────────────────────────────────────────────────────┤
│  04 · Context Window                                           │
│  Límite operativo de lo que el modelo puede procesar           │
├────────────────────────────────────────────────────────────────┤
│  03 · Tokenizer y Tokens                                       │
│  Unidad mínima de procesamiento, coste y latencia              │
├────────────────────────────────────────────────────────────────┤
│  02 · Arquitectura de un LLM                                   │
│  Mapa del sistema: Transformer, embeddings, attention, salida  │
├────────────────────────────────────────────────────────────────┤
│  01 · ¿Qué es un LLM?                                          │
│  Modelo mental base: el LLM como motor de predicción           │
└────────────────────────────────────────────────────────────────┘
```

Cada capa depende de la anterior. No saltes capítulos.

---

## Capítulos

| # | Título | Conceptos clave | Estado |
|---|--------|-----------------|--------|
| 01 | [¿Qué es un LLM?](./01-Que-es-un-LLM.md) | Predicción de tokens, modelo probabilístico, límites del modelo, LLM como componente de aplicación | ✅ Publicado |
| 02 | [Arquitectura de un LLM](./02-Arquitectura-de-un-LLM.md) | Transformer, embeddings, attention, capas, parámetros, decoder-only | 🟡 Borrador inicial |
| 03 | [Tokenizer y Tokens](./03-Tokenizer-y-Tokens.md) | BPE, vocabulario, coste, latencia, tokens de entrada y salida | 🟡 Borrador inicial |
| 04 | [Context Window](./04-Context-Window.md) | Ventana de contexto, historial, memoria, truncamiento, lost-in-the-middle | 🟡 Borrador inicial |
| 05 | [Embeddings](./05-Embeddings.md) | Vectores, similitud semántica, representación distribuida, búsqueda vectorial | 🟡 Borrador inicial |
| 06 | [Attention](./06-Attention.md) | Self-attention, pesos de atención, coste cuadrático, dependencia entre tokens | 🟡 Borrador inicial |
| 07 | [Inference](./07-Inference.md) | Decoding, sampling, temperatura, latencia, tokens por segundo | 🟡 Borrador inicial |
| 08 | [Hallucinations](./08-Hallucinations.md) | Causas, límites del modelo, falta de grounding, mitigaciones | 🟡 Borrador inicial |
| 09 | [Context Engineering](./09-Context-Engineering.md) | Diseño del contexto, selección, compresión, orden, recuperación externa | 🟡 Borrador inicial |
| 10 | [Construyendo el modelo mental de un AI Engineer](./10-Construyendo-el-modelo-mental-de-un-AI-Engineer.md) | Sesión de integración: LLM, tokens, embeddings, transformer, context window e inference | 🟡 Borrador inicial |

---

## Roadmap del módulo

El siguiente diagrama muestra la secuencia de lectura recomendada. El capítulo 02 funciona como mapa del territorio; del 03 al 08 se profundiza en cada componente, y el 09 conecta la teoría con la práctica de diseño de contexto.

```
 INICIO
   │
   ▼
┌──────────────────────────────────┐
│  01 · ¿Qué es un LLM?            │  ← Modelo mental base
└────────────────┬─────────────────┘
                 │
                 ▼
┌──────────────────────────────────┐
│  02 · Arquitectura de un LLM     │  ← Mapa del bloque
└────────────────┬─────────────────┘
                 │
                 ▼
┌──────────────────────────────────┐
│  03 · Tokenizer y Tokens         │  ← Unidad de procesamiento
└────────────────┬─────────────────┘
                 │
                 ▼
┌──────────────────────────────────┐
│  04 · Context Window             │  ← Límite operativo
└────────────────┬─────────────────┘
                 │
                 ▼
┌──────────────────────────────────┐
│  05 · Embeddings                 │  ← Representación semántica
└────────────────┬─────────────────┘
                 │
                 ▼
┌──────────────────────────────────┐
│  06 · Attention                  │  ← Relación entre tokens
└────────────────┬─────────────────┘
                 │
                 ▼
┌──────────────────────────────────┐
│  07 · Inference                  │  ← Generación en runtime
└────────────────┬─────────────────┘
                 │
                 ▼
┌──────────────────────────────────┐
│  08 · Hallucinations             │  ← Fallos esperables del modelo
└────────────────┬─────────────────┘
                 │
                 ▼
┌──────────────────────────────────┐
│  09 · Context Engineering        │  ← Diseño deliberado del contexto
└────────────────┬─────────────────┘
                 │
                 ▼
┌──────────────────────────────────┐
│  Sesión especial                 │
│  Modelo mental de un AI Engineer │
└────────────────┬─────────────────┘
                 │
        ┌────────┴────────┐
        ▼                 ▼
┌──────────────┐    ┌──────────────┐
│  Módulo 03   │    │  Módulo 05   │
│  Tools       │    │  Agents      │
└──────────────┘    └──────────────┘
```

Los módulos de **Tools**, **Agents**, **Skills**, **Harness** y **Evaluations** presuponen este bloque completo. La sesión especial de integración actúa como cierre antes de pasar a sistemas con acciones externas y comportamiento multi-step.

---

## Qué podrás hacer al terminar este módulo

Al completar este bloque, serás capaz de:

**Conceptual**
- Explicar con precisión qué hace un LLM y qué no hace por sí solo, sin recurrir a metáforas vacías.
- Describir el rol del mecanismo de atención y por qué su coste es cuadrático respecto a la longitud del contexto.
- Justificar por qué los LLMs cometen errores aritméticos y cuál es la solución de ingeniería correcta.

**Técnico**
- Estimar el coste en tokens de un prompt antes de enviarlo a una API.
- Usar `tiktoken` u otros tokenizadores para auditar el consumo de tokens de un sistema.
- Diseñar la anatomía de un contexto (system prompt, historial, memoria, prompt actual) de forma consciente.
- Identificar cuándo un sistema está en riesgo de superar su context window y aplicar la estrategia de mitigación adecuada.

**Arquitectónico**
- Reconocer qué decisiones de diseño de un sistema de IA son consecuencia directa de las limitaciones del modelo.
- Formular correctamente los trade-offs entre tamaño del contexto, calidad, coste y latencia.
- Integrar LLM, tokens, embeddings, attention, context window e inference en un único modelo mental de ingeniería.
- Sentar la base para diseñar tools, agentes, pipelines RAG y sistemas de evaluación en los módulos siguientes.

---

## Recursos del módulo

| Tipo | Ruta | Contenido |
|------|------|-----------|
| 📊 Diagramas | [`/diagrams/`](../../diagrams/README.md) | Arquitectura Transformer, flujo de tokenización, anatomía del contexto |
| 🧪 Ejercicios | [`/exercises/`](../../exercises/README.md) | Ejercicios prácticos por capítulo con enunciado y criterios de resolución |
| 💻 Ejemplos de código | [`/examples/`](../../examples/README.md) | Snippets para tokenización con `tiktoken`, medición de context window y análisis de coste |

---

## Navegación del handbook

```
docs/
├── 01-Fundamentos/          ◄── estás aquí
├── 02-Context-Engineering/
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

[**02 — Context Engineering →**](../02-Context-Engineering/README.md)

Una vez establecido el modelo mental sobre cómo funciona un LLM y cuáles son sus límites estructurales, el siguiente módulo aborda el problema central del AI Engineering práctico: **cómo diseñar el contexto de forma deliberada** para que el modelo produzca resultados predecibles, consistentes y de alta calidad.
