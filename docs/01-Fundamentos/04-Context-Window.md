# Context Window

## Objetivo

Comprender qué es la **context window**, cuáles son sus límites reales y cómo este concepto condiciona cada decisión de diseño en un sistema basado en LLMs: desde el diseño de prompts hasta la arquitectura de agentes.

---

## ¿Por qué este capítulo es importante?

La context window es posiblemente el **factor técnico más influyente** en el diseño de aplicaciones de AI Engineering.

Todo lo que el modelo puede "ver" en un momento dado cabe dentro de ella. Si algo no está en la context window, para el modelo simplemente **no existe**.

Esto impacta en:

- Cuánto historial de conversación puede recordar.
- Cuántos documentos puede analizar a la vez.
- Cuánto código puede revisar en una sola llamada.
- La arquitectura de los agentes que construyas.
- El coste por llamada.

---

## ¿Qué es la Context Window?

La **context window** (ventana de contexto) es el número máximo de tokens que un modelo puede procesar en una sola llamada: tanto de entrada como de salida combinados.

```mermaid
flowchart LR
    subgraph CW["Context Window máxima"]
        System["System Prompt"] --> Historial["Historial"]
        Historial --> Contexto["Contexto recuperado"]
        Contexto --> Prompt["Prompt actual"]
        Prompt --> Respuesta["Respuesta<br/>(tokens de salida)"]
    end

    Entrada["Tokens de entrada"] -. incluyen .-> System
    Respuesta -. cuenta dentro de .-> CW
```

> El modelo no tiene memoria persistente entre llamadas. Cada vez que haces una llamada, envías **todo el contexto relevante** dentro de esa ventana.

---

## Tamaños de context window en modelos actuales

| Modelo | Context Window |
|--------|----------------|
| GPT-3.5 Turbo | 16.000 tokens |
| GPT-4o | 128.000 tokens |
| Claude 3.5 Sonnet | 200.000 tokens |
| Claude 3 Opus | 200.000 tokens |
| Gemini 1.5 Pro | 1.000.000 tokens |
| Gemini 2.0 Flash | 1.000.000 tokens |
| LLaMA 3.1 (70B) | 128.000 tokens |

### Para hacértelo tangible

| Tamaño | Equivale aproximadamente a… |
|--------|------------------------------|
| 4.000 tokens | 3 páginas de texto |
| 16.000 tokens | Un capítulo de libro |
| 128.000 tokens | Una novela corta completa |
| 200.000 tokens | Dos novelas cortas |
| 1.000.000 tokens | Una novela extensa + todo su código fuente |

---

## Anatomía del contexto

Dentro de la context window conviven múltiples tipos de información. Administrar bien este espacio es una habilidad central del AI Engineer:

```mermaid
flowchart TD
    subgraph ContextoLLM["Anatomía del contexto"]
        System["System Prompt<br/>instrucciones, personalidad, restricciones"]
        Memoria["Memoria / contexto recuperado<br/>documentos, resultados de búsqueda"]
        Historial["Historial de conversación<br/>mensajes previos"]
        Prompt["Prompt actual<br/>pregunta o instrucción"]
        Respuesta["Respuesta<br/>tokens de salida"]
    end

    System --> Memoria --> Historial --> Prompt --> Respuesta
```

> Cada uno de estos bloques **compite por espacio** dentro del límite de la context window.

---

## El problema del "olvido"

Cuando la conversación supera la context window, hay que tomar una decisión: **qué descartar**.

Las estrategias más comunes son:

### 1. Truncamiento (sliding window)
Se eliminan los mensajes más antiguos y sólo se conservan los N tokens más recientes.

```mermaid
flowchart LR
    Antes["Antes:<br/>msg1 · msg2 · msg3 · msg4 · msg5 · prompt<br/>(excede el límite)"] --> Despues["Después:<br/>msg3 · msg4 · msg5 · prompt<br/>(msg1 y msg2 descartados)"]
```

⚠️ **Riesgo:** el modelo puede perder instrucciones importantes del inicio de la conversación.

### 2. Resumen progresivo
Los mensajes antiguos se resumen automáticamente antes de descartarlos.

```text
[msg1][msg2] → "El usuario pidió X y el asistente respondió Y" (resumen)
```

### 3. Memoria externa (RAG / Vector DB)
La información se almacena fuera del contexto y se recupera selectivamente cuando es relevante.

```text
Context Window actual:
[system prompt] + [fragmentos recuperados relevantes] + [prompt actual]
```

Esta técnica es la base de los sistemas **RAG (Retrieval-Augmented Generation)** que se estudiarán en módulos posteriores.

---

## Contexto largo ≠ mejor calidad: el problema "lost in the middle"

Un hallazgo importante de la investigación es que los LLMs no procesan todos los tokens de su contexto con igual atención.

```mermaid
flowchart LR
    Inicio["Inicio del contexto<br/>atención alta"] --> Medio["Mitad del contexto<br/>atención más débil"]
    Medio --> Final["Final del contexto<br/>atención alta"]

    Inicio:::high
    Final:::high
    Medio:::low

    classDef high fill:#d5f5e3,stroke:#1e8449,color:#0b3d20;
    classDef low fill:#fdebd0,stroke:#ca6f1e,color:#4a2500;
```

Los modelos tienden a prestar más atención al **principio** y al **final** del contexto, y menos atención a la información en el **medio**. Esto se conoce como el problema **"lost in the middle"**.

