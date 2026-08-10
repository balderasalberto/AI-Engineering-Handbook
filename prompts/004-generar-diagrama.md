# 004 · Generar diagrama

> **Artefacto:** `diagrams/NombreDiagrama.md` o bloque embebido en un capítulo
> **Confianza del output:** 🟡 Revisar con atención

---

## Propósito

Generar diagramas técnicos en formato texto plano (ASCII art o Mermaid) que ilustren conceptos de los capítulos del handbook. Los diagramas deben añadir información que el texto solo no puede transmitir eficientemente: flujos, jerarquías, relaciones, secuencias temporales o comparaciones estructurales.

---

## Cuándo usar este prompt

- Cuando un concepto implica un flujo de datos o de control con múltiples pasos.
- Cuando necesitas mostrar la relación estructural entre componentes de un sistema.
- Cuando quieres comparar dos enfoques o arquitecturas de forma visual.
- Cuando un capítulo tiene demasiado texto y un diagrama descomprimiría la lectura.

**No uses diagramas** para decorar. Cada diagrama debe justificarse por la información que aporta.

---

## Variables

| Variable | Descripción | Ejemplo |
|----------|-------------|---------|
| `{{CONCEPTO}}` | El concepto o proceso que debe ilustrar el diagrama | `Flujo de tokenización BPE` |
| `{{TIPO_DIAGRAMA}}` | Tipo de representación deseada | `flujo`, `arquitectura`, `secuencia`, `comparación`, `jerarquía` |
| `{{FORMATO}}` | Formato de salida | `ASCII` o `Mermaid` |
| `{{CAPITULO_ORIGEN}}` | Capítulo en el que se usará el diagrama | `03 — Tokenizer y Tokens` |
| `{{COMPONENTES}}` | Lista de elementos que deben aparecer en el diagrama | Ver ejemplo abajo |
| `{{RESTRICCIONES}}` | Limitaciones de formato o contenido | `Máximo 80 columnas de ancho. Sin emojis.` |

---

## Prompt

```
Actúa como un Technical Writer especializado en diagramas técnicos para documentación de ingeniería de software.

Necesito un diagrama para el AI Engineering Handbook.

Concepto a ilustrar: {{CONCEPTO}}
Tipo de diagrama: {{TIPO_DIAGRAMA}}
Formato: {{FORMATO}}
Capítulo donde se usará: {{CAPITULO_ORIGEN}}

Componentes que deben aparecer en el diagrama:
{{COMPONENTES}}

Restricciones:
{{RESTRICCIONES}}

Requisitos del diagrama:

1. Debe ser técnicamente preciso. Si el concepto tiene una representación estándar en la literatura de IA/ML, úsala como referencia.
2. Debe ser legible en un terminal de 80 columnas (para formato ASCII).
3. Debe añadir información que el texto no puede transmitir fácilmente por sí solo.
4. No debe incluir más información de la necesaria: prioriza claridad sobre exhaustividad.
5. Si usas Mermaid, el código debe ser válido y renderizable en GitHub Markdown.
6. Incluye un título breve para el diagrama y una línea de descripción de qué representa.

Genera también:
- Una descripción de una línea para usar como caption bajo el diagrama.
- Una nota indicando en qué parte del capítulo recomiendas insertar el diagrama y por qué.
```

---

## Criterios de calidad esperados

El output es aceptable si cumple:

- [ ] El diagrama es técnicamente correcto para el concepto que ilustra.
- [ ] Para ASCII: el diagrama es legible en 80 columnas y los caracteres de borde son consistentes (`─`, `│`, `┌`, `┐`, `└`, `┘`, `├`, `┤`, `▼`, `▲`, `►`, `◄`).
- [ ] Para Mermaid: el código es válido y no genera errores de sintaxis al renderizarlo.
- [ ] El diagrama no repite información que ya está en el texto de forma más clara.
- [ ] La nota de ubicación explica el valor pedagógico del diagrama en ese punto del capítulo.

---

## Notas de uso

- Para diagramas complejos (más de 8 nodos o componentes), el formato Mermaid suele producir mejores resultados que ASCII.
- Para diagramas de flujo simples o representaciones de stacks, ASCII es más portable y no requiere soporte de renderizado especial.
- Los diagramas reutilizables entre varios capítulos deben guardarse en `/diagrams/` con un nombre descriptivo. Los diagramas específicos de un capítulo pueden embeberse directamente en el `.md` del capítulo.
- Si el diagrama representa una arquitectura de referencia del handbook (ej. anatomía de un agente, flujo de una pipeline RAG), considera añadirlo también al `diagrams/README.md`.

---

## Ejemplo de llamada

```
Concepto: Flujo completo de una llamada a un LLM con Tool Use
Tipo: flujo
Formato: ASCII
Capítulo origen: 03 — Tools
Componentes: Usuario, Aplicación, LLM, Tool (función), Resultado
Restricciones: Máximo 80 columnas. Mostrar dirección de cada flecha de datos.
```

---

## Historial de cambios

| Fecha | Cambio |
|-------|--------|
| 2026-08-07 | Versión inicial |

