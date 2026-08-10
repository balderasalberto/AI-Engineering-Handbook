# Construyendo el modelo mental de un AI Engineer

> *El objetivo del Bloque 1 no es memorizar términos. Es poder razonar sobre un sistema basado en IA de extremo a extremo.*

---

## Objetivo

Integrar los conceptos del módulo de Fundamentos en un único modelo mental: LLM, tokenizer, tokens, embeddings, transformer, attention, context window, inference, hallucinations y context engineering.

Esta sesión no introduce un concepto aislado nuevo. Su función es conectar los conceptos anteriores para que el lector pueda usarlos como herramienta de razonamiento arquitectónico.

---

## ¿Por qué esta sesión es importante?

Muchos cursos enseñan piezas sueltas:

- qué es un token;
- qué es un embedding;
- qué es la context window;
- qué es RAG;
- qué es un agente.

El problema aparece cuando el ingeniero tiene que diseñar un sistema real y decidir qué pieza usar, dónde ubicarla y qué trade-offs asumir.

Esta sesión transforma piezas en sistema.

---

## Modelo mental completo

```mermaid
flowchart TD
    Usuario["Usuario"] --> AppIn["Aplicación"]

    subgraph Construccion["Construcción de contexto"]
        System["System prompt"]
        Historial["Historial / memoria"]
        Documentos["Documentos recuperados"]
        Instruccion["Instrucción actual"]
    end

    AppIn --> Construccion
    Construccion --> Tokenizer["Tokenizer"]
    Tokenizer --> Tokens["Tokens / IDs"]
    Tokens --> Embeddings["Embeddings"]
    Embeddings --> Transformer["Transformer"]
    Transformer --> Attention["Attention"]
    Attention --> Inference["Inference"]
    Inference --> OutputTokens["Tokens de salida"]

    OutputTokens --> AppOut["Aplicación"]

    subgraph PostProceso["Post-proceso de la aplicación"]
        Valida["Valida"]
        Tools["Ejecuta tools si aplica"]
        Formatea["Formatea respuesta"]
    end

    AppOut --> PostProceso
    PostProceso --> Usuario
```

---

## Cadena de razonamiento de un AI Engineer

Cuando un sistema basado en LLM falla, no basta con “mejorar el prompt”. Hay que diagnosticar en qué capa ocurrió el problema.

| Síntoma | Pregunta de diagnóstico | Capa probable |
|---------|-------------------------|---------------|
| Respuesta inventada | ¿Había evidencia en el contexto? | Hallucinations / Context Engineering |
| Respuesta lenta | ¿Cuántos tokens de entrada y salida hay? | Tokenizer / Inference |
| Ignora información | ¿Dónde estaba ubicada en el contexto? | Context Window / Attention |
| No conoce un documento | ¿La aplicación lo recuperó e insertó? | RAG / Context Engineering |
| JSON inválido | ¿Hay restricciones de salida y validación? | Structured Outputs / Guardrails |
| Código incorrecto | ¿Se verificó con una tool o test? | Tools / Harness |

---

## De modelo a arquitectura

El paso de fundamentos a AI Engineering consiste en mover la responsabilidad correcta a la capa correcta.

```mermaid
flowchart LR
    Calculo["No pedir al LLM que calcule"] --> Tool["Usar una Tool"]
    Memoria["No pedir que recuerde todo"] --> Memory["Usar Memory / RAG"]
    Formato["No confiar en formato libre"] --> Structured["Usar Structured Outputs"]
    Intuicion["No confiar en intuición"] --> Evaluations["Usar Evaluations"]
    Implicitos["No dejar pasos implícitos"] --> Specs["Usar Specs / Harness"]
```

---

## Principios consolidados

### 1. El LLM no es la aplicación

Es un componente probabilístico dentro de un sistema mayor.

### 2. El contexto es la interfaz real

Lo que no entra en el contexto no existe para el modelo durante esa llamada.

### 3. Los tokens son el recurso operativo

Coste, latencia y límites se miden en tokens.

### 4. La verdad necesita grounding

El modelo puede generar lenguaje plausible; la aplicación debe aportar evidencia.

### 5. Las acciones pertenecen a la aplicación

El modelo puede proponer o solicitar acciones; la aplicación decide, ejecuta y valida.

---

## Ejercicio de integración

Analiza un asistente de IA que ayuda a revisar código en pull requests.

Describe, capa por capa:

1. Qué recibe el usuario.
2. Qué contexto construye la aplicación.
3. Qué información se tokeniza.
4. Qué partes podrían beneficiarse de embeddings.
5. Qué límites impone la context window.
6. Dónde puede aparecer una alucinación.
7. Qué tools serían necesarias.
8. Qué habría que evaluar antes de producción.

---

## Resultado esperado

Al terminar esta sesión deberías poder explicar cualquier sistema basado en LLM usando esta frase:

> Una aplicación construye contexto, llama a un modelo que predice tokens, interpreta la salida y coordina componentes externos para producir un resultado útil y verificable.

Si puedes razonar con esa frase, estás listo para avanzar hacia Tools y Agents.

---

## Resumen

- El Bloque 1 construye un modelo mental, no una lista de definiciones.
- Cada concepto tiene una función dentro del sistema completo.
- Diagnosticar fallos requiere ubicar el problema en la capa correcta.
- La aplicación, no el modelo, es responsable de memoria, herramientas, validación y control.
- Este cierre prepara el salto hacia sistemas con acciones externas y comportamiento multi-step.

---

## Siguiente bloque

El siguiente paso natural es estudiar **Tools** y **Agents**: cómo permitir que un sistema basado en LLM interactúe con el mundo exterior de forma controlada, observable y evaluable.
