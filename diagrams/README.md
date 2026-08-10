# Diagrams · AI Engineering Handbook

Esta carpeta contiene los diagramas reutilizables del handbook.

No es un almacén de imágenes aisladas. Es una **biblioteca de componentes visuales estables**. Cada diagrama tiene un nombre canónico y puede ser referenciado desde varios capítulos. Si el diagrama cambia, se actualiza en un único lugar.

---

## Principio de diseño

Los diagramas del handbook siguen el mismo criterio que el código reutilizable:

> Un concepto visual importante debe existir una sola vez, tener un nombre estable y poder evolucionar sin duplicarse.

Esto permite mantener consistencia editorial a medida que el handbook crece.

---

## Convenciones

| Convención | Regla |
|-----------|-------|
| Formato fuente | Mermaid (`.mmd`) |
| Nombres | `kebab-case`, semánticos y estables |
| Exportaciones | `.svg` o `.png` sólo si hacen falta para publicación externa |
| Idioma | Español en etiquetas visibles, inglés técnico cuando el término sea estándar |
| Estilo | Diagramas simples, pocas cajas, dirección de flujo explícita |
| Reutilización | Un diagrama conceptual no debe duplicarse dentro de capítulos |

---

## Nomenclatura estable

Los nombres no deben depender del número de capítulo. Deben describir el concepto:

```text
llm-high-level.mmd
tokenization-flow.mmd
transformer-overview.mmd
agent-lifecycle.mmd
```

Evita nombres como:

```text
chapter-01-diagram.mmd
diagram-new.mmd
final-version-2.mmd
```

---

## Catálogo inicial

| Archivo | Descripción | Usado en |
|---------|-------------|----------|
| [`llm-high-level.mmd`](./llm-high-level.mmd) | Flujo de alto nivel entre usuario, aplicación y LLM | 01-Fundamentos · 01 ¿Qué es un LLM? |
| [`tokenization-flow.mmd`](./tokenization-flow.mmd) | Conversión de texto plano en tokens e IDs numéricos | 01-Fundamentos · 03 Tokenizer y Tokens |
| [`transformer-overview.mmd`](./transformer-overview.mmd) | Vista general de una arquitectura Transformer decoder-only | 01-Fundamentos · 02 Arquitectura de un LLM |
| [`agent-lifecycle.mmd`](./agent-lifecycle.mmd) | Ciclo básico de vida de un agente con planificación, tools y evaluación | 05-Agents |

---

## Guía de estilo Mermaid

Usa esta base cuando crees nuevos diagramas:

```mermaid
flowchart LR
	A[Entrada] --> B[Proceso]
	B --> C[Salida]
```

Reglas prácticas:

- Prefiere `flowchart LR` para flujos de usuario o arquitectura.
- Prefiere `flowchart TD` para pipelines, stacks o capas.
- Usa etiquetas breves. Si una caja requiere más de una línea larga, probablemente debe dividirse.
- Evita colores específicos salvo que comuniquen significado técnico.
- No incluyas detalles de implementación que puedan cambiar rápido.

---

## Herramientas recomendadas

- [Mermaid Live Editor](https://mermaid.live)
- [GitHub Markdown Mermaid](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)
- [Excalidraw](https://excalidraw.com) para bocetos no canónicos
- [draw.io](https://app.diagrams.net) para diagramas que requieran exportación visual avanzada
