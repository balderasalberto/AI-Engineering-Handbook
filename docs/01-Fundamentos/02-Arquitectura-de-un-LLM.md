# Arquitectura de un LLM

## Objetivo

Comprender la arquitectura interna de un **Large Language Model** al nivel que necesita un ingeniero de software: sin matemáticas avanzadas, pero con suficiente profundidad para tomar decisiones de diseño informadas cuando construyas aplicaciones basadas en IA.

---

## ¿Por qué este capítulo es importante?

No necesitas implementar un transformer desde cero para ser un buen AI Engineer. Sin embargo, entender sus piezas fundamentales te ayudará a responder preguntas prácticas como:

- ¿Por qué el modelo "olvida" lo que dijiste hace muchos mensajes?
- ¿Por qué algunos modelos son más rápidos que otros?
- ¿Qué significa que un modelo tenga 7B, 70B o 405B parámetros?
- ¿Por qué aumentar el contexto tiene un coste computacional no lineal?

---

## El Transformer: la arquitectura base

Todos los LLMs modernos (GPT-4, Claude, Gemini, LLaMA, Mistral) están construidos sobre la misma arquitectura fundamental: el **Transformer**, presentada en el paper *"Attention Is All You Need"* (Vaswani et al., 2017).

```mermaid
flowchart TD
    Entrada["Entrada<br/>(texto)"] --> Tokenizacion["Tokenización"]
    Tokenizacion --> Embeddings["Embeddings<br/>(tokens → vectores)"]
    Embeddings --> Transformer

    subgraph Transformer["Bloque Transformer x N"]
        Attention["Self-Attention"] --> FFN["Feed-Forward NN"]
    end

    Transformer --> Salida["Salida<br/>(distribución sobre vocabulario)"]
    Salida --> Token["Token generado"]
```

---

## Los tres conceptos clave

### 1. Embeddings

Un **embedding** es la representación numérica de un token: un vector de cientos o miles de dimensiones.

La propiedad más importante de los embeddings es que **tokens semánticamente similares tienen vectores cercanos** en ese espacio dimensional.

```text
"rey"    → [0.82, -0.14, 0.56, ...]
"reina"  → [0.79, -0.11, 0.61, ...]   ← cercano a "rey"
"código" → [-0.33, 0.77, -0.12, ...]  ← lejano a ambos
```

Esto es lo que permite al modelo entender relaciones semánticas sin haber sido programado explícitamente para ello.

---

### 2. Self-Attention (Atención)

El mecanismo de **self-attention** es el corazón del transformer. Permite que cada token "preste atención" a todos los demás tokens del contexto para determinar cuáles son más relevantes.

```mermaid
flowchart LR
    Banco["Token: banco"] --> Pregunta{"¿Qué significa aquí?"}
    Peces["Token: peces"] --> Pregunta
    Pregunta --> Rio["Orilla / entorno acuático"]
    Pregunta -. descarta .-> Finanzas["Institución financiera"]
```

El mecanismo de atención resuelve esta ambigüedad analizando la relación entre "banco" y el resto de palabras en el contexto, especialmente "peces".

**Por qué importa para ti como ingeniero:**

> El coste computacional de la atención crece de forma **cuadrática** con la longitud del contexto. Duplicar el contexto no duplica el coste, lo cuadruplica. Esto explica por qué los contextos muy largos son más lentos y caros.

---

### 3. Capas y Parámetros

Cada bloque transformer se apila N veces. Cuantas más capas y cuanto mayor es la dimensión de los vectores internos, más **parámetros** tiene el modelo.

| Modelo | Parámetros aprox. | Uso típico |
|--------|-------------------|------------|
| Pequeño (ej. Phi-3-mini) | 3–7B | Dispositivos edge, inferencia local |
| Mediano (ej. LLaMA 3 8B) | 8B | Uso general con GPU moderada |
| Grande (ej. GPT-4 class) | ~70–200B+ | Tareas complejas, razonamiento avanzado |

> Un **parámetro** es simplemente un número (peso) que el modelo aprendió durante el entrenamiento. El "conocimiento" del modelo está distribuido en esos miles de millones de números.

