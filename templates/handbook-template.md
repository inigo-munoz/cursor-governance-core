# Technical Handbook Template

Este documento define las convenciones técnicas y operativas del stack.

Debe ser específico, práctico y orientado a uso real por desarrolladores.

No es un documento filosófico.
Es operativo.

---

# 1. Propósito

Describir el objetivo del handbook.

Ejemplo:
> Este documento establece las convenciones técnicas, patrones de implementación y criterios operativos para el desarrollo en el stack {nombre}.

---

# 2. Estructura de Proyecto

Describir la estructura obligatoria del proyecto.

Ejemplo (adaptar según stack):

```
/<capa-entrada>       # Puntos de entrada (APIs, CLI, UI)
/<capa-negocio>       # Lógica de dominio
/<capa-datos>         # Acceso a datos
/<capa-tests>         # Tests
/<capa-config>        # Configuración
```

Indicar:
- Qué carpeta contiene qué responsabilidad
- Qué está prohibido mezclar
- Qué debe permanecer aislado

---

# 3. Convenciones de Naming

Definir reglas claras:

- Clases / Módulos
- Interfaces / Contracts
- Servicios / Handlers
- Tests
- Variables
- Branches
- Commits

Ejemplo:
- Clases en PascalCase
- Métodos en camelCase
- Tests con sufijo Test
- Servicios con sufijo Service

---

# 4. Patrones de Implementación

Definir cómo deben implementarse los casos de uso según la arquitectura del stack.

Ejemplo genérico:
- Punto de entrada → valida input → delega en capa de negocio
- Capa de negocio → contiene lógica de dominio
- Capa de datos → acceso a persistencia
- No lógica de negocio en capas de transporte o presentación

Incluir diagramas si aplica.

---

# 5. Gestión de Dependencias

Definir:

- Cómo se gestionan dependencias externas
- Versionado mínimo
- Proceso de actualización
- Restricciones de librerías

---

# 6. Seguridad Operativa

Conectar con el documento de seguridad del stack.

Definir:

- Validación obligatoria de inputs
- Sanitización
- Autorizaciones
- Logging permitido y prohibido
- Gestión de errores

---

# 7. Testing

Definir:

- Tipo de tests requeridos
- Organización de tests
- Convenciones de naming
- Coverage mínimo si aplica
- Política de CI/CD

---

# 8. Revisión de Código

Definir:

- ¿Review obligatoria?
- ¿Cuántos revisores?
- ¿Checklist de revisión?
- ¿Uso obligatorio de commands de gobernanza?

---

# 9. Uso de IA dentro del Stack

Definir:

- Cómo debe usarse la IA
- Qué commands están disponibles
- Qué prompts están prohibidos
- Qué decisiones deben validarse manualmente

---

# 10. Multientorno (si aplica)

Definir:

- Desarrollo
- Staging
- Producción
- Variables sensibles
- Gestión de configuración

---

# 11. Errores Comunes del Stack

Documentar:

- Fallos frecuentes
- Anti-patterns detectados
- Errores que la IA tiende a generar
- Problemas históricos del equipo

---

# 12. Proceso de Actualización del Handbook

Definir:

- Quién puede proponer cambios
- Quién los aprueba
- Frecuencia de revisión
- Versionado del documento

---

# Nota Final

Este handbook es obligatorio para todos los desarrolladores del stack.

No seguirlo implica desviación técnica.

Debe revisarse periódicamente.