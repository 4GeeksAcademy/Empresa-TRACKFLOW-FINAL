# Contexto técnico

## Organización del monorepo

| Ruta | Responsabilidad |
|---|---|
| `BRIEFING.md` | Copia de trabajo del briefing oficial de TrackFlow; fuente principal del dominio. |
| `CONTEXT.md` | Resumen del dominio para consulta rápida; no prevalece sobre el briefing. |
| `company-choice.md` | Justificación académica de la elección de TrackFlow. |
| `uis/website` | Ubicación prevista para la web pública. |
| `uis/backoffice` | Ubicación prevista para la aplicación interna. |
| `services/` | APIs y workers backend cuando se implementen. |
| `agents/` y `skills/` | Código y capacidades de agentes del producto. |
| `.agents/rules/` y `.agents/skills/` | Reglas y skills para el agente de programación; no son código del producto. |
| `memory-bank/` | Contexto persistente y estado del proyecto. |
| `docs/` | Documentación transversal. |

Las descripciones generales de las carpetas están en [README.es.md](../README.es.md), [uis/README.es.md](../uis/README.es.md) y [services/README.es.md](../services/README.es.md).

## Estado de implementación y stack

En la rama base revisada no hay aplicaciones dentro de `uis/website` o `uis/backoffice`, ni servicios implementados bajo `services/`; esas rutas tienen solo documentación general. Por tanto, no hay un stack de aplicación de TrackFlow que se pueda afirmar como existente. El README de la plantilla recomienda FastAPI para un backend futuro, pero eso es una recomendación, no una decisión implementada del proyecto.

No añadir aplicaciones, dependencias ni servicios para completar estos hitos documentales.

## Restricciones del dominio

- Usar el briefing oficial como fuente primaria y mantener `CONTEXT.md` alineado.
- Conservar la discrepancia del CEO tal como aparece en la fuente; no elegir un nombre sin aclaración.
- Distinguir necesidades futuras de funcionalidades existentes.
- No inventar cifras, empleados, clientes, políticas ni capacidades del sistema.
- No modificar código de aplicaciones para estos hitos; si la coherencia pareciera requerirlo, detenerse e informar antes.
