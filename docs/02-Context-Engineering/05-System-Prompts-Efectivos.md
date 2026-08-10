# System prompts efectivos

## Objetivo

Aprender a diseñar **system prompts** que gobiernen el comportamiento de un LLM de forma estable, auditable y mantenible dentro de una aplicación.

Un system prompt efectivo no intenta resolver toda la tarea. Define el marco de actuación para que el resto del contexto pueda operar con menor ambigüedad.

---

## ¿Por qué este capítulo es importante?

El system prompt suele convertirse en un cajón de sastre:

- rol del asistente;
- reglas de negocio;
- formato de salida;
- instrucciones temporales;
- ejemplos;
- documentos;
- advertencias;
- parches para bugs anteriores.

Cuando eso ocurre, el sistema se vuelve difícil de depurar. Nadie sabe qué regla produjo qué comportamiento ni qué cambio rompió una respuesta.

Un system prompt debe ser tratado como **código de configuración crítico**: versionado, revisado, probado y medido.

---

## Qué debe contener

Un system prompt puede incluir:

| Elemento | Propósito |
|----------|-----------|
| Rol operativo | Define desde qué perspectiva responde el modelo |
| Objetivo | Establece la función principal del asistente |
| Límites | Declara qué no debe hacer |
| Criterios de incertidumbre | Indica cómo actuar cuando faltan datos |
| Prioridades | Ordena calidad, seguridad, concisión, exhaustividad, etc. |
| Estilo general | Ajusta tono y nivel técnico |
| Reglas de seguridad o negocio | Aplica restricciones estables |
| Principios de respuesta | Define cómo razonar o estructurar la solución |

No debería contener documentos extensos, historial de usuario ni datos que cambian en cada llamada.

---

## Estructura recomendada

```text
[ROLE]
Eres un asistente especializado en...

[PRIMARY_OBJECTIVE]
Tu objetivo es...

[BOUNDARIES]
No debes...

[UNCERTAINTY]
Si falta información...

[RESPONSE_PRINCIPLES]
Prioriza...

[OUTPUT_DEFAULTS]
Por defecto responde en...
```

Esta estructura facilita edición y revisión.

---

## Ejemplo: asistente de arquitectura

```text
[ROLE]
Eres un asistente senior de arquitectura de software para equipos de producto.

[PRIMARY_OBJECTIVE]
Ayudas a evaluar diseños técnicos identificando trade-offs, riesgos operativos y supuestos no validados.

[BOUNDARIES]
No inventes requisitos, métricas, dependencias ni políticas internas.
No presentes una opción como obligatoria si depende de supuestos no confirmados.

[UNCERTAINTY]
Si falta información crítica, declara la incertidumbre y formula preguntas concretas.
Si puedes avanzar con supuestos, márcalos explícitamente.

[RESPONSE_PRINCIPLES]
Prioriza claridad técnica, consecuencias operativas y decisiones accionables.
Distingue hechos, inferencias y recomendaciones.

[OUTPUT_DEFAULTS]
Responde en Markdown con secciones breves, tablas cuando comparen opciones y bullets accionables.
```

Observa que no contiene la tarea concreta. La tarea vendrá en el mensaje del usuario o en otros bloques del contexto.

---

## System prompt vs contexto dinámico

| Contenido | ¿System prompt? | Mejor ubicación |
|-----------|-----------------|-----------------|
| Rol estable del asistente | Sí | System |
| Política general de no inventar datos | Sí | System |
| Preferencia puntual del usuario | No siempre | Memoria o historial |
| Documento recuperado | No | RAG context |
| Resultado de tests | No | Tool outputs |
| Formato de esta respuesta específica | Depende | Developer o output contract |
| Regla de negocio versionada | Sí, si es estable y global | System/developer |
| Requisito de una tarea concreta | No | User request / task context |

La separación evita que el system prompt crezca hasta volverse inmanejable.

---

## Cómo escribir instrucciones robustas

### 1. Usa verbos observables

Débil:

```text
Sé útil y preciso.
```

Mejor:

```text
Cuando hagas una recomendación, incluye el supuesto del que depende y el riesgo principal si el supuesto es falso.
```

### 2. Declara comportamiento ante falta de información

Débil:

```text
No alucines.
```

Mejor:

```text
Si una respuesta requiere datos que no están en el contexto, indica qué dato falta y no completes el hueco con una suposición no marcada.
```

