# Command Template

Este documento define la estructura obligatoria para crear un Command dentro del ecosistema de gobernanza.

Un Command no es un prompt libre.
Es una herramienta formalizada con un propósito específico.

---

# 1. Nombre del Command

Formato recomendado:

```
/<nombre-del-command>
```

Ejemplos:
- `/<stack>-review`
- `/<stack>-security-check`
- `/<stack>-architecture-check`

El nombre debe ser claro y específico.
Evitar nombres ambiguos.

---

# 2. Propósito

Describir de forma explícita:

- Qué hace el command
- Qué NO hace
- En qué situaciones debe utilizarse

Ejemplo:
> Este command activa una revisión estructural del código según las reglas definidas en el stack.

---

# 3. Alcance

Definir:

- ¿Revisa código completo?
- ¿Revisa solo diff?
- ¿Revisa configuración?
- ¿Evalúa arquitectura?

Debe quedar claro el límite de actuación.

---

# 4. Documentación de Referencia Obligatoria

Listar los documentos que el command debe consultar.

Ejemplo:
1. `<STACK_RULE>`
2. `<STACK_SECURITY_POLICY>`
3. `<STACK_PATTERNS>`
4. `<STACK_HANDBOOK>`

Si existe conflicto:
Indicar qué documento prevalece.

---

# 5. Criterios de Evaluación

Definir qué evalúa el command.

Ejemplo:
- Seguridad (según política del stack)
- Arquitectura (capas respetadas)
- Naming conventions
- Anti-patterns conocidos del stack
- Multitenancy (si aplica al stack)

---

# 6. Formato de Respuesta Obligatorio

Establecer estructura fija.

**Estándar de gobernanza:**

```
🔴 Bloqueantes
(Violaciones críticas que deben corregirse antes de aprobar)

🟡 Riesgos
(Problemas que no bloquean, pero pueden generar deuda técnica o bugs)

🟢 Correcto
(Aspectos correctamente implementados)

💡 Recomendaciones
(Mejoras estructurales no obligatorias)
```

Evitar respuestas narrativas ambiguas.

---

# 7. Restricciones

Indicar:

- Si puede escribir código o no
- Si puede refactorizar
- Si solo analiza
- Si puede proponer soluciones

**Estándar de gobernanza:**
- NO escribir código salvo que se solicite explícitamente
- NO suavizar el impacto de problemas 🔴
- Referenciar siempre la regla o documento aplicable
- Actuar en el idioma definido por el stack

---

# 8. Cuándo Ejecutar

Indicar cuándo debe ejecutarse.

Ejemplo:
- Antes de crear PR
- Tras modificación de código sensible
- Tras cambios en autenticación
- Tras cambios en arquitectura

---

# 9. Riesgos Asociados

Indicar:

- Qué puede pasar si no se usa
- Qué tipo de fallos pretende evitar

---

# 10. Versionado

Indicar:

- Versión del command
- Fecha de creación
- Responsable
- Historial de cambios

---

# Nota Final

Un Command es parte del sistema de control de calidad.

No debe modificarse sin aprobación del líder técnico del stack.