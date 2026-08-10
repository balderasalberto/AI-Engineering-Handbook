# Biblioteca de Prompts · AI Engineering Handbook

> **Propósito:** Patrones de prompts reutilizables para construir y mantener el handbook.
> **Filosofía:** Estos no son prompts mágicos. Son plantillas documentadas con variables explícitas, contexto de uso y criterios de calidad esperados.

---

## ¿Por qué una biblioteca de prompts?

Construir un handbook técnico con consistencia requiere que cada artefacto —capítulo, README, diagrama, ejercicio— siga los mismos estándares de calidad y tono. Sin prompts documentados, cada generación parte de cero y produce resultados heterogéneos.

Esta biblioteca resuelve tres problemas:

1. **Consistencia** — Todos los artefactos del handbook comparten estructura, tono y nivel de profundidad.
2. **Reproducibilidad** — Cualquier colaborador puede generar contenido de calidad equivalente usando el mismo patrón.
3. **Iterabilidad** — Los prompts están versionados y pueden mejorarse como cualquier otro componente del proyecto.

---

## Catálogo de patrones

| ID | Archivo | Propósito | Artefacto generado |
|----|---------|-----------|-------------------|
| 001 | [generar-readme](./001-generar-readme.md) | Crear el índice de un módulo | `docs/0X-Modulo/README.md` |
| 002 | [generar-capitulo](./002-generar-capitulo.md) | Escribir un capítulo completo | `docs/0X-Modulo/0Y-Titulo.md` |
| 003 | [revisar-capitulo](./003-revisar-capitulo.md) | Auditar y mejorar un capítulo existente | Capítulo revisado |
| 004 | [generar-diagrama](./004-generar-diagrama.md) | Crear diagramas en texto plano (ASCII/Mermaid) | `diagrams/` |
| 005 | [generar-ejercicio](./005-generar-ejercicio.md) | Diseñar ejercicios prácticos por capítulo | `exercises/` |

---

## Convenciones de esta biblioteca

### Variables
Las variables en los prompts se indican con la notación `{{NOMBRE_VARIABLE}}`. Antes de usar un prompt, sustituye todas las variables por los valores reales del contexto en el que estás trabajando.

### Niveles de confianza
Cada prompt incluye una estimación de cuánta supervisión humana requiere el resultado:

- 🟢 **Revisar rápido** — El output es habitualmente sólido; basta una lectura de validación.
- 🟡 **Revisar con atención** — El output requiere verificación técnica antes de publicar.
- 🔴 **Revisar en profundidad** — El output es un borrador; se necesita edición sustancial.

### Versionado
Los prompts siguen el mismo ciclo de vida que el código del proyecto. Si modificas un patrón y mejora el resultado, actualiza el archivo y documenta el cambio en el `CHANGELOG.md`.

---

## Cómo usar esta biblioteca

```
1. Identifica qué artefacto necesitas generar.
2. Abre el prompt correspondiente.
3. Lee la sección "Cuándo usar este prompt" para confirmar que es el adecuado.
4. Sustituye todas las variables {{NOMBRE_VARIABLE}} con los valores reales.
5. Pega el prompt en tu cliente de LLM (ChatGPT, Claude, Copilot, etc.).
6. Revisa el output con el nivel de confianza indicado.
7. Ajusta el prompt si el resultado no cumple los criterios de calidad esperados.
```

---

## Estructura de cada archivo de prompt

Todos los archivos de esta carpeta siguen la misma estructura:

```
## Propósito
## Cuándo usar este prompt
## Variables
## Prompt
## Criterios de calidad esperados
## Notas de uso
## Historial de cambios
```

---

## Relación con el handbook

```
AI-Engineering-Handbook/
├── docs/          ← Contenido generado con estos prompts
├── diagrams/      ← Diagramas generados con 004
├── exercises/     ← Ejercicios generados con 005
├── examples/      ← Ejemplos de código (prompts futuros)
└── prompts/       ◄── estás aquí
```

