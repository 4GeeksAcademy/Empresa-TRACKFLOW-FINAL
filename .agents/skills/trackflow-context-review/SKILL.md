---
name: trackflow-context-review
description: "Úsala para revisar o actualizar documentación de TrackFlow frente al briefing oficial; no implementa aplicaciones."
---

# Revisión de contexto de TrackFlow

## Objetivo

Verificar que un documento de TrackFlow sea fiel al briefing oficial y dejar evidencia de los datos comprobados y de cualquier ambigüedad.

## Entradas

- Ruta del documento que se revisará.
- `BRIEFING.md` como fuente primaria.
- `CONTEXT.md` como resumen secundario.
- Requisitos académicos aplicables, si los proporciona quien solicita la revisión.

## Procedimiento

1. Lee el briefing oficial y localiza las secciones pertinentes para el documento.
2. Compara nombres, cifras, áreas, problemas y funcionalidades descritas.
3. Separa hechos actuales de necesidades o propuestas futuras.
4. Anota contradicciones de la fuente sin resolverlas por inferencia.
5. Propón o aplica solo correcciones documentales autorizadas, conservando el material válido.
6. Comprueba enlaces relativos y reporta archivos revisados, cambios y dudas.

## Resultado esperado

Un documento alineado con `BRIEFING.md` y un resumen breve de evidencia, discrepancias y archivos cambiados. Esta skill no crea ni modifica código de aplicaciones.

## Criterios de aceptación

- Cada cifra, nombre y afirmación de negocio puede localizarse en el briefing.
- Las necesidades futuras no se presentan como funciones existentes.
- La discrepancia sobre el nombre del CEO permanece explícita y sin resolución inventada.
- Los enlaces relativos del documento apuntan a archivos existentes.
- No se modifican aplicaciones ni se crean funcionalidades.

## Bloqueos

Detente e informa si falta la fuente oficial, el requisito exige un dato que no aparece en ella, hay una contradicción sin una forma segura de documentarla o se requiere modificar código de aplicación.
