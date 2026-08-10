# Compresión y resumen de contexto

## Objetivo

Aprender técnicas para reducir el tamaño del contexto preservando la información necesaria para que el modelo ejecute una tarea correctamente.

La compresión de contexto no busca “hacerlo más corto” de forma genérica. Busca maximizar la **densidad de información útil por token**.

---

## ¿Por qué este capítulo es importante?

En sistemas reales, la información relevante casi siempre excede el presupuesto ideal de tokens.

Puedes tener:

- conversaciones largas;
- documentos extensos;
- logs voluminosos;
- diffs grandes;
- múltiples resultados de herramientas;
- respuestas previas del modelo;
- requisitos contradictorios;
- decisiones acumuladas.

Si lo insertas todo, pagas coste y ruido. Si lo descartas mal, pierdes hechos críticos. La compresión es el mecanismo intermedio.

---

## Qué significa comprimir contexto

> **Comprimir contexto** es transformar información extensa en una representación más compacta que conserve las señales necesarias para una tarea.

No toda compresión es resumen narrativo.

| Técnica | Salida típica | Uso |
|---------|---------------|-----|
| Resumen | Texto breve | Conversaciones y documentos |
| Extracción | Lista de hechos | Reglas, entidades, decisiones |
| Normalización | Estructura consistente | Datos heterogéneos |
| Deduplicación | Conjunto sin repetidos | Historial y resultados RAG |
| Priorización | Ranking | Selección bajo presupuesto |
| Abstracción | Conceptos de alto nivel | Planificación y análisis |
| Minificación | Texto reducido | Logs, JSON, código o trazas |

---

## Resumen vs extracción

Una distinción crítica:

| Enfoque | Pregunta | Riesgo |
|---------|----------|--------|
| Resumen | ¿De qué trata esto? | Puede omitir detalles operativos |
| Extracción | ¿Qué hechos necesito conservar? | Puede perder narrativa o causalidad |

Ejemplo de conversación:

```text
Usuario: Necesitamos desplegar en EU por compliance.
Asistente: Entonces evitaremos servicios fuera de EU.
Usuario: Además no podemos usar Redis gestionado.
```

Resumen débil:

```text
Se discutieron restricciones de infraestructura.
```

Extracción útil:

```yaml
restricciones:
  - desplegar únicamente en región EU por compliance
  - no usar Redis gestionado
```

Para Context Engineering, la extracción suele ser más valiosa que el resumen genérico.

---

## Qué preservar siempre

Al comprimir, prioriza información con impacto operativo:

- decisiones tomadas;
- restricciones vigentes;
- hechos verificados;
- entidades y nombres exactos;
- IDs, rutas, versiones, fechas;
- errores ya diagnosticados;
- preferencias explícitas;
- tareas pendientes;
- incertidumbres abiertas;
- supuestos.

Información normalmente descartable:

- saludos;
- repeticiones;
- razonamiento intermedio ya superado;
- alternativas descartadas sin consecuencia;
- explicaciones largas que no cambian la decisión;
- logs completos cuando solo importa el error raíz.

---

## Patrones de compresión

### 1. Resumen progresivo

Mantiene un estado acumulado que se actualiza con cada interacción.

```text
estado_resumido_n + nuevos_mensajes → estado_resumido_n+1
```

Debe incluir una instrucción de conservación:

```text
Actualiza el resumen preservando decisiones, restricciones, entidades, tareas pendientes y desacuerdos. Elimina saludos, repeticiones y detalles sin impacto operativo.
```

Riesgo: errores pequeños pueden acumularse. Requiere revisión o regeneración periódica desde fuentes originales.

---

### 2. Memoria estructurada

Convierte contexto conversacional en campos.

```yaml
usuario:
  preferencias:
    - respuestas concisas con ejemplos técnicos
proyecto:
  lenguaje: Python
  restriccion: no introducir servicios gestionados nuevos
decisiones:
  - usar Postgres como storage primario
pendientes:
  - validar volumen de escrituras
```

Ventaja: fácil de recuperar, filtrar y actualizar.

Riesgo: fuerza una taxonomía; puede perder matices.

---

### 3. Compresión por tarea

No existe un resumen universal. El resumen correcto depende de la tarea.

Para revisar seguridad, preserva:

- credenciales;
- permisos;
- entrada no confiable;
- cifrado;
- dependencias;
- límites de acceso.

Para estimar coste, preserva:

- volúmenes;
- frecuencia;
- tamaño de payloads;
- proveedores;
- límites de throughput.

