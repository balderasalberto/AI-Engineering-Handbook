# Decisions · Architecture Decision Records

Esta carpeta documenta las decisiones de diseño del AI Engineering Handbook usando el formato **ADR (Architecture Decision Record)**.

---

## ¿Qué es un ADR?

Un Architecture Decision Record es un documento corto que captura una decisión arquitectónica o editorial importante: el contexto que la motivó, la decisión tomada, las alternativas que se descartaron y las consecuencias esperadas.

Los ADRs no son documentación de implementación. Son el registro de *por qué* el proyecto es como es.

---

## ¿Por qué usamos ADRs en un handbook?

Un handbook técnico toma decisiones editoriales y estructurales constantemente:

- ¿Enseñamos herramientas o principios?
- ¿Usamos Mermaid o ASCII para los diagramas?
- ¿Los ejemplos de código son en Python, Java o agnósticos?
- ¿Mantenemos un glosario bilingüe?

Sin un registro explícito, esas decisiones se pierden o se contradicen con el tiempo. Con ADRs, cualquier colaborador puede entender el razonamiento detrás de cada elección y proponer cambios documentados.

Además, esta carpeta es en sí misma un ejemplo práctico de una práctica estándar en proyectos de software profesional.

---

## Catálogo de decisiones

| ID | Título | Estado | Fecha |
|----|--------|--------|-------|
| [ADR-001](./ADR-001-Handbook-Principles.md) | El handbook enseñará principios antes que herramientas | ✅ Aceptado | 2026-08-07 |

---

## Estados posibles

| Estado | Significado |
|--------|-------------|
| ✅ Aceptado | Decisión vigente y aplicada |
| 🔄 En revisión | Se está evaluando un cambio |
| ❌ Reemplazado | Superada por una decisión posterior (se indica cuál) |
| 🗃️ Obsoleto | Ya no aplica por cambio de contexto |

---

## Cómo proponer un nuevo ADR

1. Crea un archivo `ADR-00X-Titulo-Descriptivo.md` usando la plantilla de ADR-001 como base.
2. Rellena todas las secciones: Contexto, Decisión, Consecuencias, Alternativas consideradas.
3. Establece el estado como `🔄 En revisión`.
4. Abre una PR o discusión en el repositorio.
5. Una vez acordada, actualiza el estado a `✅ Aceptado` y añádela al catálogo de esta página.

