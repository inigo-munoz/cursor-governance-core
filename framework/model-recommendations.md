# Model Recommendations — Governance

Guía práctica para elegir modelo según la tarea dentro del ecosistema de governance.

> **Última revisión:** Marzo 2026
> Basado en benchmarks públicos: CursorBench, Terminal-Bench 2.0, SWE-bench Multilingual.

---

## Resumen rápido

| Tarea | Modelo recomendado | Motivo |
|-------|--------------------|--------|
| Implementación diaria | **Composer 2 Fast** | Optimizado para Cursor, multiarchivo, barato |
| Exploración de codebase | **Composer 2 Fast** | Navegación semántica, pattern detection |
| Propuesta arquitectónica | **claude-sonnet-4-6** | Mejor razonamiento para decisiones de diseño |
| Especificación técnica | **claude-sonnet-4-6** | Contratos precisos, menos alucinaciones |
| Verificación antes de PR | **claude-sonnet-4-6** | Análisis cuidadoso contra spec |
| Subagents auditores | **Composer 2 Fast** | Read-only, pattern matching, coste bajo |
| Features críticas o complejas | **claude-opus-4-6** | Máximo razonamiento, arquitectura crítica |

---

## Por qué Composer 2 Fast como default

Cursor ha optimizado Composer 2 específicamente para su tool stack — semantic search,
navegación de archivos, edición multiarchivo y ejecución de comandos. Esto lo hace más
efectivo que modelos de propósito general para las tareas del día a día en el editor,
incluso cuando su benchmark general es inferior.

Además, <mark>es un 86% más barato que Composer 1.5</mark> y tiene acceso completo al
harness de Cursor. Para tareas repetitivas y de implementación, el coste importa.

---

## Por qué Claude Sonnet/Opus para governance

Las tareas de governance que involucran **razonamiento arquitectónico** — propuestas,
specs, verificación contra criterios — se benefician de modelos con mejor razonamiento
aunque sean más lentos y caros. Claude Sonnet 4.6 es el punto de equilibrio: mejor
reasoning que Composer 2 sin el coste de Opus.

Usar Opus solo cuando la decisión arquitectónica sea especialmente compleja o tenga
alto riesgo (módulos críticos, integraciones SAP, reestructuraciones importantes).

---

## Mapa por fase SDD

### sdd-explore
**Composer 2 Fast** — navegación de codebase, detección de patrones, análisis de
dependencias. Tarea principalmente de lectura donde Composer 2 está optimizado.

### sdd-propose
**claude-sonnet-4-6** — decisión arquitectónica. Qué Service Layer, qué hooks, qué
tablas. Aquí el razonamiento importa más que la velocidad.

### sdd-spec
**claude-sonnet-4-6** — contratos técnicos con tipos, esquemas SQL, criterios de
aceptación. Necesita precisión y capacidad de razonar sobre dependencias entre capas.

### sdd-tasks
**Composer 2 Fast** — descomposición mecánica de la spec en tareas. Tarea estructurada
donde Composer 2 es suficiente.

### sdd-apply
**Composer 2 Fast** — implementación multiarchivo siguiendo spec. Exactamente el caso
de uso para el que fue entrenado mediante RL de largo alcance.

### sdd-verify
**claude-sonnet-4-6** — verificación crítica contra spec y criterios de aceptación.
Necesita razonar sobre si el código cumple lo acordado, no solo ejecutar.

### sdd-archive
**Composer 2 Fast** — generación de resumen para PR. Tarea mecánica.

---

## Mapa para subagents

Los tres subagents de governance son **readonly** y hacen **pattern matching** sobre
código — detectar SQL sin cast, queries sin id_shop, lógica en hooks. Son tareas
repetitivas y de bajo razonamiento donde el coste es el factor principal.

```yaml
# En el frontmatter del subagent
model: fast   # Composer 2 Fast — suficiente para auditoría de patrones
readonly: true
is_background: true
```

**Excepción:** Si el equipo quiere un auditor de seguridad más estricto para PRs
críticos, se puede crear una variante con `model: claude-sonnet-4-6` y activarla
manualmente solo cuando sea necesario.

---

## Cómo configurar el modelo en subagents

El campo `model:` en el frontmatter acepta:

| Valor | Modelo |
|-------|--------|
| `inherit` | El mismo modelo que el agente padre |
| `fast` | Composer 2 Fast (default Cursor) |
| `claude-sonnet-4-6` | Claude Sonnet 4.6 |
| `claude-opus-4-6` | Claude Opus 4.6 |
| `gpt-5.4` | GPT-5.4 |

Ejemplo para un subagent que necesite razonamiento:

```markdown
---
name: architecture-critic
description: Deep architectural review for complex refactors. Use when /deep-review is invoked.
model: claude-sonnet-4-6
readonly: true
is_background: false
---
```

---

## Benchmarks de referencia (marzo 2026)

| Modelo | CursorBench | Terminal-Bench 2.0 | SWE-bench ML | Precio input/output |
|--------|-------------|-------------------|--------------|---------------------|
| GPT-5.4 | 63.9 | 75.1 | — | ~$1-2 / $5-10 M |
| **Composer 2 Fast** | **61.3** | **61.7** | **73.7** | **$1.50 / $7.50 M** |
| Composer 2 Standard | 61.3 | 61.7 | 73.7 | $0.50 / $2.50 M |
| Claude Opus 4.6 | 58.2 | 58.0 | 77.8 | ~$1.5-3 / $7.5-15 M |
| Claude Sonnet 4.6 | — | — | — | ~$0.3-1 / $1.5-5 M |
| Composer 1.5 | 44.2 | 47.9 | 65.9 | $3.50 / $17.50 M |

> Precios aproximados. Los precios de Anthropic y OpenAI varían por tier y volumen.
> Composer 2 es ~86% más barato que Composer 1.5 en ambas dimensiones.

---

## Regla general

> **Composer 2 Fast para ejecutar. Claude Sonnet para decidir.**

Cuando el agente está implementando siguiendo una spec ya aprobada → Composer 2 Fast.
Cuando el agente está definiendo arquitectura, revisando criticamente o verificando → Claude Sonnet 4.6.
