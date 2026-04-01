# Changelog

## v2.2.0 — 2026-03-23

### Cursor AI

- **`framework/cursor-usage.md`** — Reescrito con modelo real de `@` references y CLI
- **`framework/stack-structure.md`** — Estructura actualizada con directorios opcionales:
  `checklists/`, `agents/`, `lessons/`, `tests/`, `manifest/`, `templates/`
- Nombres kebab-case en todos los archivos del framework

### Estructura

- **`principles/core-principles.md`** — Movido desde raíz a `principles/`
- **`governance-policy.md`** — Rutas actualizadas a nueva estructura

### Corregido

- `.github/workflows/ci.yml` — Ruta `core-principles` actualizada
- Referencias a archivos renombrados

---

## v2.1.1 — 2026-02-24

### Corregido

- **governance-policy.md** — Consistencia de nombre: `governance.version` → `GOVERNANCE.version`
- **framework/stack-structure.md** — Snippet de validación corregido:
  - `[ -f "rules/*-main-rule.md" ]` no funciona (wildcard no expande en `[ -f ]`)
  - Cambiado a `ls rules/*-main-rule.md &>/dev/null`

### Nota

Correcciones de consistencia y técnicas. No hay cambios en el contrato estructural.

---

## v2.1.0 — Política Organizacional + Contrato Estructural

**Fecha:** 2026-02-24

### Añadido

- `governance-policy.md` — Política completa para gobierno del repositorio
  - Roles y permisos (Owner, Maintainer, Contributor, Reader)
  - Protección de ramas (configuración Bitbucket/GitHub)
  - Política de tags inmutables
  - Proceso de cambios por nivel de impacto
  - Template de CODEOWNERS
  - Protocolos de gestión de incidentes
  - Proceso de onboarding/offboarding de maintainers

### Modificado

- `framework/stack-structure.md` — **CONTRATO ESTRUCTURAL OBLIGATORIO**
  - Declaración formal de contrato normativo
  - Estructura completa de archivos raíz obligatorios
  - Estructura completa de carpetas obligatorias
  - Severidad estándar obligatoria (🔴🟡🟢💡)
  - Requisitos de scripts (setup/update/verify)
  - Validación de cumplimiento
  - Proceso de modificación del contrato

### Principio establecido

> El Core actúa como **contrato organizativo y estructural**.
> Cada Stack es autónomo en contenido, pero debe cumplir la estructura.
> Federación con contrato estructural fuerte.

---

## v2.0.0 — Core Constitucional

**Fecha:** 2026-02-20

### Añadido

- `CORE_PRINCIPLES.md` — Documento constitucional que define qué es y qué NO es el Core
- Test de agnosticismo para validar contenido
- Estándar de severidad unificado (🔴🟡🟢💡)
- Restricciones estándar de gobernanza en templates

### Modificado

- `README.md` — Eliminadas menciones a stacks específicos, añadida referencia a CORE_PRINCIPLES
- `framework/stack-structure.md` — Neutralizado, eliminadas referencias a tecnologías concretas
- `framework/cursor-usage.md` — Ampliado con más detalle operativo
- `templates/command-template.md` — Añadidos placeholders genéricos, formato de severidad estándar
- `templates/handbook-template.md` — Neutralizado, ejemplos con capas genéricas
- `templates/stack-rule-template.md` — Eliminados patrones específicos, ejemplos genéricos
- `templates/skill-template.md` — Unificada severidad, eliminados ejemplos de patrones específicos

### Principio establecido

> El Core define estructura y estándares.
> Cada stack define contenido y reglas técnicas.
> Si una regla solo tiene sentido en un stack concreto, NO pertenece al Core.

---

## v1.0.0 — Initial Release

**Fecha:** 2026-02-13

### Añadido

- Initial governance core framework
- Principles, governance model and templates
- Stack structure and Cursor usage guidelines