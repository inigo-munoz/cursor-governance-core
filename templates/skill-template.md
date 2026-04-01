# Skill Template — Formato SKILL.md

Una Skill extiende al agente con conocimiento especializado y procedimientos concretos.
Se activa automáticamente cuando el agente detecta contexto relevante, o se invoca con `/nombre`.

> **Formato oficial:** SKILL.md con YAML frontmatter + instrucciones Markdown.
> Este template es el formato real que Cursor carga. No usar el formato narrativo antiguo.

---

## Estructura de archivos

```
skills-prebuilt/<nombre-skill>/
├── SKILL.md          ← Obligatorio — instrucciones + frontmatter
└── references/       ← Opcional — documentos que la skill carga bajo demanda
    └── referencia.md
```

---

## Plantilla SKILL.md

```markdown
---
name: nombre-skill
description: >
  Qué hace esta skill y cuándo activarla. Este campo es el trigger de activación
  automática — el agente lo lee para decidir si cargar la skill. Incluir frases
  de trigger explícitas: "Use when...", "Auto-invoke when...".
  Máximo 1024 caracteres. Cuanto más específico, mejor activación.
---

# Título de la Skill

Breve descripción del rol. Una línea.

## Cuándo actuar

- Trigger concreto 1 (ej: al editar archivos con SQL)
- Trigger concreto 2 (ej: al detectar inputs de usuario)
- Al invocar /command-relacionado

## Instrucciones

### Paso 1 — [título]
[instrucciones concretas]

### Paso 2 — [título]
[instrucciones concretas]

## Formato de salida

\`\`\`
🔴 Bloqueante — descripción + corrección
🟡 Aviso — descripción + sugerencia
🟢 Correcto — área sin hallazgos
💡 Mejora — opcional
\`\`\`
```

---

## Tipos de skills

### Skills de governance (formato prebuilt)
Instrucciones completas embebidas en el SKILL.md. El agente no necesita cargar
documentos externos — todo el conocimiento está dentro. Apropiado para:
- Auditorías de seguridad
- Validaciones de arquitectura
- Flujos SDD

### Skills con referencias
El SKILL.md es ligero y referencia archivos en `references/` que se cargan
solo cuando la skill los necesita. Apropiado para skills con mucha documentación
de referencia (ejemplos de código, patrones extensos).

```markdown
## Documentación de referencia

Para casos complejos, leer: references/casos-especiales.md
```

---

## Campos de frontmatter

| Campo | Obligatorio | Descripción |
|-------|-------------|-------------|
| `name` | ✅ | Identificador en kebab-case, máx 64 chars |
| `description` | ✅ | Trigger de activación + qué hace. Máx 1024 chars |
| `license` | — | Licencia si se distribuye externamente |

---

## Criterios de calidad

**`description` bien escrita:**
```yaml
# ✅ Específica con triggers
description: >
  security audit for PrestaShop. Auto-invoke when editing PHP files
  with SQL queries, Tools::getValue, file uploads, or external API calls.
  Detects SQL injection, missing CSRF tokens, raw superglobals, XSS.
  Use when /security-check is invoked.

# ❌ Demasiado genérica — no se activará bien
description: Security skill for code review.
```

**SKILL.md bien estructurado:**
- Instrucciones en pasos numerados
- Ejemplos de código concretos (✅ correcto / ❌ incorrecto)
- Formato de salida definido con severidad estándar
- Menos de 500 líneas (usar references/ para el resto)

---

## Diferencias con Commands

| | Skill | Command |
|--|-------|---------|
| Activación | Automática por contexto + explícita | Solo explícita con `/` |
| Overhead | ~30-50 tokens en catálogo siempre | Cero hasta invocación |
| Uso ideal | Protección pasiva, conocimiento de dominio | Revisión activa, flujos controlados |
| Formato | `SKILL.md` en `.cursor/skills/<nombre>/` | `.md` en `.cursor/commands/` |
