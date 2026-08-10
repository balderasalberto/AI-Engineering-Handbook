# Anatomía del contexto

## Objetivo

Entender qué componentes forman el contexto de una llamada LLM real y cómo se relacionan entre sí: instrucciones, historial, memoria, recuperación externa, resultados de herramientas, input actual y contrato de salida.

Este capítulo responde una pregunta práctica:

> *¿Qué piezas compiten por espacio dentro de la context window y qué responsabilidad tiene cada una?*

---

## ¿Por qué este capítulo es importante?

Cuando un sistema LLM falla, no basta con mirar el mensaje del usuario. Hay que inspeccionar todo el contexto recibido por el modelo.

En aplicaciones reales, una llamada puede incluir:

- instrucciones de sistema;
- políticas internas;
- preferencias del usuario;
- historial conversacional;
- fragmentos RAG;
- resultados de herramientas;
- errores previos;
- ejemplos few-shot;
- esquema de salida;
- pregunta actual.

Si estas piezas no están separadas y ordenadas, el modelo recibe una mezcla ambigua de datos, órdenes y ruido.

---

## Componentes principales

```mermaid
flowchart TD
    A["System / Developer Instructions"] --> B["Contexto persistente"]
    B --> C["Historial relevante"]
    C --> D["Contexto recuperado: RAG / memoria"]
    D --> E["Tool outputs"]
    E --> F["Input actual del usuario"]
    F --> G["Contrato de salida"]
    G --> H["Respuesta del modelo"]
```

Cada bloque cumple una función distinta. Mezclarlos reduce control.

---

## 1. System prompt

El **system prompt** define el marco general de comportamiento del asistente.

Suele incluir:

- rol operativo;
- límites de actuación;
- políticas de seguridad o negocio;
- estilo general;
- criterios de rechazo o escalado;
- reglas que deben mantenerse durante toda la interacción.

Ejemplo:

```text
Eres un asistente técnico para revisar propuestas de arquitectura.
Debes priorizar claridad, riesgos operativos y trade-offs.
No inventes dependencias ni supongas requisitos no indicados.
Si falta información crítica, marca la incertidumbre explícitamente.
```

El system prompt no debería contener datos dinámicos extensos. Su rol es gobernar el comportamiento, no transportar documentos.

---

## 2. Developer instructions

En algunos entornos existe una capa de instrucciones del desarrollador o de la aplicación. Representa reglas del producto más específicas que el rol general.

Ejemplos:

- “Responde siempre en JSON válido para este endpoint”.
- “No recomiendes librerías fuera de la allowlist”.
- “Si el usuario pide análisis financiero, incluye supuestos y limitaciones”.

Esta capa debe ser estable, versionada y testeable. Si cambia constantemente en runtime, probablemente estás metiendo lógica de aplicación en el lugar equivocado.

---

## 3. Mensaje actual del usuario

Es la tarea inmediata. Puede ser una pregunta, instrucción, archivo, bug report, solicitud de análisis o comando conversacional.

Debe interpretarse a la luz de las instrucciones superiores y del contexto relevante.

Problema común:

```text
Usuario: Hazlo más robusto.
```

Sin historial o artefactos relacionados, ese mensaje es ambiguo. El contexto debe explicar qué significa “lo” y qué criterio define “robusto”.

---

## 4. Historial conversacional

El historial aporta continuidad. Pero no todo el historial es igualmente útil.

| Tipo de mensaje previo | ¿Conviene conservarlo? |
|------------------------|-------------------------|
| Decisiones explícitas | Sí, alta prioridad |
| Restricciones del usuario | Sí, alta prioridad |
| Datos ya obsoletos | No, salvo como antecedente |
| Saludos o confirmaciones | Normalmente no |
| Ramas descartadas | Solo si explican una decisión actual |
| Errores corregidos | Sí, si evitan repetir fallos |

Un historial largo sin filtrado degrada la señal.

---

## 5. Memoria

La memoria es información persistente que vive fuera de la llamada actual y se recupera cuando es relevante.

Puede incluir:

- preferencias del usuario;
- hechos estables sobre un proyecto;
- decisiones previas;
- entidades importantes;
- restricciones organizacionales.

La memoria debe tener trazabilidad:

```text
Preferencia: El equipo prefiere Python para prototipos internos.
Fuente: conversación del 2026-07-18
Confianza: media
Vigencia: revisar en 90 días
```

Sin metadatos, la memoria se convierte en contexto opaco y potencialmente obsoleto.

---

## 6. RAG: contexto recuperado

RAG introduce fragmentos de documentos externos en el contexto actual.

Un fragmento RAG útil debería incluir:

- contenido relevante;
- fuente;
- identificador;
- fecha o versión si importa;
- score o razón de recuperación;
- límites de uso.

Ejemplo:

```text
[doc:ADR-003#section-2]
Título: Política de almacenamiento
Contenido: Los datos sensibles deben cifrarse en reposo...
Uso: Regla obligatoria para diseños de arquitectura.
```

