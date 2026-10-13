# Stack Structure — Contrato Estructural Obligatorio

Este documento define el **contrato estructural** que debe cumplir todo repositorio de stack para ser compatible con el ecosistema de gobernanza.

---

## Declaración de contrato

> **Este documento es normativo, no orientativo.**
>
> Todo stack que forme parte del ecosistema de gobernanza DEBE cumplir esta estructura.
>
> Ningún stack puede alterar esta estructura sin modificación formal del Core.

---

## Estructura obligatoria

```
<stack>/
│
├── README.md                    # OBLIGATORIO
├── CHANGELOG.md                 # OBLIGATORIO
├── quickstart.md                # OBLIGATORIO - Onboarding en 5 min
├── taxonomy.md                  # OBLIGATORIO - Clasificación obligatorio/recomendado
├── CONTRIBUTING.md              # OBLIGATORIO - Proceso de contribución
├── pr-checklist.md              # OBLIGATORIO - Checklist antes de merge
├── exceptions.md                # OBLIGATORIO - Proceso de excepciones
│
├── rules/                       # OBLIGATORIO
│   └── <stack>-main-rule.md     # Rule principal para Cursor
│
├── commands/                    # OBLIGATORIO
│   └── *.md                     # Commands del stack
│
├── scripts/                     # OPCIONAL — ver nota CLI
│
├── security/                    # OBLIGATORIO
│   └── *.md                     # Políticas de seguridad
│
├── patterns/                    # OBLIGATORIO
│   └── *.md                     # Patrones del stack
│
├── conventions/                 # OBLIGATORIO
│   └── *.md                     # Convenciones de código
│
├── architecture/                # OBLIGATORIO
│   └── *.md                     # Arquitectura del stack
│
├── context/                     # OBLIGATORIO
│   └── *.md                     # Contexto y restricciones
│
├── standards/                   # OBLIGATORIO
│   └── *.md                     # Estándares de desarrollo
│
├── workflow/                    # OBLIGATORIO
│   └── *.md                     # Flujo de trabajo
│
└── [opcionales]/                # SEGÚN NECESIDAD
    ├── integrations/
    ├── migration/
    ├── skills/
    ├── checklists/
    ├── agents/
    ├── lessons/
    ├── tests/
    ├── manifest/
    └── <dominio-específico>/
```

---

## Archivos raíz obligatorios

| Archivo | Propósito | Contenido mínimo |
|---------|-----------|------------------|
| `README.md` | Entrada principal | Propósito, alcance, estructura, prioridad técnica |
| `CHANGELOG.md` | Historial | Versiones con fecha y cambios |
| `quickstart.md` | Onboarding | Setup en 5 minutos, reglas críticas |
| `taxonomy.md` | Clasificación | Qué es 🔴obligatorio / 🟡recomendado / 🟢patrón |
| `CONTRIBUTING.md` | Contribución | Proceso de PR, RFC, aprobaciones |
| `pr-checklist.md` | Verificación | Checklist copiar/pegar para PRs |
| `exceptions.md` | Excepciones | Proceso formal de excepciones |

---

## Carpetas obligatorias

### `rules/`

**Contenido:** Rule principal del stack.

**Archivo requerido:** `<stack>-main-rule.md`

**Estructura de la rule:**
```markdown
# <Stack> Main Rule

## Prioridad técnica
[Definir jerarquía: Seguridad > Estabilidad > ...]

## Reglas críticas
[Reglas que nunca pueden violarse]

## Restricciones
[Comportamiento obligatorio de la IA]
```

---

### `commands/`

**Contenido:** Commands invocables en Cursor.

**Archivo requerido mínimo:** Al menos `review.md`

**Estructura de cada command:**
```markdown
# /<nombre-command>

## PROPÓSITO
[Qué hace]

## CUÁNDO EJECUTAR
[Triggers claros]

## CRITERIOS DE REVISIÓN
[Tabla con Criterio | Severidad | Qué buscar]

## RESTRICCIONES
[Comportamiento obligatorio]

## FORMATO DE RESPUESTA
[Estructura de output]
```

**Severidad obligatoria:**
```
🔴 Crítico   - Bloquea PR
🟡 Importante - Requiere justificación
🟢 Menor     - Corregir si es fácil
💡 Sugerencia - Mejora opcional
```

---

### `scripts/` *(opcional)*

**Nota:** Los scripts `setup-governance.sh` y `update-governance.sh` han sido reemplazados
por el CLI `cursor-governance` (ver `cursor-governance-cli`). Esta carpeta es opcional.

Si el stack mantiene scripts legacy o scripts auxiliares específicos (ej: `learn-from-pr.sh`
para el learning loop), pueden residir aquí.

**Scripts que siguen siendo válidos:**
- Scripts auxiliares no cubiertos por el CLI
- Scripts de integración con CI/CD específicos del stack

---

### `security/`

**Contenido:** Políticas de seguridad del stack.

**Archivo requerido mínimo:** Al menos un documento de seguridad.

**Debe incluir:**
- Reglas de sanitización
- Validación de inputs
- Manejo de autenticación
- Logging seguro

---

### `patterns/`

**Contenido:** Patrones técnicos del stack.

**Debe incluir:**
- Patrones arquitectónicos recomendados
- Anti-patrones a evitar
- Ejemplos de implementación

