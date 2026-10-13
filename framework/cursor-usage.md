# Cursor Usage (Core)

Directrices para el uso de Cursor dentro del ecosistema de gobernanza.

---

## 1. Principio Fundamental

La IA debe operar con contexto controlado y documentado.

Sin contexto correcto → resultados inconsistentes.
Con contexto correcto → resultados alineados con la arquitectura.

---

## 2. Cómo funciona el modelo de gobernanza

La governance **no vive en el proyecto**. Vive en el catálogo local de cada máquina:

```
~/.cursor-governance/
└── <stack>/
    ├── rules/
    ├── security/
    ├── architecture/
    ├── commands/
    ├── skills/              ← .yml para skills generadas por el CLI
    ├── skills-prebuilt/     ← SKILL.md listos — se copian directamente
    ├── agents/              ← subagents Cursor 2.4 (.md con frontmatter YAML)
    └── ...
```

El CLI (`cursor-governance apply`) genera en el proyecto:

```
.cursor/
├── rules/
│   ├── governance-stack.mdc      ← alwaysApply: true — siempre activa
│   ├── governance-security.mdc   ← globs: *.php, *.tpl
│   └── governance-modules.mdc    ← globs: modules/<stack>_*/
├── skills/
│   ├── lesson-review/SKILL.md    ← generada desde .yml
│   ├── security-audit/SKILL.md   ← copiada desde skills-prebuilt/
│   ├── multishop-audit/SKILL.md
│   ├── service-layer-audit/SKILL.md
│   ├── ai-review/SKILL.md
│   └── sdd-*/SKILL.md       ← 8 skills del flujo SDD
├── agents/
│   ├── security-auditor.md       ← subagent readonly, delegación automática
│   ├── multishop-validator.md
│   └── service-layer-reviewer.md
├── commands/
│   └── *.md                      ← /review, /security-check, /sdd:*, etc.
├── hooks/
│   └── hooks.json                ← lifecycle hooks del agente
└── plans/                        ← artefactos SDD (local, no en git)
AGENTS.md                         ← contexto del proyecto para el agente
```

Las rules `.mdc` usan referencias `@ruta_absoluta` para cargar documentación del catálogo.

---

## 3. Qué carga Cursor y cuándo

| Contenido | Mecanismo | Cuándo |
|-----------|-----------|--------|
| `governance-stack.mdc` | `alwaysApply: true` | Siempre, en toda sesión |
| `governance-security.mdc` | `globs: *.php, *.tpl` | Al editar PHP o Smarty |
| `governance-modules.mdc` | `globs: modules/<stack>_*/` | Al editar módulos del stack |
| Skills (SKILL.md) | Activación por `description:` | Cuando el agente detecta contexto relevante |
| Skills (SKILL.md) | Invocación explícita | Al usar `/skill-name` |
| Subagents (agents/) | Delegación por `description:` | Automática en paralelo |
| Commands (commands/) | Invocación explícita | Al usar `/command` |
| Hooks | Lifecycle events | beforeReadFile, beforeShellExecution, afterFileEdit, stop |
| `AGENTS.md` | Carga automática | Al iniciar sesión en el proyecto |

**Skills vs Commands vs Subagents:**

- **Skills** — el agente decide cuándo cargarlas por el campo `description:`. Protección pasiva automática. El cuerpo completo del SKILL.md solo se carga cuando se activan (~30-50 tokens de overhead en catálogo).
- **Commands** — el developer decide cuándo ejecutarlos con `/`. Revisión activa explícita.
- **Subagents** — el agente delega tareas especializadas en paralelo con contexto aislado. `readonly: true` por convención para auditores. Asíncronos desde Cursor 2.5.

---

## 4. Jerarquía de prioridad del contexto

1. Rules `.mdc` con `alwaysApply: true` (siempre activas)
2. Rules `.mdc` con `globs` (activas por tipo de archivo)
3. Skills cargadas dinámicamente
4. Subagents delegados en paralelo
5. AGENTS.md del proyecto

---

## 5. Política mínima de uso

Obligatorio en toda la empresa:

- Todo PR pasa por `/review` como mínimo
- Si hay SQL, inputs, uploads o APIs → `/security-check`
- No se acepta código que viole las rules del stack
- No se hace merge sin revisión de IA + revisión humana

---

## 6. Configuración de .cursorignore

Cada proyecto debe excluir carpetas de ruido. No excluir `.cursor/rules/`.

```
# Dependencias
<carpeta-dependencias>/

# Generados y cache
<carpeta-generados>/
<carpeta-logs>/

# Configuración sensible
<archivos-secretos>

# IDE
.idea/
.vscode/
```

---

## 7. Comportamiento esperado de la IA

Con gobernanza correctamente configurada, Cursor debe:

- Respetar los hard guardrails de las rules
- Activar skills automáticamente al detectar contexto relevante (SQL, hooks, APIs)
- Delegar revisiones especializadas a subagents en paralelo sin que el developer lo pida
- Seguir patrones arquitectónicos definidos
- Usar el formato de severidad estándar (🔴🟡🟢💡)
- Invocar el flujo SDD con `/sdd:*` para features significativas

---

## 8. Errores comunes

| Error | Causa probable | Solución |
|-------|---------------|----------|
| IA no aplica reglas | `.cursor/rules/governance-stack.mdc` no existe | `cursor-governance apply` |
| Skills no se activan | `description:` demasiado genérica o sin triggers | Revisar campo description del SKILL.md |
| Subagents no delegan | `description:` vaga | Revisar description del agente con triggers explícitos |
| Commands no funcionan | `.cursor/commands/` vacío | `cursor-governance apply` |
| Catálogo desactualizado | Versión antigua en `~/.cursor-governance/` | `cursor-governance install` |
| Respuestas inconsistentes | Pin de versión no definido | `cursor-governance init` + `.cursor-governance.yml` |

---

## 9. Verificación de configuración

```bash
# 1. Verificar rules generadas
ls .cursor/rules/
# Debe mostrar: governance-stack.mdc, governance-security.mdc, governance-modules.mdc

# 2. Verificar skills
ls .cursor/skills/
# Debe mostrar carpetas con SKILL.md

# 3. Verificar subagents
ls .cursor/agents/
# Debe mostrar archivos .md con frontmatter YAML

# 4. Diagnóstico completo
cursor-governance doctor
```

---

## 10. Selección de modelo

La elección del modelo afecta la calidad del resultado y el coste. Ver la guía completa en:

`framework/model-recommendations.md`

Resumen:
- **Composer 2 Fast** — implementación, exploración, subagents auditores
- **claude-sonnet-4-6** — propuestas arquitectónicas, specs, verificación
- **claude-opus-4-6** — features críticas o decisiones de alto riesgo

---

## 11. Responsabilidad

- **Líder técnico del stack:** Mantener docs, rules, skills y subagents del catálogo actualizados
- **Desarrollador:** Ejecutar `cursor-governance apply` tras pull y tras actualizar el pin
- **Arquitecto global:** Validar que el modelo se aplica consistentemente en todos los stacks
