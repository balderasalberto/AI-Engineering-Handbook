# Tokenizer y Tokens

## Objetivo

Entender qué es un **token**, cómo funciona el proceso de tokenización y por qué este concepto impacta directamente en el **coste**, la **velocidad**, los **límites de memoria** y la **calidad** de cualquier sistema basado en LLMs.

---

## ¿Por qué este capítulo es importante?

Un error muy común entre quienes empiezan a trabajar con LLMs es pensar en términos de "palabras" o "caracteres". Los modelos no piensan así.

Comprender cómo se tokeniza el texto te permitirá:

- Estimar correctamente el coste de una llamada a la API.
- Entender por qué ciertos prompts consumen más tokens de lo esperado.
- Diagnosticar comportamientos extraños del modelo con números, fechas o código.
- Diseñar prompts y contextos más eficientes.

---

## ¿Qué es un token?

Un **token** es la unidad mínima de texto que un LLM puede procesar. No es una palabra, no es un carácter: es un **fragmento de texto** que el tokenizador decide tratar como una unidad.

```text
Texto original:  "Inteligencia artificial"
Tokenización:    ["Intel", "igencia", " artific", "ial"]
Número de tokens: 4
```

> El modelo nunca ve texto plano. Sólo ve **secuencias de IDs numéricos**, uno por cada token.

---

## Cómo funciona el Tokenizer

El proceso de tokenización ocurre antes de que el texto llegue al modelo:

```mermaid
flowchart TD
    Texto["Texto plano"] --> Tokenizer["Tokenizer<br/>(divide el texto en tokens)"]
    Tokenizer --> IDs["IDs numéricos<br/>[ID, ID, ID, ...]"]
    IDs --> LLM["LLM<br/>(procesa IDs, no texto plano)"]
```

El algoritmo más utilizado en LLMs modernos es **Byte Pair Encoding (BPE)**. Su lógica es:

1. Comienza con caracteres individuales como tokens.
2. Fusiona los pares de tokens más frecuentes en el corpus de entrenamiento.
3. Repite el proceso hasta alcanzar el tamaño de vocabulario deseado (típicamente 32.000–100.000 tokens).

El resultado es un vocabulario donde las palabras comunes son un único token, y las palabras raras se dividen en subpalabras.

---

## Reglas prácticas de tokenización

### Palabras comunes → 1 token

```text
"the"     → 1 token
"hello"   → 1 token
"código"  → 1 token (en modelos entrenados con suficiente español)
```

### Palabras largas o raras → varios tokens

```text
"tokenization"     → ["token", "ization"]           → 2 tokens
"superinteligencia"→ ["super", "intel", "igencia"]  → 3 tokens
"GPT-4"            → ["G", "PT", "-", "4"]          → 4 tokens
```

### Números → sorpresas

```text
"2024"    → puede ser 1 o varios tokens según el modelo
"1.000,00"→ ["1", ".", "000", ",", "00"]             → 5 tokens
```

> ⚠️ Los números son uno de los casos donde los LLMs cometen más errores. El modelo opera sobre tokens, no sobre valores numéricos. No "suma" 1+1 como una calculadora; predice qué token sigue a esa secuencia.

### Espacios y mayúsculas

```text
"Hello"  ≠  " Hello"   ← el espacio inicial puede generar un token distinto
"hello"  ≠  "Hello"    ← la capitalización afecta la tokenización
```

---

## Impacto en coste

Las APIs de LLMs cobran por token, no por palabra ni por carácter.

```text
Coste = (tokens de entrada + tokens de salida) × precio por token
```

### Ejemplo real (estimado)

| Escenario | Tokens aprox. | Coste aprox. (GPT-4 class) |
|-----------|---------------|---------------------------|
| Prompt corto + respuesta corta | 200 | ~$0.002 |
| Prompt con contexto largo (5 documentos) | 8.000 | ~$0.08 |
| Sesión de agente con múltiples herramientas | 50.000 | ~$0.50 |
| Pipeline nocturno procesando 1M de registros | 10.000.000 | ~$100 |

> Optimizar tokens no es premature optimization: en pipelines de producción puede suponer **miles de dólares** de diferencia.

---

## Impacto en velocidad

La velocidad de generación de un LLM se mide en **tokens por segundo**. Cuantos más tokens haya en el contexto y en la respuesta, más tarda el sistema en responder.

```text
Latencia total ≈ (tokens de entrada × coste de prefill)
              + (tokens de salida × coste de generación)
```

Los tokens de salida son generalmente más lentos que los de entrada porque deben generarse **uno a uno** de forma autoregresiva.

---

## Impacto en calidad

El modelo ve todo en términos de tokens. Esto tiene consecuencias directas en la calidad:

### Aritmética básica
El modelo no calcula; predice. Por eso falla con operaciones sobre números grandes o con muchos decimales. La solución es usar una **Tool** (calculadora, código ejecutable).

