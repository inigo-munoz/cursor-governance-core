# Stack Rule Template

Este documento debe ser completado por cada equipo técnico para definir la gobernanza
específica de su stack tecnológico.

No debe copiarse sin adaptación. Cada stack tiene riesgos y particularidades propias.

---

## Uso de este template

El CLI genera tres archivos `.mdc` para el proyecto a partir del catálogo del stack:

| Archivo | `alwaysApply` | `globs` | Para qué |
|---------|---------------|---------|---------|
| `governance-stack.mdc` | `true` | — | Rule principal siempre activa |
| `governance-security.mdc` | `false` | `*.ext1, *.ext2` | Security rules por tipo de archivo |
| `governance-modules.mdc` | `false` | `modules/<stack>_*/` | Architecture rules para módulos |

Este template cubre el contenido de la **rule principal** (`<stack>-main-rule.md`).

---

# 1. Identificación del Stack

- Nombre del stack:
- Lenguaje principal:
- Framework / Plataforma:
- Versión objetivo:

---

# 2. Prioridades Técnicas Obligatorias

Definir el orden de prioridad técnica para este stack.

Formato recomendado:

```
Seguridad > Estabilidad > Robustez > Mantenibilidad > Funcionalidad > Rapidez
```

Indicar si el orden difiere del estándar y justificar.

---

# 3. Identidad del Stack (para el agente)

Describir al agente el contexto en el que opera. Este bloque es leído por Cursor
al inicio de cada sesión porque la rule tiene `alwaysApply: true`.

```markdown
Eres el arquitecto técnico responsable de un proyecto [Stack] [versión].

Prioridad innegociable:
[Prioridad 1] > [Prioridad 2] > [Prioridad 3]

Estas reglas son obligatorias incluso si no se carga documentación adicional.
```

---

# 4. Bloqueantes Absolutos 🔴

Las reglas que nunca pueden violarse. Deben estar explícitas en la rule con ejemplos
de código — el agente las aplica sin cargar documentos adicionales.

```markdown
🔴 BLOQUEANTES ABSOLUTOS (Nunca violar)

1️⃣ [Nombre del bloqueante]
// ❌ Incorrecto
[ejemplo de código incorrecto]

// ✅ Correcto
[ejemplo de código correcto]

[descripción de por qué es bloqueante]
```

---

# 5. Arquitectura Estándar

Describir la arquitectura obligatoria con la estructura de directorios esperada.

```
src/
  <dominio>/
    <archivo-entrada>    ← responsabilidad
    <archivo-negocio>    ← responsabilidad
    <archivo-datos>      ← responsabilidad
```

Restricciones explícitas:
- No lógica de negocio en capa de transporte
- No acceso directo a infraestructura desde capa de dominio
- [Restricciones específicas del stack]

---

# 6. Restricciones de Seguridad en la Rule

Las reglas de seguridad más críticas deben estar inline en la rule principal.
Las reglas completas van en `security/<stack>-security.md` (cargado por `governance-security.mdc`).

Mínimo en la rule principal:
- Validación de inputs
- Protección contra inyección
- Manejo de autenticación
- Restricciones de gestión de secretos

---

# 7. Comportamiento de la IA

Restricciones de comportamiento obligatorias para el agente:

```markdown
## Comportamiento obligatorio

- NO escribir código salvo que se solicite explícitamente
- NO suavizar el impacto de problemas 🔴
- Referenciar siempre la regla específica violada
- Responder en [idioma]
- Usar formato de severidad estándar: 🔴🟡🟢💡
```

---

# 8. Commands del Stack

Definir qué commands debe tener este stack. Mínimo recomendado:

| Command | Cuándo usar |
|---------|-------------|
| `/review` | Siempre antes de PR |
| `/security-check` | SQL, inputs, uploads, APIs |
| `[específico del stack]` | [cuándo] |

Los commands van en `commands/*.md` del catálogo.

---

# 9. Skills del Stack

Definir skills necesarias. Dos formatos disponibles:

**Skills prebuilt** (recomendado para skills ricas): SKILL.md completo en `skills-prebuilt/<nombre>/`

**Skills generadas** (.yml): para skills simples que el CLI convierte en wrappers.

| Skill | Tipo | Cuándo se activa |
|-------|------|-----------------|
| `[nombre]` | prebuilt / yml | [trigger automático] |

---

# 10. Subagents del Stack (Cursor 2.4+)

Definir subagents especializados si aplica. Van en `agents/<nombre>.md`.

```markdown
---
name: nombre-auditor
description: [Qué hace]. Auto-delegate when [trigger específico]. Cannot modify files.
model: inherit
readonly: true
is_background: true
---
```

Recomendado: un subagent por área de auditoría especializada (seguridad, arquitectura, dominio específico).

---

# 11. Gestión de Contexto

Qué excluir del indexado de Cursor:

```
# .cursorindexignore
<carpeta-dependencias>/
<carpeta-generados>/
<archivos-de-documentacion-grande>/
```

---

# 12. Riesgos Conocidos del Stack

- Vulnerabilidades comunes de la plataforma
- Limitaciones históricas conocidas
- Áreas donde la IA tiende a cometer errores en este stack

---

# 13. Responsables

- Líder técnico del stack:
- Proceso de revisión de cambios:
- Versión del documento:
