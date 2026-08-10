# ADR-001 · El handbook enseñará principios antes que herramientas

| Campo | Valor |
|-------|-------|
| **ID** | ADR-001 |
| **Título** | El handbook enseñará principios antes que herramientas |
| **Estado** | ✅ Aceptado |
| **Fecha** | 2026-08-07 |
| **Autores** | Equipo del handbook |
| **Revisado por** | — |

---

## Contexto

El ecosistema de AI Engineering evoluciona a una velocidad inusualmente alta. Los frameworks cambian de versión mayor cada pocos meses. Los modelos que son referencia hoy pueden quedar obsoletos en seis meses. Las APIs de los proveedores añaden o deprecan funcionalidades con frecuencia.

En este contexto, un handbook que se centre en enseñar herramientas específicas tiene una vida útil corta y requiere mantenimiento constante para no desinformar.

Al mismo tiempo, los principios que gobiernan cómo funciona un LLM, cómo se gestiona el contexto, cómo se diseña una tool o cómo se evalúa un sistema —son estables. Cambia la sintaxis; no cambia la mecánica.

---

## Decisión

**El handbook priorizará la enseñanza de principios, modelos mentales y patrones de ingeniería por encima de la enseñanza de herramientas, frameworks o sintaxis específicas.**

Cuando se usen herramientas concretas, serán ejemplos que ilustran el principio, no el objeto de estudio en sí mismo.

---

## Consecuencias positivas

- El contenido permanece relevante aunque cambien los frameworks.
- El lector puede aplicar lo aprendido a cualquier stack tecnológico o proveedor de modelos.
- El handbook sirve como referencia a largo plazo, no solo como guía de inicio rápido.
- Se reduce drásticamente el coste de mantenimiento del repositorio.

---

## Consecuencias negativas y compensaciones

- El handbook puede parecer abstracto en los primeros módulos para lectores que prefieren aprender haciendo.
  - **Compensación:** cada módulo incluye ejercicios prácticos en `exercises/` y ejemplos de código en `examples/` que anclan los principios en implementaciones concretas.
- Los ejemplos de código pueden quedar desactualizados aunque el principio sea válido.
  - **Compensación:** los ejemplos se etiquetan con la versión de la herramienta usada y se revisan periódicamente.

---

## Alternativas consideradas

### Alternativa A: Handbook centrado en un stack específico
Enseñar AI Engineering usando exclusivamente LangChain + OpenAI + Python como pila de referencia.

**Rechazada porque:** ata el conocimiento a una tecnología que puede cambiar radicalmente o perder relevancia, como ha ocurrido con frameworks anteriores del ecosistema.

### Alternativa B: Handbook dual (principios + tutorial por herramienta)
Mantener dos ramas paralelas: una teórica y una práctica por framework.

**Rechazada porque:** duplica el esfuerzo de mantenimiento y fragmenta la audiencia sin aportar ventajas claras sobre la decisión adoptada.

---

## Criterios de aplicación

Esta decisión se aplica de la siguiente forma en cada tipo de artefacto del handbook:

| Artefacto | Aplicación |
|-----------|------------|
| Capítulos | El concepto central es el principio. Las herramientas aparecen como "por ejemplo..." |
| Ejercicios | Se plantean en términos del principio; la herramienta es una opción, no un requisito |
| Ejemplos de código | Se etiquetan con lenguaje y versión; no se asume que son la única forma de implementar |
| Diagramas | Representan arquitecturas y flujos, independientes de implementación |
| Prompts | Son patrones reutilizables, no atados a un modelo o proveedor específico |

---

## Referencias

- *Designing Data-Intensive Applications* — Martin Kleppmann (modelo de handbook técnico duradero)
- *A Philosophy of Software Design* — John Ousterhout (principios sobre herramientas)
- Práctica de ADRs en proyectos de software: [adr.github.io](https://adr.github.io)

