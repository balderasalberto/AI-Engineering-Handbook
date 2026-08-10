# Context Engineering vs Prompt Engineering

## Objetivo

Distinguir con precisión **Prompt Engineering** y **Context Engineering**, entender dónde se solapan y cuándo cada disciplina es insuficiente por sí sola.

---

## ¿Por qué este capítulo es importante?

Muchos equipos intentan resolver problemas de arquitectura cambiando frases del prompt.

Ejemplos:

- “Responde mejor”.
- “No alucines”.
- “Sé más preciso”.
- “Usa la documentación”.

A veces mejora. Pero si el sistema no recupera la documentación correcta, no conserva decisiones previas o mezcla tool outputs irrelevantes, el wording no solucionará el problema de fondo.

Necesitas saber si estás ante un problema de **instrucción local** o de **diseño de contexto**.

---

## Definiciones

> **Prompt Engineering**: diseño del texto de instrucción que guía una tarea o interacción concreta.

> **Context Engineering**: diseño del conjunto completo de información que recibe el modelo, incluyendo instrucciones, datos, historial, memoria, RAG, tools, formato y presupuesto.

Prompt Engineering está dentro de Context Engineering, pero no lo agota.

```mermaid
flowchart TD
    CE["Context Engineering"] --> PE["Prompt Engineering"]
    CE --> RAG["RAG"]
    CE --> Memory["Memoria"]
    CE --> Tools["Tool outputs"]
    CE --> Budget["Presupuesto de tokens"]
    CE --> Ordering["Orden y prioridad"]
    CE --> Eval["Evaluación"]
```

---

## Comparación directa

| Dimensión | Prompt Engineering | Context Engineering |
|-----------|--------------------|---------------------|
| Unidad principal | Instrucción textual | Paquete completo de información |
| Pregunta | ¿Cómo formulo la tarea? | ¿Qué necesita ver el modelo? |
| Alcance | Local a una llamada o tarea | Arquitectura de entrada al modelo |
| Incluye RAG | No necesariamente | Sí |
| Incluye memoria | No necesariamente | Sí |
| Incluye presupuesto | Rara vez | Sí |
| Evalúa retrieval | No | Sí |
| Gestiona historial | Limitado | Sí |
| Riesgo si se sobredimensiona | Prompt largo y frágil | Sistema complejo sin necesidad |

---

## Ejemplo: problema mal diagnosticado

Caso: asistente responde mal preguntas sobre políticas internas.

Solución de Prompt Engineering:

```text
Responde usando las políticas internas y no inventes información.
```

Puede ayudar, pero no resuelve:

- dónde están las políticas;
- cómo se recuperan;
- cuál versión está vigente;
- qué fragmentos entran al contexto;
- cómo citar fuentes;
- qué hacer si no hay política aplicable.

Solución de Context Engineering:

```text
1. Recuperar políticas por búsqueda híbrida.
2. Filtrar por vigencia y permisos.
3. Insertar fragmentos con fuente y versión.
4. Instruir al modelo a responder solo con evidencia recuperada.
5. Reservar espacio para citas.
6. Registrar qué documentos fueron usados.
```

El prompt sigue importando, pero ahora está dentro de un sistema.

---

## Cuándo basta Prompt Engineering

Prompt Engineering puede ser suficiente cuando:

- la tarea es corta;
- toda la información necesaria está en el input;
- no hay memoria ni corpus externo;
- el coste de error es bajo;
- no necesitas trazabilidad estricta;
- el formato de salida es simple;
- no hay conversación larga.

Ejemplo:

```text
Resume este párrafo en tres bullets para una audiencia técnica.
```

Aquí el problema principal es formular bien la transformación.

---

## Cuándo necesitas Context Engineering

Necesitas Context Engineering cuando:

- la respuesta depende de documentos externos;
- hay conversaciones largas;
- existen reglas de negocio;
- necesitas citar fuentes;
- hay tool outputs;
- hay múltiples usuarios o sesiones;
- el contexto excede la ventana disponible;
- el sistema debe ser evaluable;
- el coste o latencia importan;
- necesitas comportamiento robusto en producción.

Ejemplo:

```text
Responde esta pregunta del cliente usando solo contratos vigentes, respetando permisos, citando cláusulas y marcando incertidumbre.
```

Esto ya no es solo wording. Es arquitectura.

---

## Capas de responsabilidad

