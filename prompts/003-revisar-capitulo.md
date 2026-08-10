ut# 003 · Revisar capítulo

> **Artefacto:** Versión mejorada de un capítulo existente
> **Confianza del output:** 🔴 Revisar en profundidad

---

## Propósito

Auditar un capítulo existente del handbook e identificar problemas de estructura, precisión técnica, tono, coherencia y completitud. El output es un informe de revisión con observaciones priorizadas y, opcionalmente, una versión corregida del capítulo.

---

## Cuándo usar este prompt

- Después de generar un capítulo con `002-generar-capitulo.md` y antes de publicarlo.
- Cuando un capítulo lleva tiempo publicado y quieres verificar que sigue siendo técnicamente preciso.
- Cuando un colaborador externo ha escrito o modificado un capítulo y necesitas validarlo.
- Cuando el handbook ha evolucionado y necesitas verificar que un capítulo antiguo sigue siendo coherente con el resto.

---

## Variables

| Variable | Descripción | Ejemplo |
|----------|-------------|---------|
| `{{CONTENIDO_CAPITULO}}` | El texto completo del capítulo a revisar | Pegar el Markdown completo |
| `{{MODULO}}` | Módulo al que pertenece el capítulo | `01 — Fundamentos` |
| `{{CAPITULOS_RELACIONADOS}}` | Títulos de capítulos anteriores y posteriores para verificar coherencia | `Cap 02: Arquitectura, Cap 04: Context Window` |
| `{{MODO_OUTPUT}}` | Qué debe generar el modelo: `informe` o `informe + capítulo corregido` | `informe + capítulo corregido` |

---

## Prompt

```
Actúa como un Technical Writer senior especializado en Inteligencia Artificial y editor técnico de documentación de ingeniería.

Voy a proporcionarte un capítulo del AI Engineering Handbook para que lo audites. El handbook está dirigido a ingenieros de software con experiencia que están aprendiendo AI Engineering.

Módulo: {{MODULO}}
Capítulos relacionados (para verificar coherencia): {{CAPITULOS_RELACIONADOS}}
Modo de output solicitado: {{MODO_OUTPUT}}

Capítulo a revisar:
---
{{CONTENIDO_CAPITULO}}
---

Realiza una auditoría completa del capítulo evaluando los siguientes criterios:

**1. Estructura**
- ¿Sigue la estructura estándar del handbook? (Objetivo, Secciones de contenido, Analogía, Buenas prácticas, Errores comunes, Ejercicio, Resumen, Próximo capítulo)
- ¿Faltan secciones obligatorias?
- ¿Hay secciones que deberían reordenarse?

**2. Precisión técnica**
- ¿Hay afirmaciones técnicamente incorrectas o imprecisas?
- ¿Hay simplificaciones que pueden generar malentendidos en un ingeniero con experiencia?
- ¿Los ejemplos de código son correctos y ejecutables?
- ¿Los diagramas ASCII representan con fidelidad los conceptos descritos?

**3. Tono y estilo**
- ¿El tono es técnico y directo, o hay secciones demasiado divulgativas?
- ¿Hay lenguaje motivacional o relleno que debe eliminarse?
- ¿El nivel de profundidad es consistente a lo largo del capítulo?

**4. Completitud**
- ¿Se cubren todos los conceptos clave que un capítulo con este título debería cubrir?
- ¿Hay conceptos mencionados pero no explicados suficientemente?
- ¿El ejercicio permite al lector verificar que entendió el capítulo?

**5. Coherencia con el handbook**
- ¿El capítulo asume conocimientos que no se han cubierto en capítulos anteriores?
- ¿El capítulo adelanta conceptos que deberían estar en capítulos posteriores?
- ¿Los enlaces al capítulo anterior y siguiente son correctos?

Formato del informe de revisión:

## Resumen ejecutivo
[Una evaluación global en 3-5 líneas]

## Observaciones críticas (bloquean publicación)
[Lista numerada. Si no hay, indica "Ninguna."]

## Observaciones menores (mejoran calidad)
[Lista numerada]

## Sugerencias opcionales
[Lista numerada]

[Si el modo es "informe + capítulo corregido", incluye a continuación el capítulo con todas las correcciones críticas y menores aplicadas]
```

---

## Criterios de calidad esperados

El informe es aceptable si cumple:

- [ ] Distingue claramente entre observaciones que bloquean la publicación y las que son mejoras opcionales.
- [ ] Las observaciones críticas incluyen la ubicación exacta del problema (sección, párrafo o línea).
- [ ] El resumen ejecutivo da una valoración clara: publicable / publicable con cambios menores / requiere revisión mayor.
- [ ] Si se solicita capítulo corregido, las correcciones no alteran el contenido técnico correcto, sólo los problemas identificados.

---

## Notas de uso

- Este prompt tiene el nivel de confianza más bajo de la biblioteca porque editar contenido existente requiere que el modelo sea muy preciso sobre qué cambiar y qué no.
- Si el capítulo es largo (+150 líneas), considera dividirlo en dos llamadas: primera el informe, segunda la corrección.
- Siempre contrasta las "observaciones críticas" con tu propio criterio técnico antes de aplicarlas. El modelo puede señalar como error algo que es una decisión editorial deliberada.

---

## Historial de cambios

| Fecha | Cambio |
|-------|--------|
| 2026-08-07 | Versión inicial |