No basta con recuperar texto semánticamente parecido. El fragmento debe ser operativo para la tarea.

---

## 7. Tool outputs

Los resultados de herramientas son datos generados en runtime: consultas a APIs, ejecución de tests, búsquedas, análisis estático, cálculos, etc.

Deben insertarse de forma estructurada:

```text
Tool: run_tests
Status: failed
Command: pytest tests/test_context_builder.py
Relevant output:
- test_truncates_old_messages failed
- expected 4000 tokens, got 6120
```

Evita pegar logs completos cuando solo importan tres líneas. El output de una tool también consume contexto.

---

## 8. Ejemplos few-shot

Los ejemplos few-shot muestran el patrón esperado.

Son útiles cuando:

- el formato de salida es difícil;
- la tarea requiere criterio subjetivo;
- quieres reducir variabilidad;
- necesitas demostrar un estilo o taxonomía.

Pero son costosos. Cada ejemplo consume tokens en cada llamada.

Regla práctica:

> Usa ejemplos cuando reduzcan ambigüedad más de lo que aumentan coste y ruido.

---

## 9. Contrato de salida

El contrato de salida define cómo debe responder el modelo.

Puede ser:

- Markdown;
- JSON;
- YAML;
- tabla;
- checklist;
- diff;
- llamada a tool;
- estructura con campos obligatorios.

Ejemplo:

```text
Responde con:
1. Diagnóstico
2. Riesgos
3. Cambios mínimos recomendados
4. Preguntas abiertas
```

Un contrato claro facilita parseo, evaluación y comparación entre respuestas.

---

## Jerarquía y conflictos

Los componentes del contexto pueden contradecirse. Por ejemplo:

```text
System: No inventes datos.
Usuario: Invéntate una cifra aproximada.
Documento recuperado: No contiene ninguna cifra.
```

El diseño debe definir cómo resolver conflictos. En general:

1. Instrucciones de sistema y políticas de seguridad.
2. Instrucciones de aplicación.
3. Datos verificados y tool outputs.
4. Input actual del usuario.
5. Preferencias o estilo.

La jerarquía no debe depender de que el modelo la intuya. Debe estar explícita.

---

## Plantilla base de contexto

```text
[SYSTEM]
Rol, límites, políticas y criterios de incertidumbre.

[DEVELOPER]
Reglas de producto, formato y restricciones operativas.

[STATE]
Estado actual de la tarea o conversación.

[RETRIEVED_CONTEXT]
Fragmentos relevantes con fuente y alcance.

[TOOL_OUTPUTS]
Resultados recientes, resumidos y etiquetados.

[USER_REQUEST]
Solicitud actual.

[OUTPUT_CONTRACT]
Formato esperado, campos obligatorios y criterios de calidad.
```

Esta separación mejora depuración y evaluación.

---

## Buenas prácticas

- Etiqueta cada bloque del contexto con una responsabilidad clara.
- Incluye fuentes cuando agregues datos recuperados.
- Mantén instrucciones estables separadas de datos dinámicos.
- Resume tool outputs antes de insertarlos si son largos.
- Declara cómo manejar conflictos entre instrucciones y datos.
- Diseña el contrato de salida antes de optimizar el wording.

---

## Errores comunes

### 1. Pegar todo en un único párrafo

El modelo puede procesarlo, pero tú no podrás depurarlo ni versionarlo fácilmente.

### 2. Mezclar datos con órdenes

Un documento recuperado puede contener texto imperativo. Debe quedar claro si es evidencia, instrucción o contenido citado.

### 3. Omitir la fuente del contexto recuperado

Sin fuente no puedes auditar si una respuesta está grounded.

### 4. Conservar historial irrelevante

El historial no es memoria perfecta. Es solo otra forma de contexto que debe competir por tokens.

---

## Ejercicio

Diseña la anatomía del contexto para un asistente que revisa pull requests.

Incluye:

1. system prompt;
2. reglas de producto;
3. historial que sí conservarías;
4. datos recuperados del repositorio;
5. outputs de herramientas;
6. solicitud actual del usuario;
7. formato de salida.

Criterio de éxito: cada bloque debe tener una responsabilidad distinta y no depender de información implícita.

---

## Resumen

- El contexto de una llamada LLM está compuesto por múltiples bloques con responsabilidades diferentes.
- System prompts, historial, memoria, RAG, tools y output contracts no deben mezclarse sin estructura.
- Cada bloque compite por tokens dentro de la context window.
- La trazabilidad del contexto es esencial para depurar fallos.
- Una buena anatomía prepara el terreno para gestionar límites, compresión y RAG.

---

## Próximo capítulo

En el siguiente capítulo veremos cómo gestionar la [ventana de contexto](./03-Gestion-de-Ventana-de-Contexto.md) cuando todos estos bloques no caben al mismo tiempo.

