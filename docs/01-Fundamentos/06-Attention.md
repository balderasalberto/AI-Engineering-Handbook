# Attention

> *La atención es el mecanismo que permite que un token deje de ser una pieza aislada y empiece a interpretarse en relación con los demás.*

---

## Objetivo

Comprender qué es el mecanismo de **attention**, por qué es central en la arquitectura Transformer y cómo condiciona el coste, la latencia y el comportamiento de los LLMs con contextos largos.

---

## ¿Por qué este capítulo es importante?

Cuando un modelo interpreta una frase, cada token necesita información de otros tokens. La palabra `banco` no significa lo mismo en:

```text
Me senté en el banco del parque.
El banco aprobó el préstamo.
```

La atención permite resolver estas dependencias usando el contexto.

---

## Definición

**Attention** es un mecanismo que calcula cuánto debe influir cada token del contexto sobre otro token durante el procesamiento interno del modelo.

De forma simplificada:

```mermaid
flowchart TD
    Token["Token actual"] --> Comparacion["Compara con otros tokens del contexto"]
    Comparacion --> Pesos["Asigna pesos de relevancia"]
    Pesos --> Representacion["Construye una representación contextualizada"]
```

---

## Self-attention

En un Transformer, el mecanismo más importante es **self-attention**: cada token atiende a otros tokens de la misma secuencia.

```mermaid
flowchart LR
    Banco["banco"] -->|attention| Peces["peces"]
    Frase["El banco estaba lleno de peces"] -. contexto .-> Banco
    Frase -. contexto .-> Peces
```

El token `banco` puede recibir más peso de `peces` que de otras palabras, ayudando al modelo a inferir que probablemente se habla de una orilla o zona acuática, no de una institución financiera.

---

## Queries, Keys y Values

Aunque no necesitamos implementar attention desde cero, conviene conocer sus tres piezas conceptuales:

| Componente | Rol |
|------------|-----|
| Query | Lo que un token está buscando |
| Key | Lo que cada token ofrece para ser encontrado |
| Value | La información que se incorpora si el token resulta relevante |

```mermaid
flowchart TD
    Query["Query<br/>(token A)"] --> Comparacion["Compara con Keys<br/>(tokens B, C, D)"]
    Comparacion --> Pesos["Pesos de atención"]
    Values["Values<br/>(información de B, C, D)"] --> Combinacion["Combinación ponderada"]
    Pesos --> Combinacion
    Combinacion --> Representacion["Nueva representación del token A"]
```

---

## Coste cuadrático

La atención compara tokens entre sí. Si hay `N` tokens, el número de relaciones posibles crece aproximadamente como `N²`.

```text
1.000 tokens  → ~1.000.000 relaciones
10.000 tokens → ~100.000.000 relaciones
```

Esto explica por qué los contextos largos son caros y por qué la context window no debe llenarse sin criterio.

---

## Attention no es memoria

Attention opera sobre el contexto que ya está presente en la llamada. No recupera información externa ni recuerda conversaciones pasadas por sí misma.

> Si algo no está en la context window, el mecanismo de atención no puede utilizarlo.

---

## Idea clave

> Attention permite relacionar tokens dentro del contexto; no añade información que no esté en el contexto.

Esta idea será esencial para entender RAG, memoria externa y agentes.

---

## Buenas prácticas

- Mantén el contexto relevante y compacto.
- Coloca información crítica en posiciones visibles, especialmente al inicio o al final.
- Evita insertar grandes bloques irrelevantes “por si acaso”.
- Recuerda que más contexto aumenta coste y no garantiza mejor atención.

---

## Errores comunes

### Error 1
Creer que attention equivale a razonamiento humano. Es una operación matemática sobre representaciones vectoriales.

### Error 2
Pensar que el modelo atiende perfectamente a todo el contexto. En contextos largos puede degradarse la recuperación de información, especialmente en el medio.

### Error 3
Usar contextos enormes para compensar mala selección de información.

---

## 🤔 Preguntas para reflexionar

1. Si attention compara tokens entre sí, ¿qué ocurre cuando el contexto crece demasiado?
2. ¿Por qué la posición de la información dentro del prompt puede afectar la respuesta?
3. ¿Qué diferencia hay entre “prestar atención” y “recordar”?

---

## Ejercicio

Toma esta frase:

```text
El programador revisó la clase porque tenía un error.
```

Identifica a qué podría referirse `tenía` y qué tokens ayudarían al modelo a resolver la ambigüedad.

---

## Resumen

- Attention pondera la relevancia entre tokens del contexto.
- Self-attention permite que cada token se contextualice con los demás.
- Queries, Keys y Values son la base conceptual del mecanismo.
- El coste de attention crece de forma cuadrática con el número de tokens.
- Attention no es memoria: sólo opera sobre lo que está en la context window.

---

## Próximo capítulo

**[07 — Inference](./07-Inference.md)**

Después de entender cómo el modelo relaciona tokens, veremos cómo genera respuestas en tiempo de ejecución.