### Deletreo y caracteres
El modelo no "ve" las letras de una palabra; ve el token completo. Preguntar "¿cuántas letras tiene 'strawberry'?" es famoso por confundir a los modelos porque la palabra puede tokenizarse como `["straw", "berry"]`.

### Idiomas no occidentales
Los idiomas con escrituras no latinas (chino, árabe, japonés) suelen consumir más tokens por carácter porque los modelos entrenados mayoritariamente en inglés tienen menos tokens dedicados a esos scripts.

---

## Vocabulario del tokenizer

Cada familia de modelos tiene su propio tokenizer con su propio vocabulario:

| Modelo | Tokenizer | Tamaño vocabulario |
|--------|-----------|-------------------|
| GPT-4 / GPT-3.5 | tiktoken (cl100k) | ~100.000 tokens |
| LLaMA 2 | SentencePiece | ~32.000 tokens |
| LLaMA 3 | tiktoken (llama3) | ~128.000 tokens |
| Claude | Anthropic tokenizer | ~100.000 tokens |

> ⚠️ No puedes reutilizar el conteo de tokens de un modelo en otro. Usa siempre el tokenizer del modelo que estás usando.

---

## Herramientas para contar tokens

Antes de enviar un prompt a producción, conviene estimar su coste:

- **OpenAI:** librería `tiktoken` (Python)
- **Anthropic:** `anthropic.count_tokens()`
- **Online:** [platform.openai.com/tokenizer](https://platform.openai.com/tokenizer)

```python
# Ejemplo con tiktoken (OpenAI)
import tiktoken

enc = tiktoken.encoding_for_model("gpt-4o")
tokens = enc.encode("Hola, ¿cómo estás?")

print(f"Tokens: {len(tokens)}")   # → 7
print(f"IDs: {tokens}")           # → [15339, 11, 1980, 34871, 78, 35534, 30]
```

---

## Analogía

Imagina que el tokenizer es como un **diccionario de abreviaturas** que comparte el modelo contigo.

Cuando escribes "inteligencia artificial", el tokenizer consulta su diccionario y lo convierte en una secuencia de códigos numéricos que el modelo entiende. Cuando el modelo responde, hace el proceso inverso: convierte códigos en texto.

Si usas palabras que no están en el diccionario (términos muy técnicos, palabras inventadas, idiomas raros), el tokenizer las descompone en piezas más pequeñas que sí conoce, pero el modelo las procesará con menos "fluidez".

---

## Buenas prácticas

- **Usa palabras comunes y claras** en tus prompts; los términos raros consumen más tokens y el modelo los maneja peor.
- **Evita formateo innecesario** (espacios extra, saltos de línea superfluos): son tokens que pagas sin beneficio.
- **Para operaciones numéricas**, delega siempre en una Tool; no confíes en la aritmética nativa del modelo.
- **Mide antes de optimizar**: usa las herramientas de conteo de tokens en tus prompts más frecuentes.

---

## Errores comunes

### Error 1
Calcular el coste de una API en función del número de palabras. La relación entre palabras y tokens es variable y depende del idioma, el modelo y el contenido.

### Error 2
Asumir que el mismo texto tiene el mismo número de tokens en todos los modelos. Cada modelo tiene su propio tokenizer.

### Error 3
No contabilizar los tokens del **system prompt** y del historial de mensajes previos. En una conversación larga, el contexto acumulado puede ser la mayor fuente de coste.

---

## Ejercicio

Copia el siguiente texto en el [tokenizer de OpenAI](https://platform.openai.com/tokenizer) y responde:

```
La inteligencia artificial generativa está transformando la forma
en que los ingenieros de software construyen productos digitales.
```

1. ¿Cuántos tokens tiene ese párrafo?
2. ¿Cuántos tokens tiene si lo escribes en inglés?
3. ¿Qué concluyes sobre el coste de trabajar en español vs. inglés?

---

## Resumen

- Un **token** es un fragmento de texto, no una palabra ni un carácter.
- El **tokenizer** convierte texto plano en IDs numéricos antes de que llegue al modelo.
- El algoritmo **BPE** divide palabras poco frecuentes en subpalabras.
- Las APIs cobran por token; optimizar tokens impacta directamente en el **coste**.
- Los tokens de salida son más costosos y lentos que los de entrada (generación autoregresiva).
- Los modelos **no razonan sobre números**; operan sobre tokens que representan fragmentos numéricos.
- Cada modelo tiene su propio tokenizer; los conteos no son intercambiables.

---

## Próximo capítulo

**04 — Context Window**

Ya sabes qué es un token. Ahora veremos cuántos tokens puede manejar un modelo a la vez, qué ocurre cuando te acercas al límite y cómo este límite condiciona el diseño de cualquier aplicación de AI Engineering.

