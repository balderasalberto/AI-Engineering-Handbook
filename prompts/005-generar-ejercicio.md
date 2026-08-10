# 005 · Generar ejercicio

> **Artefacto:** `exercises/0X-NombreModulo/0Y-NombreEjercicio.md`
> **Confianza del output:** 🟡 Revisar con atención

---

## Propósito

Generar ejercicios prácticos que permitan al lector verificar su comprensión de los conceptos de un capítulo. Los ejercicios del handbook no son triviales ni decorativos: deben requerir que el lector aplique el concepto, tome una decisión de ingeniería o analice un caso real.

---

## Cuándo usar este prompt

- Cuando has publicado un capítulo y quieres complementarlo con un ejercicio en `exercises/`.
- Cuando quieres generar un ejercicio más extenso y estructurado que el que incluye el propio capítulo.
- Cuando quieres crear una serie de ejercicios progresivos para un módulo completo.

---

## Variables

| Variable | Descripción | Ejemplo |
|----------|-------------|---------|
| `{{CAPITULO}}` | Título del capítulo al que corresponde el ejercicio | `04 — Context Window` |
| `{{MODULO}}` | Módulo al que pertenece | `01 — Fundamentos` |
| `{{CONCEPTO_CENTRAL}}` | El concepto principal que el ejercicio debe evaluar | `Gestión de la context window en un sistema de agentes` |
| `{{NIVEL}}` | Nivel de dificultad del ejercicio | `básico`, `intermedio` o `avanzado` |
| `{{TIPO}}` | Tipo de ejercicio | Ver tabla de tipos abajo |
| `{{HERRAMIENTAS}}` | Herramientas o lenguajes disponibles para resolver el ejercicio | `Python, tiktoken, API de OpenAI (opcional)` |
| `{{TIEMPO_ESTIMADO}}` | Tiempo estimado de resolución | `20-30 minutos` |

### Tipos de ejercicio disponibles

| Tipo | Descripción |
|------|-------------|
| `análisis` | El lector analiza un escenario dado e identifica problemas o trade-offs |
| `diseño` | El lector diseña una solución (arquitectura, prompt, flujo) para un problema concreto |
| `código` | El lector escribe código para implementar o explorar un concepto |
| `diagnóstico` | El lector recibe un sistema o prompt con problemas y debe identificarlos |
| `comparación` | El lector compara dos enfoques y justifica cuál elegiría en cada contexto |

---

## Prompt

```
Actúa como un instructor técnico especializado en AI Engineering y diseño de ejercicios prácticos para ingenieros de software.

Estoy construyendo el AI Engineering Handbook y necesito un ejercicio práctico para el siguiente capítulo.

Capítulo: {{CAPITULO}}
Módulo: {{MODULO}}
Concepto central que debe evaluar el ejercicio: {{CONCEPTO_CENTRAL}}
Nivel de dificultad: {{NIVEL}}
Tipo de ejercicio: {{TIPO}}
Herramientas disponibles: {{HERRAMIENTAS}}
Tiempo estimado de resolución: {{TIEMPO_ESTIMADO}}

El ejercicio debe seguir esta estructura:

## Contexto
[Descripción del escenario real o sistema sobre el que se trabaja. Debe ser un caso plausible de producción, no un ejemplo académico abstracto.]

## Objetivo
[Qué debe ser capaz de hacer el lector al completar este ejercicio. Una frase concreta.]

## Prerequisitos
[Qué conceptos o herramientas necesita el lector antes de comenzar.]

## Enunciado
[La tarea o problema planteado. Debe ser suficientemente específico para que el lector sepa exactamente qué se le pide, pero sin revelar la solución.]

## Pistas
[Entre 2 y 3 pistas progresivas que el lector puede consultar si se bloquea, sin revelar la solución directamente.]

## Criterios de resolución
[Lista de condiciones verificables que indican que el ejercicio se ha resuelto correctamente. El lector debe poder autoevaluar su solución.]

## Solución de referencia
[La solución completa al ejercicio, con explicación de cada decisión. Si hay código, debe ser funcional. Si es un diseño, debe estar justificado.]

## Para ir más lejos
[Entre 1 y 3 variaciones o extensiones del ejercicio para quienes quieran profundizar más.]

Restricciones:
- El enunciado no debe poder resolverse con una búsqueda en Google o copiando código. Debe requerir comprensión del concepto.
- La solución de referencia debe justificar cada decisión, no solo mostrar el resultado.
- El escenario del contexto debe ser reconocible para un ingeniero de backend o full-stack con 3+ años de experiencia.
- Usa Markdown estándar compatible con GitHub.
```

---

## Criterios de calidad esperados

El output es aceptable si cumple:

- [ ] El contexto describe un escenario de producción creíble, no un ejemplo de juguete.
- [ ] El enunciado es suficientemente específico para resolverse, pero no da la solución.
- [ ] Las pistas son graduales: la primera orienta, la segunda ayuda más, la tercera casi resuelve.
- [ ] Los criterios de resolución son verificables por el propio lector sin necesidad de un corrector externo.
- [ ] La solución de referencia explica el *porqué* de cada decisión, no sólo el *qué*.
- [ ] La sección "Para ir más lejos" propone extensiones que aumentan la complejidad de forma coherente.

---

## Notas de uso

- Los ejercicios de tipo `código` deben poder ejecutarse en local con dependencias mínimas. Evita ejercicios que requieran cuentas de pago o infraestructura compleja como requisito obligatorio; ponlos como opción en "Para ir más lejos".
- Para ejercicios de nivel `avanzado`, considera incluir múltiples soluciones válidas con sus trade-offs en lugar de una solución única.
- Los ejercicios se guardan en `exercises/` con la siguiente convención de nombres: `0X-NombreModulo/0Y-NombreConcepto.md`.

---

## Ejemplo de llamada

```
Capítulo: 03 — Tokenizer y Tokens
Módulo: 01 — Fundamentos
Concepto central: Estimación de coste y auditoría de tokens en un sistema real
Nivel: intermedio
Tipo: código
Herramientas: Python, tiktoken
Tiempo estimado: 25-35 minutos
```

---

## Historial de cambios

| Fecha | Cambio |
|-------|--------|
| 2026-08-07 | Versión inicial |

