# GOVERNANCE POLICY — Gobierno del Repositorio

Este documento define **quién puede hacer qué** en los repositorios de governance.

Sin estas reglas, el sistema técnico es vulnerable a manipulación deliberada.

---

## Principio fundamental

> El repositorio de governance es infraestructura crítica.
> Debe tratarse con el mismo rigor que el código de producción.

---

## 1. Estructura de permisos

### 1.1 Roles definidos

| Rol | Descripción | Permisos |
|-----|-------------|----------|
| **Owner** | Arquitecto principal / CTO | Full access |
| **Maintainer** | Tech Leads senior | Merge PRs, crear tags |
| **Contributor** | Desarrolladores | Crear PRs, comentar |
| **Reader** | Resto del equipo | Solo lectura |

### 1.2 Asignación mínima recomendada

| Rol | Cantidad mínima | Razón |
|-----|-----------------|-------|
| Owner | 2 | Redundancia (vacaciones, bajas) |
| Maintainer | 2-3 | Capacidad de revisión |
| Contributor | Sin límite | Cualquiera puede proponer |

---

## 2. Protección de ramas

### 2.1 Rama `main`

```
OBLIGATORIO:
├── No push directo (solo merge via PR)
├── Mínimo 1 aprobación de Maintainer
├── CI debe pasar (verify-governance.sh)
├── No force push
└── No delete
```

### 2.2 Configuración en Bitbucket

```
Repository Settings → Branch permissions:

Branch: main
├── Prevent direct push: ✅
├── Require pull request: ✅
├── Minimum approvals: 1
├── Required reviewers: [maintainers group]
├── Require passing builds: ✅
├── Prevent force push: ✅
└── Prevent deletion: ✅
```

### 2.3 Configuración en GitHub

```
Settings → Branches → Branch protection rules:

Branch: main
├── Require pull request before merging: ✅
├── Require approvals: 1
├── Require review from Code Owners: ✅
├── Require status checks to pass: ✅
├── Require branches to be up to date: ✅
├── Do not allow bypassing: ✅
└── Restrict who can push: [maintainers]
```

---

## 3. Política de tags

### 3.1 Reglas de tags

| Regla | Obligatoria |
|-------|-------------|
| Solo Maintainers pueden crear tags | ✅ |
| Tags siguen semver (vX.Y.Z) | ✅ |
| Tags son inmutables (no rewrite) | ✅ |
| Cada tag tiene entrada en CHANGELOG | ✅ |
| Tags solo desde main | ✅ |

### 3.2 Proceso de release

```
1. PR con cambios → main
2. Actualizar CHANGELOG.md
3. Merge a main
4. Crear tag desde main:
   git tag -a v2.1.0 -m "Release v2.1.0: descripción"
   git push origin v2.1.0
```

### 3.3 Prohibiciones absolutas

```
NUNCA:
├── git tag -f (force tag)
├── git push --force origin v*
├── Eliminar tags publicados
└── Crear tags desde branches != main
```

### 3.4 Protección de tags en Bitbucket

```
Repository Settings → Branch permissions:

Pattern: refs/tags/v*
├── Prevent deletion: ✅
├── Prevent rewrite: ✅
└── Allowed users: [maintainers only]
```

---

## 4. Proceso de cambios

### 4.1 Cambios menores (typos, clarificaciones)

```
Contributor → PR → 1 Maintainer approval → Merge
```

Tiempo estimado: 1-2 días

### 4.2 Cambios significativos (nuevas reglas, commands)

```
Contributor → RFC → Discusión (1 semana) → PR → 2 Maintainer approvals → Merge
```

Tiempo estimado: 1-2 semanas

### 4.3 Cambios estructurales (arquitectura, taxonomía)

```
Contributor → RFC → Discusión (2 semanas) → Owner approval → PR → 2 Maintainer approvals → Merge
```

Tiempo estimado: 2-4 semanas

### 4.4 Cambios de seguridad

```
Cualquier cambio en:
├── security/
├── Reglas de SQL/sanitización
├── Políticas de autenticación
└── Patrones de validación

Requiere:
├── Review de seguridad explícito
├── 2 aprobaciones (al menos 1 con experiencia en seguridad)
└── Documentación de impacto
```

---

## 5. CODEOWNERS

Crear archivo `CODEOWNERS` en la raíz:

```
# CODEOWNERS - Propietarios por área

# Todo el repositorio requiere review de maintainers
* @iagt/governance-maintainers

# Seguridad requiere review adicional
/security/ @iagt/security-team
**/security*.md @iagt/security-team

# Core requiere review de arquitectura
/core/ @iagt/architecture-team

# Rules principales requieren Owner
**/prestashop-main-rule.md @iagt/governance-owners
**/principles/core-principles.md @iagt/governance-owners

# Scripts de infraestructura
/scripts/ @iagt/devops-team
```

