---
description: Mantiene la documentación y los datos de TrackFlow fieles al briefing oficial.
globs:
  - "BRIEFING.md"
  - "CONTEXT.md"
  - "company-choice.md"
  - "memory-bank/**"
  - "uis/**"
  - "services/**"
alwaysApply: false
---

# Dominio TrackFlow

## Alcance

Se aplica a los archivos enumerados en `globs` cuando se creen o modifiquen.

## Reglas

- Usa `BRIEFING.md` como fuente primaria; `CONTEXT.md` es un resumen subordinado.
- Conserva el nombre y la cifra tal como aparecen en la fuente. No inventes datos para completar vacíos.
- La fuente difiere entre Thomas Harry y Thomas Espinoza al identificar al CEO. No resuelvas la discrepancia; usa «Dirección Ejecutiva» si el nombre no es necesario.
- Habla de necesidades descritas como propuestas futuras, no como capacidades ya implementadas.
- Si una afirmación no se puede verificar en el briefing, indícala como no verificada o detente.

## Comprobación

Antes de cerrar un cambio, contrasta cada nombre, cifra, área y capacidad de negocio con `BRIEFING.md` y revisa que los enlaces al contexto existan.
