# Gestión de ventana de contexto

## Objetivo

Aprender a gestionar la **context window** como un recurso limitado: presupuestar tokens, priorizar bloques de información, decidir qué descartar y diseñar estrategias de degradación cuando el contexto disponible no alcanza.

---

## ¿Por qué este capítulo es importante?

La context window parece grande hasta que construyes un sistema real.

En una aplicación con historial, RAG, tool outputs, instrucciones, ejemplos y respuesta esperada, el límite se alcanza rápido. Cuando eso ocurre, el sistema debe decidir qué información conserva y qué información elimina.

Si esa decisión no está diseñada, ocurrirá de forma accidental:

- truncamiento automático;
- pérdida de instrucciones iniciales;
- documentos relevantes fuera del prompt;
- respuestas incompletas por falta de presupuesto de salida;
- costes impredecibles.

---

## La ventana es entrada y salida

La context window no es solo el máximo de tokens de entrada. Incluye el espacio necesario para la respuesta.

```text
context_window_total = tokens_entrada + tokens_salida
```

Si un modelo admite 128K tokens y envías 127K de entrada, no queda espacio real para una respuesta extensa.

```mermaid
flowchart LR
    A["System + historial + RAG + tools + usuario"] --> B["Tokens de entrada"]
    C["Respuesta esperada"] --> D["Tokens de salida"]
    B --> E["Context window total"]
    D --> E
```

Regla práctica:

> Reserva presupuesto de salida antes de llenar la entrada.

---

## Presupuesto de contexto

Un presupuesto explícito evita que cada bloque crezca sin control.

Ejemplo para una llamada de 32K tokens:

| Bloque | Presupuesto aproximado |
|--------|-------------------------|
| System + developer instructions | 1.500 |
| Historial relevante | 5.000 |
| Memoria persistente | 1.000 |
| RAG | 14.000 |
| Tool outputs | 3.000 |
| Solicitud actual | 1.000 |
| Contrato de salida | 500 |
| Respuesta reservada | 6.000 |

No es una regla universal. Es una forma de hacer visible el trade-off.

---

## Priorización

Cuando no todo cabe, necesitas una política de prioridad.

Una priorización razonable puede ser:

1. Instrucciones críticas y políticas.
2. Solicitud actual del usuario.
3. Datos verificados necesarios para resolver la tarea.
4. Decisiones previas vigentes.
5. Tool outputs recientes.
6. Ejemplos few-shot.
7. Historial conversacional no decisivo.
8. Contexto auxiliar o explicativo.

La prioridad depende de la tarea, pero debe estar definida antes de llegar al límite.

---

## Estrategias de gestión

### 1. Truncamiento simple

Eliminar los mensajes más antiguos.

```text
[msg1][msg2][msg3][msg4][prompt]
              ↓
          [msg3][msg4][prompt]
```

Ventaja: simple y barato.

Riesgo: puede borrar decisiones críticas tomadas al inicio.

Úsalo solo cuando el historial antiguo no contiene estado relevante.

---

### 2. Sliding window con anclas

Mantiene los mensajes recientes, pero conserva ciertos elementos fijos:

- system prompt;
- decisiones importantes;
- restricciones del usuario;
- resumen del estado;
- solicitud actual.

```text
[system][decisiones][resumen][últimos N mensajes][prompt actual]
```

Es mejor que truncar ciegamente porque separa recencia de importancia.

---

### 3. Resumen progresivo

Convierte historial antiguo en un resumen acumulativo.

```text
Historial antiguo → Resumen de estado → Contexto actual
```

El resumen debe preservar:

- decisiones;
- restricciones;
- entidades;
- tareas pendientes;
- desacuerdos;
- errores corregidos.

No debe preservar saludos, repeticiones o pasos irrelevantes.

---

### 4. Recuperación externa

En lugar de mantener todo en la ventana, almacena información fuera y recupérala cuando sea relevante.

```text
Corpus externo / memoria / base vectorial
          │
          ▼
Retriever selecciona fragmentos
          │
          ▼
Context window actual
```

Esta estrategia es base para RAG y agentes con memoria.

---

### 5. Compresión estructurada

