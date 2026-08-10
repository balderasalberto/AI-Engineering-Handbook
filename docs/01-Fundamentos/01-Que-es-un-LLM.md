# ¿Qué es realmente un LLM?

> *"Para construir sistemas basados en IA primero debemos dejar de pensar en un LLM como un buscador y empezar a entenderlo como un motor de predicción."*

---

## Objetivo

Comprender qué es un **Large Language Model (LLM)** desde la perspectiva de un ingeniero de software. Este capítulo establece el modelo mental que utilizaremos durante todo el handbook y servirá como base para entender conceptos posteriores como **Agents**, **Tools**, **Skills**, **Specs**, **Harness** y **MCP**.

---

## ¿Por qué este capítulo es importante?

La mayoría de las personas comienza aprendiendo IA utilizando herramientas como ChatGPT o GitHub Copilot. Esto suele generar una idea equivocada: creer que el modelo "sabe" las respuestas o que las busca en algún lugar.

Antes de aprender a construir agentes, debemos entender qué hace realmente un LLM.

---

## El LLM en contexto

Un LLM nunca trabaja aislado en una aplicación moderna. Siempre forma parte de un sistema más amplio:

```mermaid
flowchart LR
    Usuario -->|mensaje| Aplicacion
    Aplicacion -->|prompt| LLM
    LLM -->|tokens generados| Aplicacion
    Aplicacion -->|respuesta| Usuario
```

El modelo es **uno de los componentes** de la aplicación, no la aplicación completa. Esta distinción es fundamental y reaparecerá en cada módulo del handbook.

---

## Definición

Un **Large Language Model (LLM)** es un modelo de inteligencia artificial entrenado para **predecir el siguiente token más probable** utilizando el contexto disponible.

Aunque esta definición parece sencilla, explica prácticamente todo el comportamiento de un LLM moderno.

> **Modelo mental:** Un LLM no busca respuestas; genera una secuencia de tokens probabilísticamente coherente con el contexto recibido.

---

## Lo que un LLM sí hace

Antes de hablar de limitaciones, es importante entender las capacidades reales del modelo. Un LLM puede:

| Capacidad | Descripción |
|-----------|-------------|
| ✅ Resumir | Condensar textos largos manteniendo la información relevante |
| ✅ Clasificar | Categorizar texto según criterios definidos en el prompt |
| ✅ Traducir | Convertir texto entre idiomas con alta fidelidad semántica |
| ✅ Generar código | Producir código funcional en prácticamente cualquier lenguaje |
| ✅ Explicar conceptos | Descomponer ideas complejas adaptando el nivel al contexto |
| ✅ Razonar sobre el contexto | Analizar, comparar y sacar conclusiones a partir de información incluida en el prompt |
| ✅ Seguir instrucciones | Ejecutar tareas estructuradas descritas en lenguaje natural |
| ✅ Transformar formatos | Convertir JSON a Markdown, texto a tabla, prosa a lista, etc. |

Todas estas capacidades emergen de un único mecanismo: la predicción del siguiente token. No son módulos separados; son manifestaciones distintas del mismo proceso.

---

## Lo que un LLM NO hace por sí solo

Es igualmente importante entender que un LLM, por sí mismo, **no**:

* Navega por Internet.
* Consulta una base de datos.
* Lee un repositorio privado.
* Ejecuta código Java.
* Compila un proyecto.
* Accede al reloj del sistema.

> **Distinción crítica:** Un LLM puede *generar texto que represente una acción* —por ejemplo, `{"tool": "search", "query": "precio del dólar"}` — pero necesita que una aplicación externa interprete ese texto y ejecute la acción real. El modelo produce tokens; la aplicación actúa.

Esta diferencia será fundamental cuando lleguemos a **Tool Calling** en el módulo 03. Cuando parece que un modelo "hace" algo, normalmente existe un componente externo que le proporciona esa capacidad.

---

## Cómo funciona un LLM

De forma simplificada, el proceso de generación es el siguiente:

```mermaid
flowchart TD
    Contexto["Contexto actual"] --> Prediccion["Predicción del siguiente token"]
    Prediccion --> Agregar["Se agrega el token al contexto"]
    Agregar --> Repetir["Se repite el proceso"]
    Repetir --> Contexto
```

Este ciclo ocurre cientos o miles de veces hasta completar una respuesta. Cada token generado amplía el contexto que alimenta la siguiente predicción. El modelo no "decide" la respuesta completa de antemano; la construye token a token.

---

## 💡 Idea clave

> **El LLM no es la aplicación. El LLM es uno de los componentes de la aplicación.**

Esta distinción parece obvia ahora, pero en la práctica es el error conceptual más frecuente al diseñar sistemas de IA. Cuando lleguemos a Agents y Harness, esta idea será la base de cada decisión arquitectónica.

---

## Analogía

Imagina que alguien comienza una frase:

> "Había una vez un..."

Tu cerebro anticipa posibles continuaciones:

* rey
* dragón
* bosque
* niño

No existe una única respuesta correcta; existen distintas probabilidades.

Un LLM realiza ese mismo proceso, pero utilizando un modelo entrenado con enormes cantidades de texto y miles de millones de parámetros. La diferencia es la escala: el modelo evalúa miles de tokens candidatos en cada paso y selecciona el más probable dado el contexto completo.

---

## Primer cambio de mentalidad

A partir de este capítulo cambiaremos la siguiente idea:

❌ **"El modelo conoce la respuesta."**

por esta otra:

✅ **"El modelo genera la secuencia de tokens más probable utilizando el contexto disponible."**

Este cambio de perspectiva será fundamental para comprender:

* por qué existen las alucinaciones;
* por qué el contexto es tan importante;
* por qué un buen prompt mejora los resultados;
* por qué se necesitan herramientas (Tools);
* por qué existen los agentes (Agents).

---

## Relación con AI Engineering

Podemos imaginar un LLM como el motor de un automóvil.

```mermaid
flowchart TD
    LLM["LLM<br/>Predicción de tokens"]
```

El motor es esencial, pero no constituye el vehículo completo.

Para construir aplicaciones útiles necesitaremos añadir otros componentes:

* **Tools** para interactuar con sistemas externos.
* **Memory** para mantener información entre interacciones.
* **Agents** para planificar tareas.
* **Skills** para encapsular capacidades especializadas.
* **Evaluations** para medir la calidad de las respuestas.

Todos estos conceptos se estudiarán en los siguientes módulos.

---

## Buenas prácticas

* Piensa siempre en términos de **contexto** y no de "conocimiento almacenado".
* Distingue entre las capacidades del modelo y las capacidades de la aplicación que lo rodea.
* Evita asumir que un modelo tiene acceso a información en tiempo real.
* Cuando el modelo "hace" algo inesperadamente complejo, busca el componente externo que lo hace posible.

---

## Errores comunes

### Error 1
Creer que el modelo "busca" respuestas en Internet. El modelo genera tokens; si tiene acceso a búsqueda web es porque la aplicación lo proporciona mediante una Tool.

### Error 2
Pensar que el modelo siempre dice la verdad. El modelo genera la continuación más probable, no la más correcta. La probabilidad y la veracidad son conceptos distintos.

### Error 3
Confundir las capacidades del modelo con las capacidades de herramientas como ChatGPT o GitHub Copilot. Estas herramientas envuelven el modelo con componentes adicionales que amplían lo que parece capaz de hacer.

---

## 🤔 Preguntas para reflexionar

No hace falta responderlas ahora. Las iremos respondiendo en los siguientes capítulos. Pero vale la pena dejarlas abiertas:

1. Si un LLM no tiene Internet... ¿cómo puede ChatGPT buscar en la Web?
2. Si un LLM no ejecuta código... ¿cómo puede GitHub Copilot ejecutar tests y ver si pasan?
3. Si el modelo no conoce tu repositorio... ¿cómo puede explicarte una clase que nunca ha visto?
4. Si el modelo genera tokens probabilísticamente... ¿cómo es posible que produzca JSON perfectamente estructurado?
5. Si cada llamada al modelo es independiente... ¿cómo mantiene ChatGPT el hilo de una conversación larga?

Guarda estas preguntas. Cuando las puedas responder todas sin dudar, habrás completado los fundamentos del handbook.

---

## Ejercicio

Durante los próximos días, observa cada interacción que tengas con un asistente basado en IA y pregúntate:

> **¿La respuesta proviene únicamente del modelo o intervino algún componente externo?**

Intenta identificar qué parte es el LLM y qué parte es la aplicación que lo envuelve. Usa el diagrama del principio de este capítulo como guía mental.

---

## Resumen

* Un LLM es un modelo probabilístico de **predicción de tokens**.
* Tiene capacidades reales y amplias: resumir, clasificar, traducir, generar código, razonar sobre el contexto.
* No ejecuta acciones externas por sí mismo; puede generar texto que las representa, pero necesita una aplicación externa que las ejecute.
* El LLM es **un componente** de la aplicación, no la aplicación completa.
* La calidad de sus respuestas depende del contexto disponible.
* Comprender este modelo mental es el prerequisito de todo lo demás: Agents, Tools, Context Engineering, Skills y Evaluations.

---

## Próximo capítulo

**[02 — Arquitectura de un LLM](./02-Arquitectura-de-un-LLM.md)**

Ahora que tienes el modelo mental correcto sobre qué hace un LLM, el siguiente paso es entender el mecanismo interno que lo hace posible: el Transformer, los embeddings y el mecanismo de atención. Esto no es teoría académica; es el conocimiento que te permitirá entender por qué el contexto largo es caro, por qué los modelos más grandes no siempre son mejores y qué significa realmente tener 70B de parámetros.
