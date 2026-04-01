# cursor-governance-core

> Framework de gobernanza técnica para equipos de desarrollo con Cursor AI.

Este repositorio es el núcleo del sistema de gobernanza. Define los principios, modelos y estructura que aplican a todos los stacks tecnológicos del equipo.

---

## ¿Qué es esto?

Un sistema de gobernanza es el conjunto de reglas, convenciones y herramientas que garantizan que el código escrito por un equipo (y por un agente de IA como Cursor) sea consistente, seguro y mantenible.

Este framework nació de la necesidad de controlar cómo Cursor AI genera código en proyectos de ecommerce críticos con integraciones empresariales complejas (APIs REST, ERPs, multishop). Sin gobernanza, cada sesión con el agente produce código con criterios distintos. Con ella, el agente sigue las mismas reglas que el equipo.

---

## Estructura del repositorio

```
cursor-governance-core/
├── principles/              # Principios base que aplican a todos los stacks
│   ├── core-principles.md
│   └── ia-governance-principles.md
├── framework/               # Modelo de gobernanza y estructura de stacks
│   ├── governance-model.md
│   ├── stack-structure.md
│   ├── cursor-usage.md      # Cómo usar Cursor AI con este sistema
│   └── model-recommendations.md
├── templates/               # Plantillas para crear nuevos stacks o comandos
│   ├── stack-rule-template.md
│   ├── command-template.md
│   ├── skill-template.md
│   └── handbook-template.md
├── registry/
│   └── stacks.yml           # Registro de stacks activos y sus repos
└── governance-policy.md     # Política formal de gobernanza (versionado, permisos, auditoría)
```

---

## Stacks disponibles

Cada stack es un repositorio independiente con sus propias reglas, convenciones y agentes:

| Stack | Repositorio | Estado |
|---|---|---|
| PrestaShop 8 | [cursor-governance-prestashop8](https://github.com/inigo-munoz/cursor-governance-prestashop8) | ✅ Activo |
| Node.js | [cursor-governance-nodejs](https://github.com/inigo-munoz/cursor-governance-nodejs) | ✅ Activo |
| Magento 2.4 | [cursor-governance-magento248](https://github.com/inigo-munoz/cursor-governance-magento248) | ✅ Activo |
| CLI | [cursor-governance-cli](https://github.com/inigo-munoz/cursor-governance-cli) | ✅ Activo |

---

## Cómo funciona

### 1. El core define los principios universales

Los principios del core aplican independientemente del stack:

- El agente nunca toma decisiones arquitectónicas sin contexto explícito
- El código generado debe ser revisable y entendible sin el agente
- Las convenciones de naming y estructura son inviolables
- La seguridad no es opcional ni negociable

### 2. Cada stack extiende el core

Un stack de PrestaShop 8 hereda los principios del core y añade:
- Reglas específicas de la plataforma (hooks, módulos, multishop)
- Patrones de integración con sistemas externos (SAP, ERPs)
- Convenciones de naming propias del framework
- Agentes especializados (security-auditor, service-layer-reviewer)

### 3. El CLI instala y actualiza la gobernanza en cada proyecto

```bash
# Instalar gobernanza en un proyecto PrestaShop
cursor-governance install --stack prestashop8

# Verificar que la gobernanza está actualizada
cursor-governance verify

# Actualizar a la última versión
cursor-governance update
```

---

## Modelo de gobernanza (SDD)

El sistema usa un flujo de desarrollo guiado por especificación (**Specification-Driven Development**):

```
sdd-init    → Define el contexto del problema
sdd-explore → Analiza el código existente
sdd-new     → Propone la solución
sdd-apply   → Implementa con restricciones
sdd-verify  → Valida contra las reglas
sdd-archive → Documenta la decisión
```

Cada comando es un prompt estructurado que fuerza al agente a operar dentro de los límites de la gobernanza.

---

## Por qué este enfoque

Los equipos que trabajan con Cursor AI sin gobernanza enfrentan problemas predecibles:

- **Inconsistencia**: el agente usa patrones distintos en sesiones distintas
- **Sobreingeniería**: el agente tiende a añadir complejidad no solicitada
- **Deuda técnica invisible**: el código generado es funcional pero no mantenible
- **Riesgo en producción**: en entornos críticos (ecommerce, integraciones ERP), un error de arquitectura tiene coste real

Este sistema resuelve eso definiendo explícitamente qué puede y qué no puede hacer el agente, en qué contexto opera, y qué convenciones debe seguir.

---

## Requisitos

- [Cursor AI](https://cursor.sh) con soporte para `.cursor/rules/`
- Git
- Bash (para el CLI)

---

## Instalación del core

```bash
git clone https://github.com/inigo-munoz/cursor-governance-core.git ~/.cursor-governance/core
```

Luego instala el stack correspondiente a tu proyecto siguiendo las instrucciones de su repositorio.

---

## Autor

**Íñigo Muñoz Jiménez** — Backend Developer especializado en ecommerce e integraciones empresariales.

- GitHub: [@inigo-munoz](https://github.com/inigo-munoz)
- LinkedIn: [imjdev](https://linkedin.com/in/imjdev)
- Email: inigomunozjimenez@gmail.com

---

## Licencia

MIT — libre de usar, adaptar y distribuir con atribución.
