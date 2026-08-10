# Embeddings

> *Un LLM no trabaja con palabras como símbolos aislados; trabaja con representaciones numéricas que capturan relaciones de significado.*

---

## Objetivo

Comprender qué es un **embedding**, por qué los modelos convierten tokens en vectores y cómo esta representación permite capturar relaciones semánticas, comparar textos y construir sistemas como RAG, búsqueda semántica y memoria externa.

---

## ¿Por qué este capítulo es importante?

Los embeddings son una de las ideas más importantes para pasar de “usar un LLM” a diseñar sistemas de IA. Sin embeddings no se entiende bien:

- cómo un modelo representa significado internamente;
- cómo funciona la búsqueda semántica;
- por qué RAG puede recuperar documentos relevantes aunque no compartan palabras exactas;
- cómo se construyen memorias externas para agentes.

---

## Definición

Un **embedding** es una representación vectorial de un token, texto u objeto semántico en un espacio numérico de muchas dimensiones.

```text
"perro"  → [0.12, -0.43, 0.87, ...]
"gato"   → [0.09, -0.39, 0.81, ...]
"banco"  → [0.55,  0.18, -0.22, ...]
```

La idea clave es que elementos con significado similar tienden a estar cerca en ese espacio vectorial.

---

## Del token al vector

Antes de que un Transformer procese texto, los tokens se convierten en vectores.

```mermaid
flowchart TD
    Texto["Texto"] --> Tokenizer["Tokenizer"]
    Tokenizer --> Tokens["Tokens / IDs"]
    Tokens --> Lookup["Embedding lookup"]
    Lookup --> Vectores["Vectores numéricos"]
    Vectores --> Transformer["Transformer"]
```

El modelo no procesa directamente la palabra `perro`. Procesa un vector que representa ese token dentro del espacio aprendido durante el entrenamiento.

---

## Similitud semántica

Los embeddings permiten comparar significado mediante distancia o similitud vectorial.

```text
sim("perro", "gato")      → alta
sim("perro", "automóvil") → baja
```

En sistemas reales esto se usa para responder preguntas como:

- ¿Qué documentos son más parecidos a esta consulta?
- ¿Qué mensajes anteriores son relevantes para esta sesión?
- ¿Qué fragmentos de código se parecen a este bug?

---

## Embeddings en RAG

Un pipeline RAG típico utiliza embeddings para indexar y recuperar información.

```mermaid
flowchart TD
    Documentos["Documentos"] --> Chunking["Chunking"]
    Chunking --> DocEmbeddings["Embeddings de documentos"]
    DocEmbeddings --> VectorDB["Vector DB"]

    Consulta["Consulta del usuario"] --> QueryEmbedding["Embedding de consulta"]
    QueryEmbedding --> Busqueda["Búsqueda semántica"]
    VectorDB --> Busqueda
    Busqueda --> Contexto["Contexto para el LLM"]
```

El LLM no “recuerda” los documentos. La aplicación los recupera usando embeddings y los inserta en el contexto.

---

## No todos los embeddings sirven para todo

Los embeddings dependen del modelo que los genera y del dominio para el que fueron entrenados.

| Caso de uso | Requisito |
|-------------|-----------|
| Búsqueda documental | Buena similitud semántica general |
| Código fuente | Modelo entrenado o ajustado para código |
| Textos legales | Sensibilidad a lenguaje jurídico |
| Multilingüe | Representaciones alineadas entre idiomas |

---

## Idea clave

> Un embedding no es el significado en sí mismo. Es una representación numérica útil para operar sobre significado.

Esta distinción evita pensar en los vectores como “conocimiento puro”. Son herramientas matemáticas con límites y sesgos.

---

## Buenas prácticas

- Usa embeddings del mismo modelo para indexar y consultar.
- Evalúa la calidad de recuperación con ejemplos reales del dominio.
- No mezcles embeddings de modelos distintos en el mismo índice sin una estrategia clara.
- Controla el tamaño de los chunks: afecta directamente a precisión, coste y recuperación.
- Reindexa cuando cambies de modelo de embeddings.

---

## Errores comunes

### Error 1
Creer que la búsqueda semántica siempre supera a la búsqueda exacta. En IDs, códigos, nombres de campos o errores técnicos, la búsqueda exacta puede ser mejor.

### Error 2
Usar embeddings genéricos para dominios altamente especializados sin evaluar resultados.

### Error 3
Pensar que un embedding elimina la necesidad de buen chunking. La calidad del fragmento indexado condiciona la calidad de la recuperación.

---

## 🤔 Preguntas para reflexionar

1. Si dos textos no comparten palabras, ¿cómo puede un sistema saber que hablan del mismo tema?
2. ¿Por qué cambiar el modelo de embeddings puede obligar a reconstruir todo un índice vectorial?
3. ¿Qué información se pierde cuando convertimos texto en un vector?

---

## Ejercicio

Toma cinco frases sobre temas distintos y ordénalas manualmente por similitud semántica. Después imagina cómo las agruparía un sistema basado en embeddings.

Reflexiona:

- ¿Qué frases son parecidas por vocabulario?
- ¿Qué frases son parecidas por significado aunque usen palabras distintas?
- ¿Dónde podría equivocarse un modelo de embeddings?

---

## Resumen

- Un embedding es una representación vectorial de significado.
- Los tokens se convierten en vectores antes de ser procesados por el Transformer.
- La similitud vectorial permite búsqueda semántica, RAG y memoria externa.
- La calidad de embeddings depende del modelo, dominio y estrategia de chunking.
- Los embeddings son herramientas de representación, no conocimiento perfecto.

---

## Próximo capítulo

**[06 — Attention](./06-Attention.md)**

Ahora que entendemos cómo se representan los tokens, necesitamos estudiar cómo el modelo relaciona esos vectores entre sí dentro del contexto.