La misma fuente debe comprimirse distinto según la pregunta.

---

### 4. Deduplicación semántica

RAG y búsqueda keyword suelen traer fragmentos repetidos.

Antes de insertar contexto:

1. agrupa fragmentos por fuente;
2. elimina duplicados exactos;
3. fusiona fragmentos que dicen lo mismo;
4. conserva la versión más específica;
5. registra fuentes combinadas.

Esto reduce tokens sin perder cobertura.

---

### 5. Compresión de tool outputs

Los outputs de herramientas deben transformarse en señales.

Log extenso:

```text
500 líneas de stacktrace...
```

Contexto útil:

```text
Tool: pytest
Status: failed
Fallo raíz: test_context_budget rechaza prompts > 8000 tokens
Archivo: tests/test_budget.py:42
Mensaje: expected <=8000, got 10321
```

El modelo no necesita todo el ruido para proponer el siguiente paso.

---

## Evaluar una compresión

Una compresión es buena si permite responder las preguntas relevantes sin volver a leer la fuente completa.

Checklist:

| Pregunta | Sí/No |
|----------|-------|
| ¿Conserva decisiones y restricciones? | |
| ¿Conserva entidades exactas? | |
| ¿Distingue hechos de inferencias? | |
| ¿Marca incertidumbre? | |
| ¿Elimina ruido evidente? | |
| ¿Incluye fuente o referencia cuando importa? | |
| ¿Está orientada a la tarea actual? | |

---

## Antipatrón: resumen bonito pero inútil

Los LLMs son buenos produciendo resúmenes fluidos. Eso no significa que el resumen sea útil para ingeniería.

Resumen bonito:

```text
El equipo discutió varias opciones de arquitectura y acordó seguir un enfoque pragmático considerando restricciones de negocio.
```

Resumen operativo:

```yaml
decision: usar arquitectura modular monolítica para MVP
motivos:
  - equipo pequeño
  - plazo de 6 semanas
  - bajo volumen inicial
restricciones:
  - no introducir Kafka en MVP
riesgos:
  - migración futura si crece procesamiento asíncrono
```

La segunda versión es menos elegante, pero mucho más útil.

---

## Buenas prácticas

- Define la tarea antes de resumir.
- Prefiere extracción estructurada para decisiones, restricciones y hechos.
- Conserva fuentes cuando el dato pueda ser discutido.
- Separa hechos, inferencias y dudas.
- Recalcula resúmenes críticos desde fuentes originales periódicamente.
- Mide si la compresión reduce tokens sin degradar la calidad de respuesta.

---

## Errores comunes

### 1. Pedir “resume esto” sin criterio

El modelo optimizará fluidez, no utilidad operativa.

### 2. Perder nombres exactos

En ingeniería, `billing-service` y `billing-worker` no son intercambiables.

### 3. Fusionar hechos incompatibles

Al comprimir documentos con versiones diferentes, puedes crear una regla que nunca existió.

### 4. No conservar incertidumbre

Un resumen que convierte dudas en hechos aumenta riesgo de alucinación.

---

## Ejercicio

Comprime el siguiente contexto:

```text
El usuario pidió una arquitectura para procesar facturas. Primero propuso usar Kafka, pero luego aclaró que el equipo no tiene experiencia operándolo y que el MVP debe estar listo en seis semanas. También indicó que todo debe desplegarse en EU. El asistente sugirió SQS, pero el usuario respondió que la empresa solo permite Azure. Finalmente se acordó evaluar Azure Service Bus, pero queda pendiente confirmar volumen mensual de facturas.
```

Entrega dos versiones:

1. resumen narrativo de máximo 40 palabras;
2. memoria estructurada en YAML con decisiones, restricciones, pendientes y riesgos.

Criterio de éxito: la versión estructurada debe permitir continuar la conversación sin recuperar el texto original.

---

## Resumen

- Comprimir contexto significa preservar señal operativa, no solo reducir longitud.
- Resumen y extracción resuelven problemas distintos.
- Decisiones, restricciones, entidades, incertidumbres y fuentes suelen ser más importantes que narrativa.
- La compresión debe adaptarse a la tarea.
- Una mala compresión puede convertir información ambigua en falsa certeza.

---

## Próximo capítulo

En el siguiente capítulo estudiaremos [system prompts efectivos](./05-System-Prompts-Efectivos.md): cómo diseñar instrucciones estables que gobiernen el comportamiento del modelo sin mezclar datos dinámicos.