**Implicación práctica:** si tienes información crítica, ponla al principio o al final del contexto, nunca enterrada en el medio.

---

## Coste cuadrático de la atención (recordatorio)

Como vimos en el capítulo de arquitectura, el mecanismo de self-attention tiene un coste **cuadrático** con la longitud del contexto:

```text
Tokens de entrada: N
Operaciones de atención: O(N²)

128K tokens → ~16 mil millones de operaciones de atención
```

Esto significa que:
- Llenar la context window al máximo es posible, pero **muy caro y lento**.
- El diseño óptimo minimiza los tokens en el contexto sin sacrificar calidad.

---

## Context window en sistemas con Agentes

En arquitecturas de agentes, el problema se amplifica porque el agente necesita incluir en el contexto:

- Las instrucciones del sistema.
- El historial de acciones realizadas.
- Los resultados de las herramientas (Tools) invocadas.
- La tarea actual.

```mermaid
flowchart TD
    subgraph AgentContext["Context window de un agente (~11.700 tokens)"]
        System["System prompt del agente<br/>~500 tokens"]
        Tool1["Resultado Tool #1<br/>búsqueda web · ~2.000 tokens"]
        Tool2["Resultado Tool #2<br/>lectura de archivo · ~5.000 tokens"]
        Tool3["Resultado Tool #3<br/>ejecución de código · ~1.000 tokens"]
        Historial["Historial de pasos previos<br/>~3.000 tokens"]
        Tarea["Tarea actual<br/>~200 tokens"]
    end

    System --> Tool1 --> Tool2 --> Tool3 --> Historial --> Tarea
```

Un agente que realiza 10 pasos puede acumular fácilmente 100K tokens de contexto.

---

## Estrategias de diseño para gestionar el contexto

| Estrategia | Cuándo usarla |
|-----------|---------------|
| **Prompts concisos** | Siempre; cada token cuenta |
| **Truncamiento de historial** | Conversaciones simples sin dependencia de mensajes antiguos |
| **Resumen automático** | Conversaciones largas donde el contexto histórico importa |
| **RAG (recuperación externa)** | Cuando hay grandes volúmenes de información de referencia |
| **Compresión de outputs de Tools** | Cuando las herramientas devuelven respuestas muy largas |
| **Separación en múltiples llamadas** | Cuando una sola tarea excede el límite razonablemente |

---

## Analogía

Imagina que el modelo es un **consultor muy brillante** al que contratas por horas.

Cada vez que lo llamas, le entregas una **carpeta de documentos** con todo lo que necesita saber para responder tu pregunta. Esa carpeta tiene un límite de páginas (la context window).

- Si la carpeta supera el límite, tienes que decidir qué documentos dejar fuera.
- El consultor no tiene memoria de llamadas anteriores; cada llamada empieza desde cero.
- Si metes demasiados documentos en la carpeta, el consultor puede tardar más en revisarlos y puede pasar por alto información importante enterrada en el medio.

Tu trabajo como AI Engineer es **administrar esa carpeta** de forma inteligente.

---

## Buenas prácticas

- **Siempre mide** cuántos tokens consume tu system prompt, historial y contexto antes de ir a producción.
- **Pon la información más importante** al inicio o al final del contexto.
- **Comprime los resultados de Tools** antes de añadirlos al contexto cuando sean muy extensos.
- **Diseña para el caso límite**: ¿qué ocurre cuando el contexto está casi lleno?
- **No confundas context window larga con mejor rendimiento**: más contexto no siempre es mejor.

---

## Errores comunes

### Error 1
Asumir que con una context window de 128K tokens nunca habrá problemas de memoria. En agentes complejos, ese límite se alcanza antes de lo esperado.

### Error 2
Ignorar el fenómeno *"lost in the middle"*: colocar información crítica en el centro de un contexto muy largo y confiar en que el modelo la encontrará.

### Error 3
No calcular el coste de llenar el contexto. Un sistema que envía 100K tokens en cada llamada puede tener costes de producción muy elevados.

---

## Ejercicio

Diseña mentalmente (o sobre papel) el contexto para un asistente de code review que:

1. Revisa pull requests de un repositorio de código.
2. Conoce las convenciones del equipo.
3. Recuerda los comentarios de PRs anteriores del mismo autor.

Responde:

- ¿Qué bloques de información necesitas en el contexto?
- ¿Cuál es el bloque más costoso en tokens?
- ¿Qué harías si el PR tiene 2.000 líneas de código cambiadas y supera el límite?

---

## Resumen

- La **context window** es el número máximo de tokens (entrada + salida) que el modelo procesa en una sola llamada.
- El modelo **no tiene memoria** entre llamadas; todo el contexto relevante debe enviarse en cada llamada.
- El contexto incluye: system prompt, historial, memoria recuperada y el prompt actual.
- Existen tres estrategias principales para manejar el límite: **truncamiento**, **resumen** y **recuperación externa (RAG)**.
- El fenómeno **"lost in the middle"** implica que la información crítica debe estar al inicio o al final del contexto.
- El coste de la atención crece de forma **cuadrática**; un contexto más largo no siempre produce mejor calidad y sí produce mayor coste.
- Gestionar el contexto de forma eficiente es una de las habilidades más valiosas de un AI Engineer.

---

## Próximo capítulo

**[05 — Embeddings](./05-Embeddings.md)**

Ahora que entiendes el límite operativo del contexto, el siguiente paso es estudiar cómo el modelo representa significado internamente mediante vectores: los **embeddings**.

