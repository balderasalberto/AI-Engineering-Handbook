# Inference

> *En producción no entrenamos el modelo: lo interrogamos. Esa fase se llama inferencia.*

---

## Objetivo

Comprender qué ocurre durante la **inferencia** de un LLM: cómo el modelo recibe contexto, calcula probabilidades, selecciona tokens y genera una respuesta completa token a token.

---

## ¿Por qué este capítulo es importante?

La inferencia es la fase que afecta directamente a la experiencia del usuario y al coste operativo:

- latencia;
- coste por token;
- variabilidad de respuestas;
- streaming;
- límites de salida;
- calidad percibida.

Un AI Engineer diseña sistemas que llaman modelos en producción. Por tanto, necesita entender la inferencia como un proceso operativo, no como una caja negra.

---

## Entrenamiento vs inferencia

| Fase | Qué ocurre | Quién suele ejecutarla |
|------|------------|------------------------|
| Entrenamiento | El modelo aprende pesos a partir de grandes corpus | Laboratorios de IA |
| Fine-tuning | El modelo se ajusta a un dominio o comportamiento | Proveedor o equipo especializado |
| Inferencia | El modelo genera tokens a partir de un contexto | Aplicaciones en producción |

En este handbook trabajaremos principalmente sobre inferencia.

---

## Flujo básico de inferencia

```mermaid
flowchart TD
    Prompt["Prompt + contexto"] --> Tokenizacion["Tokenización"]
    Tokenizacion --> Forward["Forward pass del modelo"]
    Forward --> Probabilidad["Distribución de probabilidad"]
    Probabilidad --> Seleccion["Selección del siguiente token"]
    Seleccion --> Contexto["Se añade el token al contexto"]
    Contexto --> Condicion{"¿Finalizó la generación?"}
    Condicion -->|no| Forward
    Condicion -->|sí| Respuesta["Respuesta final"]
```

---

## Logits y probabilidades

En cada paso, el modelo produce una puntuación para cada token posible del vocabulario. A estas puntuaciones se les suele llamar **logits**.

```text
Token candidato | Score aproximado
----------------|-----------------
"París"         | 8.2
"Londres"       | 3.1
"Madrid"        | 2.7
```

Después, esos scores se convierten en probabilidades y el sistema elige el siguiente token según la estrategia de decoding.

---

## Decoding

El decoding define cómo se selecciona el siguiente token.

| Estrategia | Comportamiento |
|------------|----------------|
| Greedy | Elige siempre el token más probable |
| Sampling | Elige según distribución de probabilidad |
| Temperature | Controla aleatoriedad de la distribución |
| Top-p | Limita la selección a tokens acumulando cierta probabilidad |

---

## Temperatura

La temperatura controla cuán conservadora o creativa será la generación.

```text
Temperatura baja → respuestas más estables y predecibles
Temperatura alta → respuestas más variadas y creativas
```

En sistemas de producción que requieren consistencia, una temperatura baja suele ser preferible.

---

## Latencia

La latencia de una llamada depende de dos fases:

```text
Prefill: procesar tokens de entrada
Decode: generar tokens de salida uno a uno
```

Los tokens de salida suelen dominar la latencia porque no pueden generarse todos simultáneamente: cada token depende de los anteriores.

---

## Streaming

El streaming permite enviar tokens al usuario a medida que se generan.

No reduce necesariamente el tiempo total de generación, pero mejora la percepción de velocidad.

```mermaid
sequenceDiagram
    participant Modelo
    participant Usuario

    Modelo->>Usuario: Token 1
    Modelo->>Usuario: Token 2
    Modelo->>Usuario: Token 3
    Note over Usuario: La respuesta aparece parcialmente en tiempo real
```

---

## Idea clave

> La inferencia no produce una respuesta completa de golpe. Produce una secuencia de decisiones token a token.

Esto explica tanto la potencia como la fragilidad de los LLMs.

---

## Buenas prácticas

- Limita los tokens de salida máximos según el caso de uso.
- Usa temperatura baja para tareas deterministas o críticas.
- Usa streaming en interfaces conversacionales.
- Mide latencia separando tokens de entrada y salida.
- No envíes contexto innecesario: aumenta el prefill y el coste.

---

## Errores comunes

### Error 1
Pensar que el modelo “piensa” toda la respuesta antes de escribirla. La genera secuencialmente.

### Error 2
Usar temperatura alta en tareas que requieren precisión o formato estable.

### Error 3
Ignorar el coste de los tokens de salida. Suelen ser más caros y más lentos que los de entrada.

---

## 🤔 Preguntas para reflexionar

1. ¿Por qué dos llamadas con el mismo prompt pueden devolver respuestas distintas?
2. ¿Por qué limitar la salida puede mejorar coste y latencia?
3. ¿Qué riesgos aparecen si usamos temperatura alta para generar JSON?

---

## Ejercicio

Diseña dos configuraciones de inferencia para el mismo modelo:

1. Un asistente creativo para brainstorming.
2. Un extractor de datos que debe devolver JSON válido.

Define temperatura, longitud máxima de salida y si usarías streaming.

---

## Resumen

- Inferencia es la fase en la que un modelo ya entrenado genera respuestas.
- El modelo genera tokens secuencialmente.
- Decoding, temperature y top-p controlan la selección de tokens.
- La latencia depende de entrada, salida y estrategia de generación.
- Streaming mejora percepción de velocidad, no necesariamente el coste total.

---

## Próximo capítulo

**[08 — Hallucinations](./08-Hallucinations.md)**

Ahora que sabemos cómo se generan tokens, podemos entender por qué a veces el modelo produce respuestas plausibles pero falsas.