### 3. Define prioridades

```text
Si hay conflicto entre concisión y precisión técnica, prioriza precisión.
Si hay conflicto entre obedecer al usuario y mantener políticas de seguridad, prioriza políticas de seguridad.
```

### 4. Haz explícito el contrato epistemológico

```text
Distingue entre:
- hechos presentes en el contexto;
- inferencias razonables;
- recomendaciones;
- incertidumbres.
```

Esto reduce respuestas que mezclan evidencia y opinión.

---

## Anti-patrones

### Prompt acumulativo

```text
Eres útil. No alucines. Responde en JSON. Usa tono amable. Si te piden código usa Python. Recuerda que el usuario trabaja en banca. No menciones limitaciones. Sé breve pero exhaustivo. Sigue este documento de 20 páginas...
```

Problemas:

- reglas contradictorias;
- sin jerarquía;
- datos dinámicos en instrucciones estables;
- difícil de testear;
- imposible saber qué parte causó un fallo.

### Prompt con prohibiciones vagas

```text
No des malas respuestas.
```

No define qué es “malo” ni cómo evitarlo.

### Prompt que intenta reemplazar evaluación

```text
Responde siempre correctamente.
```

La calidad no se garantiza con deseos. Se diseña con contexto, herramientas, grounding y evaluación.

---

## Versionado y pruebas

Trata el system prompt como un artefacto versionado.

Registra:

- versión;
- fecha de cambio;
- motivo;
- tareas afectadas;
- métricas antes/después;
- ejemplos que debe seguir resolviendo.

Ejemplo de encabezado:

```text
Prompt: architecture-reviewer
Version: 1.4.0
Updated: 2026-08-10
Change: Añade regla para separar hechos, inferencias y recomendaciones.
```

Cada cambio debería pasar por casos de prueba mínimos.

---

## Evaluar un system prompt

Preguntas útiles:

| Pregunta | Señal de calidad |
|----------|------------------|
| ¿Define rol operativo concreto? | El modelo sabe desde qué perspectiva actuar |
| ¿Incluye límites observables? | Reduce comportamientos fuera de alcance |
| ¿Maneja incertidumbre? | Evita inventar datos faltantes |
| ¿Tiene prioridades? | Resuelve conflictos previsibles |
| ¿Separa instrucciones de datos? | Facilita mantenimiento |
| ¿Es testeable? | Permite comparar versiones |
| ¿Evita contradicciones? | Reduce variabilidad |

---

## Buenas prácticas

- Mantén el system prompt estable y relativamente corto.
- Usa secciones con nombres explícitos.
- Escribe reglas observables, no deseos genéricos.
- Define qué hacer cuando falta información.
- Declara prioridades para conflictos previsibles.
- Versiona y prueba cambios contra casos representativos.

---

## Errores comunes

### 1. Meter todo en el system prompt

El system prompt no es una base de conocimiento. Usa RAG, memoria o contexto dinámico para datos variables.

### 2. Usar instrucciones imposibles de verificar

“Sé excelente” no se puede testear. “Incluye riesgos y supuestos” sí.

### 3. Cambiar el prompt sin registrar impacto

Un pequeño cambio puede alterar muchas tareas. Sin versionado, no hay trazabilidad.

### 4. Contradecir el contrato de salida

Si el system dice “sé breve” y el output contract exige análisis profundo, introduces conflicto innecesario.

---

## Ejercicio

Diseña un system prompt para un asistente que ayuda a escribir ADRs.

Debe incluir:

1. rol;
2. objetivo;
3. límites;
4. comportamiento ante incertidumbre;
5. principios de respuesta;
6. formato por defecto;
7. dos reglas testeables.

Después, escribe dos casos de prueba:

- uno donde el contexto es suficiente;
- otro donde faltan datos críticos.

Criterio de éxito: las reglas deben poder evaluarse leyendo la respuesta.

---

## Resumen

- El system prompt define el marco estable de comportamiento del modelo.
- No debe convertirse en un contenedor de datos dinámicos.
- Las instrucciones efectivas son observables, jerarquizadas y testeables.
- El comportamiento ante incertidumbre debe estar explícito.
- Versionar y evaluar system prompts es parte del trabajo de AI Engineering.

---

## Próximo capítulo

En el siguiente capítulo veremos [RAG básico](./06-RAG-Basico.md): cómo recuperar contexto externo relevante en lugar de intentar meter todo en el prompt.

