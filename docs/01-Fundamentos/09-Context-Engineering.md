# Context Engineering

> *La calidad de un sistema basado en LLM depende menos de una frase brillante y más de qué información entra al contexto, en qué orden y bajo qué restricciones.*

---

## Objetivo

Introducir **Context Engineering** como disciplina de diseño: la práctica de construir deliberadamente el contexto que recibe un LLM para producir salidas más fiables, útiles y controlables.

---

## ¿Por qué este capítulo es importante?

Prompt Engineering suele centrarse en cómo escribir instrucciones. Context Engineering amplía el problema: no sólo importa la instrucción, sino todo lo que rodea al modelo.

Un sistema real puede incluir:

- system prompt;
- historial de conversación;
- memoria de usuario;
- documentos recuperados;
- resultados de tools;
- ejemplos;
- restricciones de formato;
- políticas de seguridad.

Todo eso compite por espacio dentro de la context window.

---

## Definición

**Context Engineering** es la disciplina de seleccionar, estructurar, comprimir, ordenar y actualizar la información que se entrega a un LLM para maximizar la calidad de la salida bajo restricciones de coste, latencia y seguridad.

---

## Prompt Engineering vs Context Engineering

| Prompt Engineering | Context Engineering |
|--------------------|---------------------|
| Se centra en instrucciones | Se centra en el contexto completo |
| Suele ser manual | Puede ser dinámico y programático |
| Optimiza wording | Optimiza información, orden y restricciones |
| Funciona bien en tareas simples | Es necesario en sistemas de producción |

---

## Anatomía de un contexto

```mermaid
flowchart TD
	subgraph Contexto["Contexto construido por la aplicación"]
		System["System Prompt"]
		Reglas["Reglas / políticas / rol"]
		Memoria["Memoria relevante"]
		Documentos["Documentos recuperados"]
		Historial["Historial resumido"]
		Prompt["Prompt actual del usuario"]
		Restricciones["Restricciones de salida"]
	end

	System --> Reglas --> Memoria --> Documentos --> Historial --> Prompt --> Restricciones
```

La aplicación decide qué entra, qué se descarta y en qué orden aparece.

---

## Operaciones sobre contexto

| Operación | Objetivo |
|-----------|----------|
| Selección | Elegir información relevante |
| Ordenación | Ubicar información crítica donde el modelo la use mejor |
| Compresión | Reducir tokens sin perder significado clave |
| Recuperación | Traer datos externos bajo demanda |
| Validación | Evitar contexto contradictorio o inseguro |
| Actualización | Mantener contexto coherente durante la sesión |

---

## Contexto como contrato

En producción, el contexto debe entenderse como un contrato entre la aplicación y el modelo.

```mermaid
flowchart LR
	Aplicacion["Aplicación"] -->|"entrega información suficiente"| Contexto["Contexto"]
	Aplicacion -->|"expresa restricciones claras"| Contexto
	Aplicacion -->|"evita datos contradictorios"| Contexto
	Aplicacion -->|"indica formato esperado"| Contexto

	Contexto --> Modelo["Modelo"]
	Modelo -->|"genera dentro del marco"| Salida["Salida"]
	Modelo -->|"usa el contexto disponible"| Salida
	Modelo -->|"sigue restricciones lo mejor posible"| Salida
```

---

## Idea clave

> Prompt Engineering escribe instrucciones. Context Engineering diseña el entorno informativo completo en el que el modelo opera.

---

## Buenas prácticas

- Diseña plantillas de contexto, no prompts improvisados.
- Separa instrucciones, datos, ejemplos y restricciones.
- Mide tokens por bloque de contexto.
- Usa recuperación externa para información grande o cambiante.
- Resume historial cuando no sea necesario conservarlo literalmente.
- Evalúa el contexto con casos reales y adversariales.

---

## Errores comunes

### Error 1
Meter todos los documentos en el prompt “por si acaso”. Aumenta coste, latencia y riesgo de pérdida de atención.

### Error 2
Mezclar instrucciones, datos y formato sin delimitadores claros.

### Error 3
Pensar que un prompt bueno compensa información insuficiente o contradictoria.

---

## 🤔 Preguntas para reflexionar

1. ¿Qué parte de una respuesta mala se debe al modelo y qué parte al contexto mal diseñado?
2. ¿Qué información debería estar siempre en el system prompt y cuál debería recuperarse bajo demanda?
3. ¿Cómo cambia el diseño cuando el contexto se construye dinámicamente?

---

## Ejercicio

Diseña el contexto para un asistente que revisa pull requests.

Incluye:

- reglas del equipo;
- diff del PR;
- historial relevante del repositorio;
- estilo de respuesta;
- restricciones de seguridad.

Después decide qué información debe estar siempre presente y cuál debe recuperarse sólo si hace falta.

---

## Resumen

- Context Engineering diseña el contexto completo, no sólo el wording del prompt.
- El contexto incluye instrucciones, memoria, documentos, historial, tools y restricciones.
- Selección, ordenación, compresión y recuperación son operaciones centrales.
- Un buen contexto reduce alucinaciones, coste y comportamiento impredecible.
- Este concepto conecta los fundamentos con Tools, Agents, RAG y Evaluations.

---

## Próxima sesión

**[10 — Construyendo el modelo mental de un AI Engineer](./10-Construyendo-el-modelo-mental-de-un-AI-Engineer.md)**

Antes de avanzar hacia Tools y Agents, integraremos todos los conceptos del bloque en un único modelo mental operativo.