---

### `conventions/`

**Contenido:** Convenciones de código.

**Debe incluir:**
- Naming conventions
- Formato de código
- Estructura de archivos
- Comentarios

---

### `architecture/`

**Contenido:** Arquitectura del stack.

**Debe incluir:**
- Modelo arquitectónico
- Capas y responsabilidades
- Dependencias

---

### `context/`

**Contenido:** Contexto técnico y restricciones.

**Debe incluir:**
- Restricciones del framework/plataforma
- Limitaciones conocidas
- Contexto histórico relevante

---

### `standards/`

**Contenido:** Estándares de desarrollo.

**Debe incluir:**
- Estándares de calidad
- Métricas
- Criterios de aceptación

---

### `workflow/`

**Contenido:** Flujo de trabajo.

**Debe incluir:**
- Proceso de desarrollo
- Branching strategy
- Proceso de release

---

## Carpetas opcionales

Según las necesidades del stack:

| Carpeta | Cuándo usar |
|---------|-------------|
| `integrations/` | Si hay integraciones con sistemas externos |
| `migration/` | Si hay procesos de migración documentados |
| `skills/` | Fuentes `.yml` para skills generadas por el CLI, más subcarpeta `skills-prebuilt/` con SKILL.md completos listos para copiar. |
| `checklists/` | Listas de verificación ejecutables por IA o CI |
| `agents/` | Subagents Cursor 2.4: archivos `.md` con frontmatter YAML (`name`, `description`, `model`, `readonly`, `is_background`). El CLI los copia a `.cursor/agents/` del proyecto. |
| `lessons/` | Lecciones aprendidas de incidentes y auditorías |
| `tests/` | Tests de gobernanza sobre el propio stack |
| `manifest/` | Manifiesto canónico del stack (documentos, precedencia) |
| `<dominio>/` | Dominios específicos del stack (ej: `multishop/`) |

Las carpetas opcionales pueden tener la estructura interna que el stack necesite.

---

## Validación de cumplimiento

Un stack cumple el contrato cuando:

```
ESTRUCTURA:
[ ] Tiene todos los archivos raíz obligatorios
[ ] Tiene todas las carpetas obligatorias
[ ] Rule principal existe en rules/<stack>-main-rule.md
[ ] Al menos un command existe en commands/
[ ] (opcional) Scripts auxiliares en scripts/ si el stack los necesita

CONTENIDO:
[ ] README.md tiene propósito, alcance, prioridad técnica
[ ] taxonomy.md usa severidad estándar (🔴🟡🟢💡)
[ ] Commands tienen sección CUÁNDO EJECUTAR
[ ] Commands usan severidad estándar
[ ] Scripts generan GOVERNANCE.version

SEMÁNTICA:
[ ] Cada carpeta contiene lo que debe contener
[ ] No hay contenido en carpeta incorrecta
[ ] No hay archivos huérfanos en raíz (excepto los definidos)
```

---

## Script de validación

Los stacks deben incluir en `verify-governance.sh` validación de esta estructura:

```bash
# Verificar archivos raíz
for file in README.md CHANGELOG.md quickstart.md taxonomy.md \
            CONTRIBUTING.md pr-checklist.md exceptions.md; do
    [ -f "$file" ] || fail "Falta: $file"
done

# Verificar carpetas
for dir in rules commands scripts security patterns \
           conventions architecture context standards workflow; do
    [ -d "$dir" ] || fail "Falta carpeta: $dir"
done

# Verificar rule principal (nombre fijo según stack)
# Ejemplo para PrestaShop: rules/prestashop-main-rule.md
# Ejemplo para Magento: rules/magento-main-rule.md
ls rules/*-main-rule.md &>/dev/null || fail "Falta rule principal"

# Verificar agents (Cursor 2.4) si existen
if [ -d "agents" ]; then
    ls agents/*.md &>/dev/null || warn "agents/ existe pero no contiene archivos .md"
fi
```

---

## Modificación de este contrato

Este contrato solo puede modificarse mediante:

1. RFC formal en el repositorio Core
2. Período de revisión de 2 semanas
3. Aprobación de Owner
4. Actualización simultánea de todos los stacks afectados

Cambios al contrato estructural son **cambios mayores** (incremento de versión X.0.0).

---

## Versionado de stacks

Cada stack se versiona independientemente del Core.

**Formato:** `vX.Y.Z`

| Componente | Significado |
|------------|-------------|
| X | Cambios estructurales o breaking changes |
| Y | Nuevas reglas, commands, o funcionalidades |
| Z | Correcciones, clarificaciones, mejoras menores |

---

## Relación Core ↔ Stack

```
┌─────────────────────────────────────────┐
│                 CORE                    │
│  • Define estructura (este documento)   │
│  • Define política organizacional       │
│  • Define templates                     │
│  • NO define contenido técnico          │
└─────────────────────────────────────────┘
                    │
                    │ Contrato estructural
                    ▼
┌─────────────────────────────────────────┐
│                STACKS                   │
│  • Cumplen estructura obligatoria       │
│  • Definen reglas técnicas propias      │
│  • Definen commands propios             │
│  • Evolucionan independientemente       │
└─────────────────────────────────────────┘
```

---

**Versión del contrato:** 1.0.0
**Última revisión:** 2026-02-24