No todos los datos deben resumirse en lenguaje natural. A veces conviene transformar contexto a estructuras compactas:

```yaml
decisiones:
  - id: D1
    decision: Usar PostgreSQL para persistencia transaccional
    motivo: requisitos ACID
restricciones:
  - No usar servicios fuera de la región EU
pendientes:
  - Confirmar volumen esperado de escritura
```

La estructura reduce ambigüedad y facilita actualización.

---

## El problema lost-in-the-middle

En contextos largos, los modelos tienden a usar mejor la información al inicio y al final que la información enterrada en el medio.

```text
[Inicio visible] [zona media con menor atención efectiva] [final visible]
```

Mitigaciones:

- colocar instrucciones críticas al inicio;
- colocar la pregunta actual al final;
- repetir referencias esenciales de forma compacta;
- dividir tareas largas en llamadas separadas;
- recuperar menos fragmentos pero más relevantes;
- ordenar documentos por utilidad, no por fecha arbitraria.

---

## Degradación controlada

Un sistema robusto debe especificar qué hacer cuando no cabe todo.

Ejemplo de política:

```text
Si el contexto excede el presupuesto:
1. Reducir tool outputs a errores y métricas clave.
2. Limitar RAG a los 5 fragmentos con mayor relevancia.
3. Sustituir historial antiguo por resumen de estado.
4. Eliminar ejemplos few-shot.
5. Si aún excede, pedir al usuario acotar la tarea.
```

La degradación controlada es preferible a truncamiento silencioso.

---

## Observabilidad del presupuesto

Registra por llamada:

| Métrica | Uso |
|---------|-----|
| tokens_system | Detectar crecimiento de instrucciones |
| tokens_history | Detectar conversaciones que se vuelven caras |
| tokens_rag | Ajustar top-k y tamaño de chunks |
| tokens_tools | Controlar outputs excesivos |
| tokens_user | Manejar inputs largos |
| tokens_output_max | Evitar respuestas cortadas |
| total_tokens | Coste y latencia |

Sin estas métricas, la gestión de contexto se vuelve adivinanza.

---

## Buenas prácticas

- Reserva tokens de salida antes de construir el prompt final.
- Define presupuestos por bloque desde el diseño.
- Conserva decisiones y restricciones antes que mensajes completos.
- Usa resúmenes estructurados para estado persistente.
- Diseña una política de degradación explícita.
- Registra el desglose de tokens por llamada.

---

## Errores comunes

### 1. Usar la ventana máxima como objetivo

Que el modelo acepte 128K tokens no significa que debas usarlos. Más contexto puede empeorar calidad y latencia.

### 2. Truncar por recencia únicamente

Lo reciente no siempre es lo importante. Una restricción antigua puede seguir gobernando la tarea actual.

### 3. No reservar espacio para la salida

El modelo puede cortar la respuesta o fallar en completar formatos extensos.

### 4. Ignorar el coste de tool outputs

Logs, diffs y resultados de búsqueda pueden consumir más contexto que el propio prompt.

---

## Ejercicio

Diseña un presupuesto para un asistente que responde preguntas sobre documentación interna.

Supuestos:

- modelo con 64K tokens de context window;
- respuesta máxima esperada: 4K tokens;
- historial conversacional largo;
- RAG sobre 200 documentos;
- tool output opcional para búsqueda keyword.

Entrega:

1. tabla de presupuesto por bloque;
2. política de degradación cuando se exceda el límite;
3. criterio para decidir cuántos fragmentos RAG incluir;
4. qué métricas registrarías.

---

## Resumen

- La context window es un recurso compartido entre entrada y salida.
- Cada bloque del contexto necesita un presupuesto explícito.
- Truncamiento, resumen, memoria externa y compresión son estrategias complementarias.
- Lost-in-the-middle obliga a pensar en orden y densidad de información.
- La degradación controlada evita fallos silenciosos cuando no cabe todo.

---

## Próximo capítulo

En el siguiente capítulo profundizaremos en [compresión y resumen de contexto](./04-Compresion-y-Resumen.md): cómo reducir tokens sin destruir la información operativa.

