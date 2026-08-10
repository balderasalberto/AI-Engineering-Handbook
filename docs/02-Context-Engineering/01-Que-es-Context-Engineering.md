# ¿Qué es Context Engineering?

> El modelo no responde a la realidad. Responde al contexto que le entregas.

## Objetivo

Comprender qué es **Context Engineering**, por qué es una disciplina central del AI Engineering y cómo se diferencia de escribir prompts aislados.

Al finalizar este capítulo deberías poder explicar por qué una aplicación basada en LLMs no se diseña únicamente eligiendo un modelo, sino diseñando el **paquete completo de información** que ese modelo recibe en cada llamada.

---

## ¿Por qué este capítulo es importante?

Un LLM no tiene acceso directo a tu base de datos, tus documentos, tus reglas de negocio, tu historial completo ni tus intenciones implícitas.

En cada llamada, el modelo solo puede usar:

- lo que aprendió durante entrenamiento;
- lo que cabe en la context window actual;
- las instrucciones que recibe;
- los resultados de herramientas o recuperación que tú insertas en el contexto.

Si el contexto está mal diseñado, el modelo completará huecos con patrones plausibles. Desde fuera eso se percibe como alucinación, inconsistencia o mala calidad. Desde ingeniería, muchas veces es simplemente **falta de contexto operativo**.

---

## Definición

> **Context Engineering** es la disciplina de diseñar, construir, ordenar, comprimir, recuperar y evaluar la información que se entrega a un LLM para una tarea concreta.

No es una técnica única. Es una capa de arquitectura que combina:

| Área | Pregunta de diseño |
|------|--------------------|
| Instrucciones | ¿Qué debe hacer el modelo y bajo qué restricciones? |
| Datos | ¿Qué hechos necesita para responder correctamente? |
| Historial | ¿Qué parte de la conversación sigue siendo relevante? |
| Memoria | ¿Qué información persistente debe recuperarse? |
| Herramientas | ¿Qué resultados externos deben incluirse? |
| Formato | ¿Cómo debe estructurarse la entrada y la salida? |
| Presupuesto | ¿Cuántos tokens podemos gastar sin romper coste o latencia? |
| Evaluación | ¿Cómo sabremos si el contexto fue suficiente? |

---

## El modelo mental correcto

Un sistema LLM puede verse como una función aproximada:

```text
respuesta = modelo(contexto)
```

Pero en una aplicación real, el contexto no es un string escrito a mano. Es un ensamblado dinámico:

```text
contexto = system_prompt
         + políticas
         + historial relevante
         + memoria recuperada
         + documentos recuperados
         + resultados de tools
         + input actual del usuario
         + contrato de salida
```

El trabajo del AI Engineer es diseñar ese ensamblado.

```mermaid
flowchart LR
    Usuario["Input del usuario"] --> Orquestador["Constructor de contexto"]
    Politicas["Políticas / system prompt"] --> Orquestador
    Historial["Historial filtrado"] --> Orquestador
    RAG["Contexto recuperado"] --> Orquestador
    Tools["Resultados de herramientas"] --> Orquestador
    Orquestador --> LLM["LLM"]
    LLM --> Respuesta["Respuesta"]
```

---

## Context Engineering no es meter más texto

Una reacción común ante respuestas incorrectas es añadir más instrucciones, más ejemplos y más documentos. Eso puede funcionar temporalmente, pero no escala.

Más contexto implica:

- mayor coste;
- mayor latencia;
- más ruido;
- más riesgo de contradicciones;
- más probabilidad de que información crítica quede diluida;
- mayor dificultad para depurar fallos.

La pregunta no es *¿cuánto contexto puedo meter?* sino:

> *¿Cuál es el contexto mínimo suficiente para resolver esta tarea con confianza?*

---

## Señales de mal contexto

Un sistema suele tener problemas de Context Engineering cuando observas:

| Síntoma | Causa probable |
|---------|----------------|
| Respuestas correctas en ejemplos simples pero frágiles en producción | Contexto incompleto o no representativo |
| El modelo ignora reglas importantes | Instrucciones débiles, contradictorias o enterradas |
| Respuestas largas pero poco precisas | Exceso de contexto irrelevante |
| Alucinaciones sobre documentos | Falta de grounding o recuperación deficiente |
| Conversaciones largas pierden decisiones previas | Historial sin resumen ni memoria estructurada |
| Coste creciente sin mejora de calidad | Presupuesto de contexto sin control |
| Cambiar una frase del prompt rompe el comportamiento | Diseño acoplado al wording, no a una arquitectura de contexto |

---

## Trade-offs principales

Context Engineering siempre implica compromisos.

| Decisión | Beneficio | Riesgo |
|----------|-----------|--------|
| Añadir más documentos | Mayor cobertura factual | Ruido, coste y lost-in-the-middle |
| Resumir historial | Menos tokens | Pérdida de detalles críticos |
| Recuperar con embeddings | Escala a grandes corpus | Puede traer fragmentos semánticamente cercanos pero insuficientes |
| Usar instrucciones estrictas | Mayor control | Menor flexibilidad ante casos ambiguos |
| Forzar formato estructurado | Más fácil de parsear | Puede ocultar incertidumbre o matices |
| Mantener memoria persistente | Mejor continuidad | Riesgo de información obsoleta o incorrecta |

Un buen diseño no elimina los trade-offs. Los hace explícitos.

---

## Analogía: preparar un caso para un experto

Imagina que contratas a un experto para decidir un caso en cinco minutos. No le entregas toda la historia de la empresa, todos los emails y todos los documentos legales sin ordenar.

Le preparas un expediente:

- objetivo de la decisión;
- reglas aplicables;
- hechos relevantes;
- evidencias;
- restricciones;
- preguntas abiertas;
- formato esperado de la respuesta.

Context Engineering es preparar ese expediente para el modelo.

---

## Buenas prácticas

- Diseña el contexto como una estructura, no como un bloque de texto improvisado.
- Separa instrucciones, datos, ejemplos, historial y formato de salida.
- Declara explícitamente qué debe hacer el modelo cuando falte información.
- Controla el presupuesto de tokens desde el diseño inicial.
- Mide calidad, coste y latencia por variante de contexto.
- Prefiere contexto relevante y verificable sobre contexto abundante.

---

## Errores comunes

### 1. Confundir prompt con contexto

El prompt actual del usuario es solo una parte del contexto. En aplicaciones reales, el comportamiento depende también de system prompts, historial, RAG, tools y memoria.

### 2. Asumir que el modelo recuerda

El modelo no conserva memoria persistente entre llamadas. Si una decisión anterior importa, debe estar en el contexto o recuperarse desde una memoria externa.

### 3. Resolver todo con instrucciones

Muchas fallas no se arreglan con “sé preciso” o “no alucines”. Se arreglan proporcionando datos correctos, restricciones claras y mecanismos de verificación.

### 4. No evaluar el contexto

Si no registras qué contexto recibió el modelo, no puedes diagnosticar por qué respondió como respondió.

---

## Ejercicio

Toma una interacción real o inventada con un LLM que haya producido una respuesta mala.

1. Copia el input original.
2. Enumera qué información faltaba.
3. Enumera qué información sobraba o generaba ruido.
4. Reescribe el contexto separando:
   - instrucciones;
   - datos relevantes;
   - restricciones;
   - formato de salida;
   - comportamiento ante incertidumbre.
5. Explica qué trade-off introdujiste.

Criterio de éxito: el nuevo contexto debe ser más fácil de auditar que el original.

---

## Resumen

- Context Engineering diseña la información que recibe el modelo, no solo las palabras del prompt.
- El modelo opera sobre la context window actual; lo que no está allí no existe para la llamada.
- Más contexto no siempre mejora la respuesta: puede añadir ruido, coste y latencia.
- El objetivo es construir el contexto mínimo suficiente, ordenado y verificable para una tarea.
- Esta disciplina conecta fundamentos de LLMs con sistemas reales: RAG, tools, agents y evaluaciones.

---

## Próximo capítulo

En el siguiente capítulo estudiaremos la [anatomía del contexto](./02-Anatomia-del-Contexto.md): qué bloques componen una llamada LLM real y cómo compiten por espacio dentro de la context window.