```text
Prompt Engineering
└── Formula la tarea actual con claridad.

Context Engineering
├── Decide qué información entra.
├── Decide qué información queda fuera.
├── Ordena bloques.
├── Gestiona presupuesto.
├── Recupera datos externos.
├── Comprime historial.
├── Inserta tool outputs.
└── Hace el contexto observable.

Application Engineering
├── Controla permisos.
├── Ejecuta tools.
├── Persiste memoria.
├── Maneja errores.
└── Evalúa comportamiento end-to-end.
```

No confundas responsabilidades. El modelo no debería cargar con lógica que pertenece a la aplicación.

---

## Señales para diagnosticar

| Síntoma | Probable disciplina |
|---------|---------------------|
| El modelo no entiende el formato pedido | Prompt Engineering |
| El modelo usa datos obsoletos | Context Engineering / RAG |
| Ignora una regla enterrada en un documento largo | Context Engineering |
| Responde con tono inadecuado | Prompt/System prompt |
| Pierde decisiones previas en conversaciones largas | Context Engineering / memoria |
| Inventa información cuando no hay fuentes | Context Engineering + instrucciones de incertidumbre |
| Respuesta correcta pero difícil de parsear | Prompt Engineering / structured outputs |
| Coste por llamada demasiado alto | Context Engineering |

---

## La trampa del prompt perfecto

No existe un prompt universal que compense indefinidamente:

- falta de datos;
- datos contradictorios;
- documentos irrelevantes;
- historial truncado;
- herramientas mal integradas;
- ausencia de evaluación;
- permisos mal diseñados.

Buscar el “prompt perfecto” suele retrasar decisiones de arquitectura inevitables.

---

## Cómo colaboran ambas disciplinas

Un flujo robusto usa ambas:

```text
1. Context Engineering decide los bloques necesarios.
2. Prompt Engineering formula la tarea y reglas locales.
3. Structured Outputs define el contrato parseable.
4. Evaluations miden si el sistema funciona.
```

Ejemplo:

```text
[Context Engineering]
Incluye ADRs vigentes, últimos errores de CI y diff resumido.

[Prompt Engineering]
Revisa el cambio identificando riesgos de arquitectura y pruebas faltantes.

[Structured Output]
Devuelve JSON con severity, finding, evidence y recommendation.
```

---

## Buenas prácticas

- Diagnostica si el fallo proviene de wording, datos, orden, presupuesto o recuperación.
- Usa Prompt Engineering para clarificar la tarea, no para ocultar falta de contexto.
- Usa Context Engineering para diseñar el flujo de información completo.
- Versiona prompts y estrategias de contexto por separado.
- Evalúa cambios de prompt contra el mismo contexto para aislar efectos.
- Evalúa cambios de retrieval manteniendo constante el prompt.

---

## Errores comunes

### 1. Llamar “prompt” a todo

Si incluye RAG, tools, memoria y presupuesto, estás hablando de contexto, no solo de prompt.

### 2. Cambiar wording para arreglar retrieval

Si el documento correcto no llega al modelo, reescribir la instrucción no basta.

### 3. Ignorar que Prompt Engineering sigue importando

Un buen contexto con una tarea ambigua puede producir respuestas mediocres.

### 4. Mezclar experimentos

Si cambias prompt, retriever y modelo a la vez, no sabrás qué causó la mejora.

---

## Ejercicio

Clasifica los siguientes problemas como Prompt Engineering, Context Engineering o ambos:

1. El modelo devuelve texto libre cuando el sistema espera JSON.
2. El modelo no cita la política correcta porque no fue recuperada.
3. El modelo pierde una restricción mencionada hace 40 mensajes.
4. El modelo responde con demasiada explicación para una UI compacta.
5. El modelo recomienda una librería prohibida por política interna.

Para cada caso, propone una intervención mínima.

---

## Resumen

- Prompt Engineering diseña instrucciones; Context Engineering diseña el paquete completo de información.
- Prompt Engineering es una parte de Context Engineering, no un sustituto.
- Muchos fallos de producción son problemas de contexto, no de wording.
- Diagnosticar correctamente evita parches frágiles.
- Ambas disciplinas colaboran con structured outputs, tools, agents y evaluations.

---

## Próximo capítulo

En el siguiente capítulo realizaremos una [práctica integrada](./08-Practica-Integrada.md) para diseñar un contexto completo de extremo a extremo.

