# Core Principles

## Propósito de este documento

Este documento establece los principios fundamentales que definen qué es y qué NO es el Core de gobernanza.

Es el documento constitucional del sistema.

---

## 1. Definición de Core

El Core de gobernanza es un marco estructural.

**Define:**
- Cómo debe organizarse un sistema de gobernanza de IA
- Qué componentes debe tener cada implementación
- Qué estándares de calidad deben cumplirse
- Qué responsabilidades existen a nivel organizativo

**NO define:**
- Reglas técnicas específicas de ningún stack
- Patrones de arquitectura concretos
- Herramientas o frameworks específicos
- Criterios de seguridad dependientes de tecnología

---

## 2. Principio de Agnosticismo

El Core es agnóstico de tecnología.

Un equipo de Python, Java, PHP, Node, Go o cualquier otro stack debe poder adoptar este Core sin sentir que fue diseñado para otra tecnología.

**Implicaciones:**
- Los ejemplos usan placeholders genéricos, no nombres de tecnología
- Los patrones se describen en términos abstractos
- Las referencias a estructuras de código son conceptuales, no literales

---

## 3. Separación Core / Stack

| Core | Stack |
|------|-------|
| Define estructura | Define contenido |
| Principios universales | Reglas específicas |
| Plantillas vacías | Implementaciones completas |
| Modelo organizativo | Aplicación técnica |

**Regla fundamental:**
Si una regla solo tiene sentido en un stack concreto, NO pertenece al Core.

---

## 4. Contenido permitido en Core

✅ Permitido:
- Principios de gobernanza universales
- Estructura de repositorios
- Plantillas de documentos (sin contenido técnico específico)
- Modelo de responsabilidades
- Flujos de trabajo genéricos
- Estándares de formato y severidad

❌ Prohibido:
- Nombres de tecnologías como ejemplos principales
- Patrones de arquitectura específicos (MVC, Hexagonal, etc.)
- Funciones o métodos de ningún lenguaje
- Referencias a frameworks o CMS concretos
- Reglas de seguridad dependientes de tecnología

---

## 5. Uso de ejemplos

Cuando sea necesario incluir ejemplos:

**Incorrecto:**
```
Ejemplo: /security-check-<nombre-stack>
```

**Correcto:**
```
Ejemplo: /<STACK>-security-check
```

**Incorrecto:**
```
Estructura:
/Controllers
/Services
/Repositories
```

**Correcto:**
```
Estructura:
/<capa-entrada>
/<capa-negocio>
/<capa-datos>
```

---

## 6. Test de agnosticismo

Antes de añadir contenido al Core, aplicar este test:

1. ¿Un desarrollador de [otro stack] entendería esto sin contexto adicional?
2. ¿Este contenido asume conocimiento de alguna tecnología específica?
3. ¿Podría reemplazar los ejemplos por cualquier otro stack sin perder sentido?

Si alguna respuesta es NO → el contenido pertenece al Stack, no al Core.

---

## 7. Evolución del Core

El Core evoluciona cuando:
- Se identifican nuevos principios universales
- Se mejoran las plantillas estructurales
- Se añaden estándares de calidad transversales

El Core NO evoluciona cuando:
- Un stack específico necesita una regla nueva
- Se quiere documentar un patrón de un framework
- Se necesita resolver un problema técnico concreto

---

## 8. Responsabilidad

El Arquitecto Técnico Global es responsable de:
- Mantener la pureza constitucional del Core
- Rechazar PRs que introduzcan sesgo de stack
- Validar que las plantillas permanezcan agnósticas
- Asegurar que el Core sea adoptable por cualquier equipo

---

## Versión

Core Principles v1.0
Fecha: 2026-02-20