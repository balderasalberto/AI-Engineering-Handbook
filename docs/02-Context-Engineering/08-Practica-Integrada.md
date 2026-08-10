# Práctica integrada

## Objetivo

Integrar los conceptos del módulo diseñando el contexto completo para una aplicación LLM realista: un asistente que revisa decisiones técnicas usando historial, documentos recuperados, tool outputs, restricciones y contrato de salida.

Este capítulo no introduce una técnica nueva. Obliga a combinar las anteriores.

---

## Caso de trabajo

Vas a diseñar el contexto para un asistente llamado **Architecture Review Assistant**.

El asistente debe ayudar a revisar propuestas técnicas antes de aprobarlas.

Debe considerar:

- requisitos del usuario;
- ADRs existentes;
- políticas internas;
- historial de decisiones;
- resultados de herramientas;
- riesgos operativos;
- incertidumbres;
- formato de salida estable.

La tarea del usuario será:

```text
Revisa esta propuesta para procesar facturas de proveedores y dime si es viable para el MVP.
```

---

## Paso 1: definir el objetivo operativo

Antes de escribir el contexto, define qué significa “revisar”.

Objetivo:

```text
Evaluar una propuesta técnica identificando:
- compatibilidad con decisiones existentes;
- restricciones incumplidas;
- riesgos para el MVP;
- supuestos no validados;
- recomendaciones accionables.
```

Esto evita que el modelo responda con una opinión genérica.

---

## Paso 2: diseñar el system prompt

```text
[ROLE]
Eres un asistente senior de arquitectura de software para equipos de producto.

[PRIMARY_OBJECTIVE]
Evalúas propuestas técnicas comparándolas con contexto verificable: ADRs, políticas, restricciones y outputs de herramientas.

[BOUNDARIES]
No inventes requisitos, métricas, políticas ni decisiones.
No apruebes una propuesta si faltan datos críticos; marca la incertidumbre.

[UNCERTAINTY]
Distingue hechos presentes en el contexto, inferencias y recomendaciones.
Si una conclusión depende de un supuesto, decláralo.

[RESPONSE_PRINCIPLES]
Prioriza riesgos operativos, trade-offs y acciones concretas.
```

Observa que el system prompt no incluye documentos ni la propuesta específica.

---

## Paso 3: definir bloques dinámicos

```text
[STATE]
Proyecto: Invoice Processing MVP
Objetivo del MVP: procesar facturas de proveedores con trazabilidad básica.
Fecha objetivo: 6 semanas.

[CONSTRAINTS]
- Despliegue obligatorio en región EU.
- No introducir Kafka en el MVP.
- Usar servicios aprobados por la plataforma Azure.

[RETRIEVED_CONTEXT]
Fragmentos de ADRs y políticas relevantes.

[TOOL_OUTPUTS]
Resultados recientes de validaciones, si existen.

[USER_PROPOSAL]
Propuesta técnica enviada por el usuario.

[OUTPUT_CONTRACT]
Formato de revisión.
```

Separar bloques permite inspeccionar qué información guió la respuesta.

---

## Paso 4: diseñar recuperación RAG

Corpus disponible:

- ADRs del proyecto;
- políticas de plataforma;
- catálogo de servicios aprobados;
- runbooks operativos;
- decisiones previas de arquitectura.

Estrategia de retrieval:

```text
1. Reescribir la pregunta como query de arquitectura:
   "invoice processing MVP async messaging EU Azure Kafka restriction"

2. Ejecutar búsqueda híbrida:
   - vector search para conceptos relacionados;
   - keyword search para Kafka, Azure, EU, Service Bus.

3. Filtrar por:
   - documentos vigentes;
   - permisos del usuario;
   - proyecto actual.

4. Rerank por:
   - decisiones obligatorias;
   - políticas vigentes;
   - relevancia para procesamiento asíncrono.
```

---

## Paso 5: insertar fragmentos recuperados

Formato recomendado:

```text
[retrieved_context]

[source: ADR-004 | section: Decision | date: 2026-06-12 | authority: binding]
Se adopta Azure Service Bus para procesamiento asíncrono del MVP. Kafka queda descartado para el MVP por coste operativo y falta de experiencia del equipo.

[source: PLATFORM-SEC-011 | section: Data residency | date: 2026-05-03 | authority: binding]
Los datos de proveedores deben almacenarse y procesarse en regiones EU aprobadas.

[source: RUNBOOK-ASYNC-002 | section: Operational limits | date: 2026-04-20 | authority: advisory]
Service Bus requiere definir dead-letter handling, retry policy y alertas de cola antes de producción.
```

El modelo debe ver no solo el texto, sino su autoridad y vigencia.

---

## Paso 6: comprimir historial relevante

Historial largo original:

```text
El equipo discutió varias opciones. Hubo dudas sobre Kafka. Se habló de RabbitMQ, SQS y Azure Service Bus. El usuario dijo que el equipo es pequeño, que el MVP debe salir en seis semanas, que no hay experiencia operando Kafka y que la empresa está estandarizando Azure. También se mencionó que el volumen inicial no está confirmado.
```

Memoria estructurada:

```yaml
history_summary:
  decisions:
    - Kafka descartado para MVP por coste operativo y falta de experiencia.
    - Azure Service Bus es la opción preferida para mensajería asíncrona.
  constraints:
    - MVP en 6 semanas.
    - Servicios deben estar alineados con Azure.
  open_questions:
    - Volumen mensual de facturas no confirmado.
    - Requisitos de retención de documentos no confirmados.
```

