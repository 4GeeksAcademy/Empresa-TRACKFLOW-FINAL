---
description: Conserva la separación entre interfaces, servicios y configuración de agentes.
globs:
  - "uis/**"
  - "services/**"
  - "agents/**"
  - "skills/**"
  - ".agents/**"
  - "memory-bank/**"
alwaysApply: false
---

# Estructura del monorepo

## Alcance

Se aplica al añadir o editar archivos en las carpetas indicadas.

## Reglas

- La web pública futura pertenece en `uis/website`; la aplicación interna futura, en `uis/backoffice`.
- APIs y workers pertenecen en `services/`.
- `.agents/rules/` y `.agents/skills/` configuran al agente de programación. `agents/` y `skills/` son carpetas del producto.
- No crees carpetas paralelas para frontend o backend.
- No crees apps, servicios ni carpetas vacías para completar un hito documental.
- Antes de añadir una aplicación o servicio, lee su README de carpeta y añade documentación de ejecución apropiada.

## Comprobación

Revisa el README del área y `git status`; confirma que no se añadió código ejecutable ni una estructura paralela cuando el encargo solo requiere documentación.
