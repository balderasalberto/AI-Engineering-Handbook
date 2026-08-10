# Glossary · AI Engineering Handbook

> Glosario vivo de términos técnicos usados a lo largo del handbook.

---

## Propósito

Este glosario proporciona un lugar único y estable para definir los conceptos fundamentales del AI Engineering. Su objetivo es evitar redefiniciones inconsistentes a lo largo de los capítulos y servir como referencia rápida para el lector.

Los términos aquí documentados no son definiciones académicas exhaustivas. Son **definiciones operativas de ingeniería**: explican cómo debe entenderse cada concepto dentro del contexto de construcción de sistemas basados en IA.

---

## Convención de cada entrada

Cada término sigue esta estructura:

```markdown
# Término

## Definición

[Definición técnica y concisa.]

## No confundir con

- [Conceptos similares pero distintos]

## Relacionado con

- [Conceptos conectados]

## Capítulos

- [Capítulos donde aparece o se desarrolla]
```

---

## Índice rápido

- [Agent](#agent)
- [Attention](#attention)
- [Context Engineering](#context-engineering)
- [Context Window](#context-window)
- [Embedding](#embedding)
- [Guardrail](#guardrail)
- [Hallucination](#hallucination)
- [Harness](#harness)
- [Inference](#inference)
- [LLM](#llm)
- [Memory](#memory)
- [Prompt](#prompt)
- [RAG](#rag)
- [Session](#session)
- [Skill](#skill)
- [Spec](#spec)
- [Token](#token)
- [Tokenizer](#tokenizer)
- [Tool](#tool)
- [Transformer](#transformer)

---

# Agent

## Definición

Sistema que utiliza un LLM para planificar, decidir pasos intermedios y coordinar el uso de herramientas, memoria u otros componentes con el objetivo de completar una tarea.

## No confundir con

- Chatbot
- LLM aislado
- Script automatizado

## Relacionado con

- Tool
- Memory
- Harness
- Session
- Planning

## Capítulos

- Módulo 05 · Agents
- Módulo 08 · Harness
- Módulo 11 · Patrones

---

# Attention

## Definición

Mecanismo central de la arquitectura Transformer que permite a cada token ponderar la relevancia de otros tokens del contexto al construir su representación interna.

## No confundir con

- Atención humana
- Memoria persistente
- Búsqueda semántica

## Relacionado con

- Transformer
- Context Window
- Embedding
- Token

## Capítulos

- 01-Fundamentos · 02 Arquitectura de un LLM
- 01-Fundamentos · 06 Attention

---

# Context Engineering

## Definición

Disciplina de diseñar, seleccionar, ordenar, comprimir y actualizar la información que se entrega a un LLM para obtener respuestas más fiables, útiles y predecibles.

## No confundir con

- Prompt Engineering
- Fine-tuning
- RAG aislado

## Relacionado con

- Context Window
- Prompt
- Memory
- RAG
- Tool

## Capítulos

- 01-Fundamentos · 09 Context Engineering
- Módulo 02 · Context Engineering

---

# Context Window

## Definición

Cantidad máxima de tokens que un modelo puede procesar en una única llamada, incluyendo entrada, historial, contexto recuperado, instrucciones y tokens de salida.

## No confundir con

- Memoria del modelo
- Historial persistente
- Tamaño del prompt actual solamente

## Relacionado con

- Token
- Tokenizer
- Memory
- Context Engineering
- Attention

## Capítulos

- 01-Fundamentos · 04 Context Window
- 01-Fundamentos · 09 Context Engineering

---

# Embedding

## Definición

Representación vectorial de un token, texto u otro elemento semántico en un espacio numérico donde la proximidad suele capturar relaciones de significado.

## No confundir con

- Token
- Índice vectorial
- Base de datos vectorial

## Relacionado con

- Token
- Transformer
- RAG
- Similarity Search

## Capítulos

- 01-Fundamentos · 02 Arquitectura de un LLM
- 01-Fundamentos · 05 Embeddings

---

# Guardrail

## Definición

Mecanismo diseñado para limitar, validar o corregir el comportamiento de un sistema basado en IA antes, durante o después de la generación del modelo.

## No confundir con

- System Prompt
- Moderación manual
- Seguridad absoluta

## Relacionado con

- Evaluation
- Structured Output
- Policy
- Harness

## Capítulos

- Módulo 04 · Structured Outputs
- Módulo 08 · Harness
- Módulo 09 · Evaluations

---

# Hallucination

## Definición

Respuesta generada por un LLM que parece plausible pero contiene información falsa, no verificada o no soportada por el contexto disponible.

## No confundir con

- Error de formato
- Falta de contexto
- Respuesta incompleta

## Relacionado con

- Context Window
- RAG
- Evaluation
- Guardrail

## Capítulos

- 01-Fundamentos · 08 Hallucinations
- Módulo 09 · Evaluations

---

# Harness

## Definición

Infraestructura que orquesta, ejecuta, observa, evalúa y controla sistemas basados en LLMs, especialmente agentes o flujos multi-step.

## No confundir con

- Agent
- Framework
- Prompt aislado

## Relacionado con

- Agent
- Tool
- Evaluation
- Guardrail
- Session

## Capítulos

- Módulo 08 · Harness
- Módulo 09 · Evaluations

---

# Inference

## Definición

Fase en la que un modelo ya entrenado recibe contexto de entrada y genera tokens de salida. Es la fase que ocurre cuando una aplicación llama a un LLM en producción.

## No confundir con

- Entrenamiento
- Fine-tuning
- Razonamiento humano

## Relacionado con

- Token
- Context Window
- Latency
- Sampling
- Decoding

## Capítulos

- 01-Fundamentos · 07 Inference

---

# LLM

## Definición

Large Language Model. Modelo de inteligencia artificial entrenado para predecir el siguiente token más probable a partir del contexto disponible.

## No confundir con

- ChatGPT
- Aplicación de IA completa
- Buscador web
- Base de conocimiento

## Relacionado con

- Token
- Transformer
- Context Window
- Inference
- Tool

## Capítulos

- 01-Fundamentos · 01 ¿Qué es un LLM?
- 01-Fundamentos · 02 Arquitectura de un LLM

---

# Memory

## Definición

Mecanismo externo al modelo que permite conservar, recuperar o sintetizar información entre interacciones o sesiones.

## No confundir con

- Context Window
- Parámetros del modelo
- Historial visible en la interfaz

## Relacionado con

- Session
- RAG
- Context Engineering
- Agent

## Capítulos

- 01-Fundamentos · 04 Context Window
- Módulo 02 · Context Engineering
- Módulo 05 · Agents

---

# Prompt

## Definición

Conjunto de instrucciones, datos y contexto enviados al modelo para condicionar su generación.

## No confundir con

- Contexto completo
- System Prompt únicamente
- Query de búsqueda

## Relacionado con

- Context Engineering
- System Prompt
- Token
- Structured Output

## Capítulos

- 01-Fundamentos · 01 ¿Qué es un LLM?
- Módulo 02 · Context Engineering

---

# RAG

## Definición

Retrieval-Augmented Generation. Patrón en el que una aplicación recupera información externa relevante y la incluye en el contexto del LLM antes de generar una respuesta.

## No confundir con

- Fine-tuning
- Memoria interna del modelo
- Búsqueda web sin integración en el prompt

## Relacionado con

- Context Engineering
- Embedding
- Vector Database
- Context Window

## Capítulos

- 01-Fundamentos · 09 Context Engineering
- Módulo 02 · Context Engineering

---

# Session

## Definición

Unidad lógica de interacción entre un usuario o proceso y un sistema de IA, que puede incluir historial, estado, memoria y metadatos asociados.

## No confundir con

- Una única llamada al modelo
- Context Window
- Conversación visible únicamente

## Relacionado con

- Memory
- Agent
- Harness
- Context Window

## Capítulos

- Módulo 05 · Agents
- Módulo 08 · Harness

---

# Skill

## Definición

Capacidad encapsulada y reutilizable que permite a un sistema o agente realizar una tarea específica siguiendo instrucciones, herramientas y criterios definidos.

## No confundir con

- Tool
- Prompt aislado
- Plugin

## Relacionado con

- Agent
- Tool
- Spec
- Harness

## Capítulos

- Módulo 06 · Skills
- Módulo 07 · Specs

---

# Spec

## Definición

Especificación explícita que describe qué debe hacer un sistema, componente, skill o agente, incluyendo comportamiento esperado, restricciones y criterios de aceptación.

## No confundir con

- Prompt improvisado
- Documentación informal
- Test unitario aislado

## Relacionado con

- Skill
- Evaluation
- Harness
- Structured Output

## Capítulos

- Módulo 07 · Specs
- Módulo 09 · Evaluations

---

# Token

## Definición

Unidad mínima de procesamiento utilizada por un LLM. Puede representar una palabra completa, parte de una palabra, un carácter, un espacio o un fragmento de código.

## No confundir con

- Palabra
- Carácter
- Byte

## Relacionado con

- Tokenizer
- Context Window
- Inference
- Cost

## Capítulos

- 01-Fundamentos · 01 ¿Qué es un LLM?
- 01-Fundamentos · 03 Tokenizer y Tokens
- 01-Fundamentos · 04 Context Window

---

# Tokenizer

## Definición

Componente que convierte texto en una secuencia de tokens o IDs numéricos antes de que el modelo los procese.

## No confundir con

- Modelo de lenguaje
- Parser sintáctico
- Analizador semántico

## Relacionado con

- Token
- Vocabulary
- Context Window
- Cost

## Capítulos

- 01-Fundamentos · 03 Tokenizer y Tokens

---

# Tool

## Definición

Capacidad externa que una aplicación pone a disposición de un LLM o agente para ejecutar acciones reales, consultar sistemas o transformar datos fuera del modelo.

## No confundir con

- Texto generado por el modelo
- Función interna del LLM
- Plugin sin control de ejecución

## Relacionado con

- Tool Calling
- Agent
- Harness
- Guardrail

## Capítulos

- 01-Fundamentos · 01 ¿Qué es un LLM?
- Módulo 03 · Tools
- Módulo 05 · Agents

---

# Transformer

## Definición

Arquitectura neuronal basada en mecanismos de atención que sirve como base para la mayoría de los LLMs modernos.

## No confundir con

- LLM completo
- Modelo específico como GPT o Claude
- Red neuronal recurrente

## Relacionado con

- Attention
- Embedding
- Token
- Decoder-only

## Capítulos

- 01-Fundamentos · 02 Arquitectura de un LLM
- 01-Fundamentos · 06 Attention