---

## 6. Auditoría y trazabilidad

### 6.1 Logs requeridos

| Acción | Log |
|--------|-----|
| Merge a main | Git history + PR link |
| Creación de tag | Git log + autor |
| Cambio de permisos | Bitbucket audit log |
| Release | CHANGELOG.md |

### 6.2 Revisión periódica

| Frecuencia | Acción |
|------------|--------|
| Mensual | Revisar PRs pendientes |
| Trimestral | Revisar permisos de usuarios |
| Semestral | Auditar tags vs CHANGELOG |
| Anual | Revisión completa de políticas |

---

## 7. Incidentes

### 7.1 Tag comprometido

Si se detecta que un tag fue movido o reescrito:

```
1. ALERTA inmediata a todos los Maintainers
2. Identificar proyectos afectados (buscar en GOVERNANCE.version)
3. Notificar a equipos afectados
4. Crear nuevo tag con versión incrementada
5. Forzar update en proyectos afectados
6. Post-mortem documentado
```

### 7.2 Acceso no autorizado

Si se detecta push/merge sin autorización:

```
1. Revertir cambios inmediatamente
2. Revocar accesos sospechosos
3. Auditar logs de Bitbucket
4. Notificar a seguridad
5. Crear tag de emergencia si es necesario
6. Post-mortem documentado
```

### 7.3 Vulnerabilidad en reglas

Si se detecta regla de seguridad incorrecta:

```
1. Evaluar impacto en proyectos activos
2. PR de emergencia con fix
3. Fast-track: 1 approval de security + 1 maintainer
4. Release inmediato (patch version)
5. Notificar a todos los proyectos
6. Documentar en CHANGELOG
```

---

## 8. Comunicación

### 8.1 Canales

| Tipo | Canal |
|------|-------|
| Cambios normales | PR en Bitbucket |
| Discusiones técnicas | Slack #governance |
| Releases | Email a tech-leads + Slack |
| Incidentes | Slack #incidents + llamada |

### 8.2 Notificaciones obligatorias

| Evento | Notificar a |
|--------|-------------|
| Nuevo tag/release | Todos los Tech Leads |
| Cambio en security/ | Equipo de seguridad |
| Cambio estructural | Arquitectura + Tech Leads |
| Incidente | Management + Tech Leads |

---

## 9. Excepciones

### 9.1 Proceso de excepción a esta política

```
1. Documentar razón de la excepción
2. Aprobación de Owner
3. Límite temporal definido
4. Revisión post-excepción
```

### 9.2 Excepciones NO permitidas

```
NUNCA se puede excepcionar:
├── Protección de main
├── Inmutabilidad de tags publicados
├── Requisito de PR para cambios
└── Logs de auditoría
```

---

## 10. Onboarding de nuevos Maintainers

### 10.1 Requisitos

```
├── Mínimo 6 meses en la empresa
├── Experiencia con el stack (Core + PrestaShop)
├── Al menos 3 PRs aprobados a governance
├── Recomendación de Maintainer existente
└── Aprobación de Owner
```

### 10.2 Proceso

```
1. Nominación por Maintainer existente
2. Revisión de historial de contribuciones
3. Entrevista con Owner
4. Período de prueba (1 mes) con permisos limitados
5. Promoción a Maintainer full
```

### 10.3 Offboarding

```
Al salir de la empresa o cambiar de rol:
1. Revocar permisos en 24h
2. Reasignar PRs pendientes
3. Actualizar CODEOWNERS
4. Notificar al equipo
```

---

## 11. Versionado de esta política

Esta política sigue el mismo proceso que el resto del repositorio:
- Cambios via PR
- Aprobación de Owner para cambios significativos
- Documentado en CHANGELOG

**Versión actual:** 1.0.0
**Última revisión:** 2026-02-24
**Próxima revisión:** 2026-08-24

---

## 12. Resumen ejecutivo

```
┌─────────────────────────────────────────────────────────────┐
│  REGLAS CRÍTICAS - NO NEGOCIABLES                          │
├─────────────────────────────────────────────────────────────┤
│  1. No push directo a main                                  │
│  2. Tags son inmutables                                     │
│  3. Todo cambio via PR con aprobación                       │
│  4. Seguridad requiere review especializado                 │
│  5. Logs de auditoría siempre activos                       │
└─────────────────────────────────────────────────────────────┘
```

---

## Firmas de aprobación

| Rol | Nombre | Fecha |
|-----|--------|-------|
| Owner | _________________ | ____/____/____ |
| Owner | _________________ | ____/____/____ |
| Maintainer | _________________ | ____/____/____ |
| Maintainer | _________________ | ____/____/____ |

---

*Este documento es vinculante para todos los que tienen acceso de escritura a los repositorios de governance.*