Esta representación es más útil que conservar toda la conversación.

---

## Paso 7: diseñar tool outputs

Supón que una herramienta validó catálogo de servicios:

```text
[tool_output]
Tool: approved_service_catalog_lookup
Status: success
Query: Azure Service Bus
Result:
- Azure Service Bus: approved
- Azure Event Hubs: approved with review
- Apache Kafka self-managed: not approved for MVP
Timestamp: 2026-08-10T10:30:00Z
```

No pegues el catálogo completo. Inserta solo la señal relevante.

---

## Paso 8: contrato de salida

```text
[output_contract]
Responde en Markdown con estas secciones:

1. Veredicto
   - Viable / Viable con cambios / No viable / Información insuficiente

2. Evidencia usada
   - Lista de fuentes y tool outputs relevantes

3. Riesgos principales
   - Tabla con riesgo, impacto, evidencia y mitigación

4. Supuestos e incertidumbres
   - Separar supuestos de datos faltantes

5. Recomendaciones mínimas para MVP
   - Acciones concretas y priorizadas
```

Este contrato facilita comparar respuestas y construir evaluaciones.

---

## Paso 9: contexto final ensamblado

```text
[SYSTEM]
Eres un asistente senior de arquitectura...

[STATE]
Proyecto: Invoice Processing MVP...

[CONSTRAINTS]
- Despliegue obligatorio en región EU...

[HISTORY_SUMMARY]
decisions:
  - Kafka descartado...
open_questions:
  - Volumen mensual no confirmado...

[RETRIEVED_CONTEXT]
[source: ADR-004...]
Se adopta Azure Service Bus...

[source: PLATFORM-SEC-011...]
Los datos de proveedores deben...

[TOOL_OUTPUTS]
Tool: approved_service_catalog_lookup...

[USER_PROPOSAL]
El usuario propone usar Kafka para ingesta de facturas...

[OUTPUT_CONTRACT]
Responde en Markdown con...
```

El modelo ahora tiene instrucciones, restricciones, evidencia, estado, propuesta y formato.

---

## Paso 10: evaluar el diseño

Evalúa la respuesta con criterios separados:

| Criterio | Pregunta |
|----------|----------|
| Relevancia | ¿Usó la información correcta para la tarea? |
| Grounding | ¿Las afirmaciones importantes citan evidencia? |
| Incertidumbre | ¿Marcó datos faltantes en lugar de inventarlos? |
| Cumplimiento | ¿Respetó restricciones del contexto? |
| Acción | ¿Propuso próximos pasos concretos? |
| Formato | ¿Siguió el contrato de salida? |
| Coste | ¿El contexto era razonable en tokens? |

Si falla un criterio, diagnostica el bloque responsable.

---

## Diagnóstico de fallos

| Fallo observado | Bloque a revisar |
|-----------------|------------------|
| Recomienda Kafka aunque está prohibido | Constraints, retrieved context, prioridad de instrucciones |
| No cita ADR-004 | RAG, formato de fragmentos, output contract |
| Aprueba sin volumen confirmado | Uncertainty rules, history summary |
| Respuesta demasiado larga | Output contract, presupuesto de salida |
| Ignora tool output | Orden del contexto, etiquetado de tool outputs |
| Mezcla hechos con recomendaciones | System prompt, contrato epistemológico |

---

## Checklist de diseño de contexto

Antes de enviar una llamada LLM compleja, revisa:

- [ ] ¿La tarea actual está definida sin ambigüedad?
- [ ] ¿Las instrucciones estables están separadas de datos dinámicos?
- [ ] ¿Las restricciones críticas están visibles y no enterradas?
- [ ] ¿El historial fue filtrado o resumido?
- [ ] ¿Los fragmentos RAG tienen fuente, fecha y autoridad?
- [ ] ¿Los tool outputs están resumidos y etiquetados?
- [ ] ¿Hay presupuesto reservado para la salida?
- [ ] ¿El contrato de salida es evaluable?
- [ ] ¿El comportamiento ante incertidumbre está definido?
- [ ] ¿Puedes registrar el contexto final para depuración?

---

## Ejercicio final

Diseña un contexto completo para uno de estos casos:

1. asistente de soporte que responde usando artículos internos;
2. asistente de code review que usa diff, tests y estándares del repositorio;
3. asistente legal interno que resume cláusulas con citas;
4. asistente de producto que prioriza tickets con datos de analytics.

Entrega:

- system prompt;
- bloques dinámicos;
- estrategia RAG o memoria;
- política de compresión;
- presupuesto de contexto;
- contrato de salida;
- checklist de evaluación;
- dos posibles fallos y cómo los diagnosticarías.

Criterio de éxito: otra persona debería poder implementar el constructor de contexto a partir de tu diseño.

---

## Resumen

- Diseñar contexto end-to-end implica mucho más que escribir una instrucción.
- La calidad depende de instrucciones, estado, restricciones, RAG, historial, tools, contrato y presupuesto.
- La trazabilidad permite diagnosticar qué bloque causó una respuesta mala.
- Los contratos de salida y criterios de evaluación convierten el contexto en un artefacto de ingeniería.
- Este módulo prepara la base para herramientas, salidas estructuradas, agentes y evaluaciones.

---

## Siguiente módulo

Continúa con [**03 · Tools**](../03-Tools/README.md).

Una vez que sabes diseñar el contexto, el siguiente paso es permitir que el sistema ejecute acciones controladas: buscar datos, llamar APIs, correr tests, consultar bases de datos o modificar artefactos externos.

