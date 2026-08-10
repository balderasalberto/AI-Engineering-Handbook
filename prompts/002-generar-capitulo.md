# 002 · Generar capítulo

> **Artefacto:** `docs/0X-NombreModulo/0Y-Titulo.md`
> **Confianza del output:** 🟡 Revisar con atención

---

## Propósito

Generar un capítulo completo del handbook con la estructura, el tono y el nivel de profundidad técnica esperados. El capítulo debe funcionar como material de referencia autónomo: un ingeniero puede leerlo de forma independiente y extraer valor sin haber leído el módulo completo.

---

## Cuándo usar este prompt

- Cuando necesitas escribir un capítulo nuevo desde cero.
- Cuando tienes notas o un borrador y quieres convertirlos en un capítulo con la estructura completa del handbook.

**No uses este prompt** para revisar o mejorar un capítulo ya escrito. Para eso usa `003-revisar-capitulo.md`.

---

## Variables

| Variable | Descripción | Ejemplo |
|----------|-------------|---------|
| `{{NUMERO_MODULO}}` | Número del módulo al que pertenece | `02` |
| `{{NOMBRE_MODULO}}` | Nombre del módulo | `Context Engineering` |
| `{{NUMERO_CAPITULO}}` | Número de orden del capítulo dentro del módulo | `03` |
| `{{TITULO_CAPITULO}}` | Título del capítulo | `Técnicas de compresión de contexto` |
| `{{CAPITULO_ANTERIOR}}` | Título del capítulo anterior (para el enlace de cierre) | `Anatomía del contexto` |
| `{{CAPITULO_SIGUIENTE}}` | Título del capítulo siguiente (para el enlace de cierre) | `RAG: Retrieval-Augmented Generation` |
| `{{CONCEPTOS_CLAVE}}` | Lista de conceptos que debe cubrir el capítulo | Ver ejemplo abajo |
| `{{AUDIENCIA}}` | Perfil del lector | `Ingeniero de software con conocimientos básicos de LLMs` |
| `{{NOTAS_ADICIONALES}}` | Restricciones, énfasis o contexto extra para la generación | `Incluir ejemplos en Python con la librería tiktoken` |

---

## Prompt

```
Actúa como un Technical Writer especializado en Inteligencia Artificial con experiencia en documentación de sistemas de producción.

Estoy construyendo el AI Engineering Handbook. Es un repositorio técnico dirigido a ingenieros de software con experiencia que están aprendiendo AI Engineering.

Genera el capítulo {{NUMERO_CAPITULO}} del módulo {{NUMERO_MODULO}} — {{NOMBRE_MODULO}}.

Título del capítulo: {{TITULO_CAPITULO}}
Audiencia: {{AUDIENCIA}}
Capítulo anterior: {{CAPITULO_ANTERIOR}}
Capítulo siguiente: {{CAPITULO_SIGUIENTE}}

Conceptos que debe cubrir este capítulo:
{{CONCEPTOS_CLAVE}}

Notas adicionales:
{{NOTAS_ADICIONALES}}

El capítulo debe seguir EXACTAMENTE esta estructura:

1. Título principal (H1)
2. ## Objetivo — qué aprenderá el lector y por qué importa para construir sistemas reales.
3. ## ¿Por qué este capítulo es importante? — conecta el concepto con un problema concreto de producción.
4. ## [Secciones de contenido] — tantas secciones H2 como sean necesarias para cubrir los conceptos de forma progresiva. Usa diagramas ASCII cuando ayuden a visualizar el concepto. Usa bloques de código cuando haya ejemplos técnicos.
5. ## Analogía — una analogía precisa que ilumine el concepto sin simplificarlo en exceso.
6. ## Buenas prácticas — lista de decisiones técnicas recomendadas, concretas y accionables.
7. ## Errores comunes — entre 2 y 4 errores frecuentes con su descripción y consecuencia.
8. ## Ejercicio — un ejercicio práctico que el lector pueda resolver sin herramientas especiales.
9. ## Resumen — lista de los puntos clave del capítulo en formato bullet.
10. ## Próximo capítulo — una frase que explica por qué el siguiente capítulo es el paso natural.

Restricciones de estilo:
- Tono técnico y directo. Sin introducción divulgativa ni lenguaje motivacional.
- Profundidad de ingeniero, no de divulgador. El lector tiene experiencia técnica.
- Los ejemplos de código deben ser funcionales y minimalistas.
- Los diagramas ASCII deben ser precisos y legibles en un terminal de 80 columnas.
- Usa Markdown estándar compatible con GitHub.
- No generes contenido que no se pueda verificar técnicamente.
```

---

## Criterios de calidad esperados

El output es aceptable si cumple:

- [ ] Sigue la estructura de 10 secciones obligatorias sin omisiones.
- [ ] El objetivo declara explícitamente qué podrá hacer el lector tras el capítulo.
- [ ] Cada sección de contenido avanza de menor a mayor complejidad.
- [ ] Los diagramas ASCII son legibles y añaden información que el texto solo no transmite bien.
- [ ] Los errores comunes describen consecuencias reales, no advertencias genéricas.
- [ ] El ejercicio puede resolverse sin instalar software (o con requisitos mínimos claramente indicados).
- [ ] El resumen contiene exactamente los puntos que el capítulo desarrolló, sin añadir conceptos nuevos.

---

## Notas de uso

- Para mejorar la consistencia de tono, pega uno de los capítulos existentes del handbook antes del prompt y añade la instrucción: *"Usa el mismo tono y nivel de detalle que el capítulo de ejemplo."*
- Si el capítulo debe incluir ejemplos de código en un lenguaje específico, indícalo en `{{NOTAS_ADICIONALES}}`.
- Los capítulos con conceptos muy matemáticos (atención, embeddings, probabilidad) requieren supervisión más cuidadosa del output.

---

## Historial de cambios

| Fecha | Cambio |
|-------|--------|
| 2026-08-07 | Versión inicial |

