# Hallucinations

> *Un LLM puede producir una respuesta lingüísticamente impecable y técnicamente falsa al mismo tiempo.*

---

## Objetivo

Comprender qué son las **alucinaciones** en sistemas basados en LLMs, por qué ocurren y qué estrategias de ingeniería reducen su impacto en aplicaciones reales.

---

## ¿Por qué este capítulo es importante?

Las alucinaciones son uno de los principales riesgos al usar LLMs en producción. No porque el modelo “quiera mentir”, sino porque su objetivo base no es decir la verdad: es generar una continuación probable del contexto.

Si no se diseña el sistema alrededor de esta realidad, el resultado puede ser:

- respuestas inventadas;
- referencias falsas;
- código que parece correcto pero no compila;
- decisiones automatizadas sin evidencia;
- pérdida de confianza del usuario.

---

## Definición

Una **hallucination** es una respuesta generada por un LLM que parece plausible pero contiene información falsa, no verificada o no soportada por el contexto disponible.

```text
Pregunta: ¿Qué dice el documento adjunto sobre la cláusula 8?
Respuesta: La cláusula 8 permite cancelar el contrato sin penalización.
Problema: El documento no contiene esa información.
```

---

## Por qué ocurren

Las alucinaciones son consecuencia de varios factores:

| Causa | Explicación |
|-------|-------------|
| Predicción probabilística | El modelo optimiza plausibilidad, no verdad |
| Falta de contexto | Si no tiene datos, puede completar el vacío con patrones aprendidos |
| Ambigüedad | Preguntas vagas generan respuestas especulativas |
| Presión de formato | Pedir una respuesta cerrada puede inducir invención |
| Datos de entrenamiento | El modelo puede haber aprendido patrones incorrectos o desactualizados |

---

## Hallucination vs error normal

No todo error es una alucinación.

| Caso | Es hallucination |
|------|------------------|
| El modelo inventa una cita bibliográfica | Sí |
| El modelo devuelve JSON mal cerrado | No necesariamente |
| El modelo calcula mal una suma | Puede ser error aritmético |
| El modelo afirma algo no presente en el contexto | Sí |
| El modelo dice “no lo sé” | No |

---

## Grounding

Una estrategia central para reducir alucinaciones es el **grounding**: anclar la respuesta en evidencia explícita.

```mermaid
flowchart TD
	subgraph SinGrounding["Sin grounding"]
		U1["Usuario pregunta"] --> L1["LLM responde desde patrones generales"]
	end

	subgraph ConGrounding["Con grounding"]
		U2["Usuario pregunta"] --> R["Recuperar evidencia"]
		R --> C["Incluir evidencia en contexto"]
		C --> L2["LLM responde citando evidencia"]
	end
```

RAG es una técnica de grounding, pero no la única.

---

## Mitigaciones de ingeniería

| Estrategia | Qué reduce |
|------------|------------|
| RAG | Invención por falta de información |
| Citas obligatorias | Afirmaciones sin evidencia |
| Tools deterministas | Errores de cálculo o ejecución |
| Structured outputs | Ambigüedad de formato |
| Evaluations | Regresiones de calidad |
| Guardrails | Salidas fuera de política o contrato |

---

## Idea clave

> No se elimina la alucinación “pidiéndole al modelo que no alucine”. Se reduce diseñando sistemas que limitan cuándo puede inventar.

---

## Buenas prácticas

- Exige evidencia cuando la respuesta dependa de documentos o datos externos.
- Permite que el modelo responda “no hay información suficiente”.
- Usa tools para cálculos, consultas y validaciones deterministas.
- Evalúa alucinaciones con casos reales, no sólo prompts felices.
- Separa generación de verificación cuando el riesgo sea alto.

---

## Errores comunes

### Error 1
Añadir al system prompt “no alucines” y asumir que eso resuelve el problema.

### Error 2
Usar RAG sin validar que los documentos recuperados son realmente relevantes.

### Error 3
Tratar todas las tareas como generación libre cuando algunas requieren verificación externa.

---

## 🤔 Preguntas para reflexionar

1. ¿Cómo puede una respuesta falsa sonar tan convincente?
2. ¿Qué diferencia hay entre conocimiento del modelo y evidencia en contexto?
3. ¿Qué tareas deberían resolverse con tools en lugar de generación libre?

---

## Ejercicio

Diseña una política para un asistente legal interno que responde preguntas sobre contratos.

Define:

- cuándo debe responder;
- cuándo debe pedir más contexto;
- cuándo debe decir que no tiene evidencia suficiente;
- cuándo debe citar fragmentos del documento.

---

## Resumen

- Una alucinación es una respuesta plausible pero falsa o no soportada por el contexto.
- Ocurre porque el modelo predice tokens, no verifica verdad.
- Grounding, RAG, tools, evaluaciones y guardrails reducen el riesgo.
- Pedir “no alucines” no basta como estrategia de ingeniería.
- Las aplicaciones robustas diseñan límites explícitos alrededor del modelo.

---

## Próximo capítulo

**[09 — Context Engineering](./09-Context-Engineering.md)**

Después de entender los fallos esperables del modelo, estudiaremos cómo diseñar el contexto para reducirlos sistemáticamente.