---

## Decoder-only: el modelo que genera texto

Los LLMs actuales de generación de texto (GPT, LLaMA, Claude, Gemini) utilizan una arquitectura **decoder-only**.

Esto significa que el modelo sólo puede ver los tokens anteriores al que está generando, nunca los futuros. Es la razón por la que la generación es **autoregresiva**: cada token depende de todos los anteriores.

```mermaid
flowchart LR
    T1["T1: La"] --> T6["T6: París"]
    T2["T2: capital"] --> T6
    T3["T3: de"] --> T6
    T4["T4: Francia"] --> T6
    T5["T5: es"] --> T6
    T6 --> Nota["Generado usando sólo tokens anteriores"]
```

---

## Lo que ocurre durante el entrenamiento vs. la inferencia

Como ingeniero, trabajarás casi siempre en la fase de **inferencia**: el modelo ya está entrenado y tú le envías un prompt.

| Fase | ¿Qué ocurre? | ¿Quién lo hace? |
|------|-------------|-----------------|
| **Pre-entrenamiento** | El modelo aprende patrones de lenguaje de billones de tokens | El laboratorio de IA (OpenAI, Anthropic, Meta…) |
| **Fine-tuning** | El modelo se ajusta para un comportamiento específico | Laboratorio o empresa |
| **Inferencia** | El modelo genera respuestas a partir de prompts | Tú, el AI Engineer |

---

## Analogía

Imagina el transformer como una **sala de reunión con N rondas de discusión**.

En cada ronda (capa), cada participante (token) puede escuchar a todos los demás y actualizar su propia comprensión. Después de N rondas, el participante que está en turno de hablar (el siguiente token) emite su voto más informado.

Cuantas más rondas (capas) y cuantos más participantes (dimensiones), más sofisticada es la comprensión resultante, pero también más tiempo y recursos se consumen.

---

## Buenas prácticas

- Usa modelos **más pequeños** cuando la tarea es sencilla y necesitas velocidad o coste reducido.
- Considera la **arquitectura del modelo** antes de elegirlo: no todos sirven para todo.
- Ten siempre presente el coste cuadrático de la atención al diseñar sistemas con contextos largos.

---

## Errores comunes

### Error 1
Asumir que un modelo con más parámetros siempre produce mejores resultados. Para muchas tareas específicas, un modelo más pequeño bien ajustado supera a uno grande generalista.

### Error 2
Pensar que el modelo "razona" como un humano. El transformer aplica operaciones matriciales sobre vectores; no tiene comprensión consciente.

### Error 3
Ignorar la latencia generada por contextos muy largos. Diseñar sin tener en cuenta el coste cuadrático de la atención puede arruinar la experiencia del usuario.

---

## Ejercicio

Elige un modelo de la plataforma que uses habitualmente (OpenAI, Anthropic, Google, etc.) y busca en su documentación:

1. ¿Cuántos parámetros tiene aproximadamente?
2. ¿Cuál es su context window máximo?
3. ¿Cuál es su coste por millón de tokens de entrada vs. salida?

Reflexiona: ¿por qué los tokens de salida suelen ser más caros que los de entrada?

---

## Resumen

- Los LLMs modernos se basan en la arquitectura **Transformer**.
- Los **embeddings** convierten tokens en vectores numéricos con significado semántico.
- El mecanismo de **self-attention** permite al modelo relacionar tokens entre sí dentro del contexto.
- El coste de la atención crece **cuadráticamente** con la longitud del contexto.
- Los LLMs generativos son **decoder-only** y generan tokens de forma autoregresiva.
- Los **parámetros** son los pesos aprendidos durante el entrenamiento; su cantidad determina la capacidad del modelo.

---

## Próximo capítulo

**03 — Tokenizer y Tokens**

Ahora que sabes cómo el modelo procesa internamente el texto, es momento de entender la unidad básica con la que trabaja: el **token**. Descubrirás por qué "token" no equivale a "palabra" y cómo esto afecta directamente al coste, la velocidad y la calidad de tus aplicaciones.

