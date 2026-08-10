# RAG básico

## Objetivo

Comprender qué es **Retrieval-Augmented Generation (RAG)** y cómo usarlo como técnica de Context Engineering para aportar información externa relevante al modelo sin meter todo el corpus en la context window.

---

## ¿Por qué este capítulo es importante?

Los LLMs no conocen automáticamente tus documentos internos, tickets, contratos, políticas, código privado ni datos recientes.

Puedes intentar resolverlo copiando documentos en el prompt, pero eso no escala. RAG permite:

- buscar información externa;
- seleccionar fragmentos relevantes;
- insertarlos en el contexto actual;
- pedir al modelo que responda usando ese grounding.

RAG no “actualiza” el modelo. Diseña mejor su contexto.

---

## Definición

> **RAG** es un patrón en el que un sistema recupera información desde una fuente externa y la añade al contexto del LLM antes de generar la respuesta.

Flujo básico:

```mermaid
flowchart LR
    U["Pregunta del usuario"] --> Q["Query de búsqueda"]
    Q --> R["Retriever"]
    R --> D["Documentos / chunks"]
    D --> C["Constructor de contexto"]
    U --> C
    C --> L["LLM"]
    L --> A["Respuesta grounded"]
```

---

## Qué problema resuelve

RAG aborda tres límites:

| Límite | Cómo ayuda RAG |
|--------|----------------|
| Conocimiento privado | Recupera documentos internos |
| Conocimiento reciente | Usa fuentes actualizadas fuera del entrenamiento |
| Context window limitada | Selecciona fragmentos en lugar de cargar todo |

Pero RAG no garantiza verdad. Solo mejora la probabilidad de que el modelo tenga evidencia relevante.

---

## Componentes de un sistema RAG

### 1. Corpus

Conjunto de fuentes disponibles:

- documentación;
- ADRs;
- tickets;
- contratos;
- páginas web;
- código;
- FAQs;
- bases de conocimiento.

El corpus debe tener dueño, actualización y control de calidad. Un corpus sucio produce contexto sucio.

---

### 2. Chunking

Dividir documentos en fragmentos recuperables.

Un chunk debe ser lo bastante pequeño para caber en el contexto, pero lo bastante grande para conservar significado.

| Chunk demasiado pequeño | Chunk demasiado grande |
|-------------------------|-------------------------|
| Pierde contexto local | Consume demasiados tokens |
| Puede cortar definiciones | Mezcla temas distintos |
| Aumenta falsos positivos | Reduce precisión de recuperación |

Ejemplo de chunk útil:

```text
Documento: ADR-004
Sección: Decisión
Texto: Se adopta Azure Service Bus para procesamiento asíncrono del MVP...
```

---

### 3. Embeddings

Cada chunk se transforma en un vector para permitir búsqueda semántica.

```text
chunk_text → embedding_model → vector
```

La similitud entre el vector de la pregunta y los vectores de los chunks permite encontrar fragmentos relacionados aunque no compartan exactamente las mismas palabras.

---

### 4. Retriever

El retriever selecciona candidatos.

Estrategias comunes:

- búsqueda vectorial;
- búsqueda keyword;
- híbrida: vector + keyword;
- filtros por metadata;
- ranking por fecha, tipo o autoridad.

Una búsqueda híbrida suele ser más robusta que solo embeddings, especialmente para IDs, nombres de APIs, códigos de error y rutas de archivo.

---

### 5. Reranking

El retriever inicial puede traer candidatos aproximados. Un reranker reordena o filtra según relevancia más fina.

```text
Top 50 candidatos → reranker → Top 5 fragmentos para contexto
```

Esto mejora precisión cuando el corpus es grande o heterogéneo.

---

### 6. Context assembly

El constructor de contexto decide cómo insertar los fragmentos.

Debe incluir:

- contenido;
- fuente;
- título;
- fecha o versión;
- prioridad;
- instrucciones de uso.

Ejemplo:

```text
[Fuente: ADR-004 · sección Decisión · 2026-06-12]
Se adopta Azure Service Bus para procesamiento asíncrono del MVP.
Usar esta decisión como restricción vigente salvo que el usuario indique lo contrario.
```

---

## RAG no es solo búsqueda vectorial

Muchos sistemas fallan porque reducen RAG a “guardar embeddings en una vector DB”.

RAG incluye decisiones de ingeniería:

- limpieza del corpus;
- chunking;
- metadata;
- permisos;
- estrategia de búsqueda;
- reranking;
- control de versiones;
- ensamblado de contexto;
- evaluación;
- observabilidad.

La búsqueda vectorial es solo una pieza.

---

## Grounding y citas

Una respuesta grounded debe poder apuntar a las fuentes usadas.

Formato recomendado:

```text
Respuesta:
La arquitectura debe usar Azure Service Bus para el MVP porque la decisión vigente lo establece.

Fuentes:
- ADR-004, sección Decisión
```

Las citas no garantizan que la respuesta sea correcta, pero facilitan auditoría.

---

## Fallos comunes de RAG

| Fallo | Causa probable | Mitigación |
|-------|----------------|------------|
| Recupera documentos irrelevantes | Query pobre o embeddings insuficientes | Query rewriting, búsqueda híbrida |
| No recupera el documento correcto | Chunking malo o metadata ausente | Mejor chunking y filtros |
| Respuesta contradice la fuente | Instrucciones débiles o exceso de contexto | Exigir citas y separar evidencia |
| Respuesta usa fuente obsoleta | Sin versionado | Metadata de vigencia |
| Demasiados fragmentos | Top-k alto | Reranking y presupuesto |
| Ignora IDs exactos | Solo vector search | Añadir keyword search |

---

## Diseño mínimo de un RAG

```text
1. Ingesta
   documentos → limpieza → chunking → metadata → embeddings

2. Consulta
   pregunta → query rewrite opcional → búsqueda híbrida → rerank → top-k

3. Contexto
   fragmentos + fuentes + instrucciones de uso + pregunta actual

4. Generación
   LLM responde usando solo el contexto recuperado cuando aplique

5. Evaluación
   revisar relevancia de fragmentos, exactitud, citas, coste y latencia
```

---

## Instrucción base para respuesta grounded

```text
Usa los fragmentos recuperados como fuente principal.
Si los fragmentos no contienen información suficiente, dilo explícitamente.
No inventes citas ni afirmes que una fuente dice algo que no aparece en el contexto.
Cuando hagas una afirmación basada en documentos, referencia la fuente correspondiente.
```

Esta instrucción no arregla un mal retriever, pero reduce invenciones cuando la evidencia falta.

---

## Buenas prácticas

- Diseña chunks alrededor de unidades semánticas: secciones, decisiones, funciones o conceptos.
- Incluye metadata útil: fuente, fecha, versión, permisos, tipo de documento.
- Usa búsqueda híbrida cuando existan nombres exactos, IDs o código.
- Limita top-k según presupuesto de contexto y calidad de ranking.
- Inserta fuentes junto al contenido, no al final de forma desconectada.
- Evalúa retrieval y generación por separado.

---

## Errores comunes

### 1. Pensar que RAG elimina alucinaciones

RAG reduce falta de grounding, pero el modelo aún puede interpretar mal, combinar fuentes de forma incorrecta o ignorar evidencia.

### 2. No evaluar el retriever

Si el fragmento correcto no llega al contexto, la generación no puede arreglarlo de forma confiable.

### 3. Chunking por tamaño fijo únicamente

Cortar cada 500 tokens sin respetar estructura puede partir definiciones y decisiones.

### 4. No modelar permisos

Recuperar documentos que el usuario no debería ver es un fallo de seguridad, no solo de relevancia.

---

## Ejercicio

Diseña un RAG básico para responder preguntas sobre ADRs de un proyecto.

Entrega:

1. estrategia de chunking;
2. metadata mínima por chunk;
3. estrategia de retrieval;
4. formato de fragmento insertado en el contexto;
5. instrucción para que el modelo cite fuentes;
6. tres métricas para evaluar el sistema.

Criterio de éxito: debe quedar claro cómo depurarías una respuesta incorrecta.

---

## Resumen

- RAG recupera información externa y la inserta en la context window.
- No actualiza el modelo; mejora el contexto de la llamada actual.
- Un sistema RAG incluye corpus, chunking, embeddings, retrieval, reranking, ensamblado y evaluación.
- Las fuentes y metadata son esenciales para trazabilidad.
- Retrieval y generación deben evaluarse por separado.

---

## Próximo capítulo

En el siguiente capítulo diferenciaremos [Context Engineering vs Prompt Engineering](./07-Context-vs-Prompt-Engineering.md), dos disciplinas relacionadas pero no equivalentes.

