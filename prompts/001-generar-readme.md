# 001 · Generar README de módulo

> **Artefacto:** `docs/0X-NombreModulo/README.md`
> **Confianza del output:** 🟢 Revisar rápido

---

## Propósito

Generar el archivo `README.md` que actúa como índice oficial de un módulo del handbook. Este archivo es el punto de entrada del módulo y debe funcionar como documentación de referencia autónoma.

---

## Cuándo usar este prompt

- Cuando inicias un nuevo módulo y necesitas su índice.
- Cuando los capítulos de un módulo ya están definidos (aunque sea parcialmente) y quieres formalizar su estructura.
- Cuando necesitas actualizar el README de un módulo existente tras añadir nuevos capítulos.

**No uses este prompt** para generar el contenido de los capítulos. Para eso usa `002-generar-capitulo.md`.

---

## Variables

| Variable | Descripción | Ejemplo |
|----------|-------------|---------|
| `{{NUMERO_MODULO}}` | Número de orden del módulo (dos dígitos) | `02` |
| `{{NOMBRE_MODULO}}` | Nombre del módulo en formato título | `Context Engineering` |
| `{{NUMERO_TOTAL_MODULOS}}` | Total de módulos del handbook | `11` |
| `{{DESCRIPCION_OBJETIVO}}` | Una frase que describe el problema que resuelve este módulo | `Diseñar el contexto de forma deliberada para obtener resultados predecibles` |
| `{{LISTA_CAPITULOS}}` | Lista con número, título y breve descripción de cada capítulo | Ver ejemplo abajo |
| `{{MODULO_ANTERIOR}}` | Nombre y ruta del módulo anterior | `01-Fundamentos` |
| `{{MODULO_SIGUIENTE}}` | Nombre y ruta del módulo siguiente | `03-Tools` |
| `{{AUDIENCIA}}` | Descripción del perfil del lector objetivo | `Ingenieros de software que ya comprenden qué es un LLM` |

---

## Prompt

```
Actúa como un Technical Writer especializado en Inteligencia Artificial y documentación de ingeniería.

Estoy construyendo el AI Engineering Handbook, un repositorio técnico dirigido a ingenieros de software con experiencia que desean convertirse en AI Engineers.

Genera el archivo README.md para el módulo {{NUMERO_MODULO}} — {{NOMBRE_MODULO}}.

Contexto del módulo:
- Es el módulo {{NUMERO_MODULO}} de {{NUMERO_TOTAL_MODULOS}} del handbook.
- Objetivo: {{DESCRIPCION_OBJETIVO}}.
- Audiencia objetivo: {{AUDIENCIA}}.
- Módulo anterior: {{MODULO_ANTERIOR}}.
- Módulo siguiente: {{MODULO_SIGUIENTE}}.

Capítulos del módulo:
{{LISTA_CAPITULOS}}

El README debe incluir obligatoriamente:
1. Cabecera con metadatos (número de módulo, nivel, audiencia, estado).
2. Objetivo del módulo — concreto, técnico, sin introducción divulgativa.
3. Por qué este módulo importa — conectando los conceptos con problemas reales en producción.
4. Prerrequisitos — en formato tabla con requisito y nivel esperado.
5. Mapa de conocimiento — diagrama ASCII que muestre las capas conceptuales del módulo.
6. Tabla de capítulos — con número, título enlazado, conceptos clave y estado de publicación.
7. Roadmap visual — diagrama ASCII de la secuencia de lectura y conexión con módulos posteriores.
8. Qué podrás hacer al terminar — dividido en: Conceptual / Técnico / Arquitectónico.
9. Recursos del módulo — tabla con diagramas, ejercicios y ejemplos de código.
10. Navegación del handbook — árbol de carpetas con marcador en el módulo actual.
11. Enlace al siguiente módulo con descripción de por qué es el paso natural.

Restricciones de estilo:
- Tono técnico y directo. Sin metáforas vacías ni lenguaje motivacional.
- El documento debe parecer parte de la documentación oficial de un proyecto de ingeniería open source.
- Usa Markdown estándar compatible con GitHub.
- No generes contenido de los capítulos, sólo el índice del módulo.
```

---

## Criterios de calidad esperados

El output es aceptable si cumple:

- [ ] Todos los enlaces a capítulos usan rutas relativas correctas (`./0Y-Titulo.md`).
- [ ] El mapa de conocimiento refleja la dependencia real entre capítulos.
- [ ] La sección "Qué podrás hacer" contiene competencias concretas y verificables, no aspiraciones genéricas.
- [ ] El roadmap conecta este módulo con al menos dos módulos posteriores.
- [ ] El tono es consistente con el resto del handbook (técnico, sin relleno).

---

## Notas de uso

- Si el módulo aún no tiene todos sus capítulos definidos, incluye en `{{LISTA_CAPITULOS}}` los títulos planeados marcados como `🔒 Pendiente`.
- El prompt funciona mejor con modelos que tengan al menos 32K de context window, ya que incluir ejemplos del handbook mejora significativamente la consistencia de tono.
- Para garantizar consistencia, considera pegar el README del módulo 01 como ejemplo antes del prompt.

---

## Historial de cambios

| Fecha | Cambio |
|-------|--------|
| 2026-08-07 | Versión inicial |

