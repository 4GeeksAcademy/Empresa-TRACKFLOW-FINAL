# Instrucciones para agentes de programación

## Al comenzar

Lee estos archivos en orden:

1. `BRIEFING.md`: fuente oficial del dominio TrackFlow.
2. `CONTEXT.md`: resumen alineado; si difiere, prevalece `BRIEFING.md`.
3. `company-choice.md`: alcance del Hito 0.
4. `memory-bank/projectbrief.md`, `memory-bank/techContext.md` y `memory-bank/progress.md`.
5. Las reglas aplicables de `.agents/rules/`.
6. El README de la carpeta donde se trabajará.

`.agents/` contiene instrucciones para agentes de programación. `agents/` y `skills/` corresponden al producto.

## Restricciones

- No inventes datos del negocio ni conviertas una necesidad futura en funcionalidad existente.
- Conserva sin resolver las discrepancias explícitas de la fuente oficial.
- No crees aplicaciones o servicios ni modifiques su código para estos hitos documentales.
- Si una corrección parece requerir código de aplicación, detente e informa antes de editarlo.
- No añadas dependencias, secretos, `.env`, artefactos generados ni cambios ajenos a la tarea.
- No hagas push directo a `main`, no reescribas historia publicada y no uses push forzado.

## Rutas protegidas

No modifiques estas rutas sin confirmación explícita del desarrollador:

- `BRIEFING.md`, fuente oficial del dominio.
- `company-choice.md`, decisión académica de empresa.
- `CONTEXT.md`, resumen de dominio compartido.
- `.devcontainer/`, configuración del entorno.
- `uis/website/`, `uis/backoffice/` y `services/`, código de aplicaciones y servicios.
- `agents/`, `skills/`, `mcps/` y `workflows/`, código del producto.
- `packages/` y `scripts/`, dependencias y lógica compartida del proyecto.

Esta protección no impide corregir documentación fuera de esas rutas ni actualizar el banco de memoria según el estado verificado.

## Antes de cada commit

Sigue estos pasos, en orden, y comprueba cada resultado:

1. Ejecuta `git status --short --branch` y `git diff --check`; confirma que solo hay archivos de la tarea.
2. Contrasta nombres, cifras, áreas y capacidades con `BRIEFING.md`; revisa enlaces relativos y deja constancia de cualquier ambigüedad.
3. Si cambias documentación, valida los enlaces y encabezados afectados. Si cambias código con autorización, sigue las pruebas del README de esa aplicación o servicio.
4. Revisa el diff completo y los archivos preparados; busca `.env`, tokens, claves y datos personales que no deban publicarse.
5. Actualiza `memory-bank/progress.md` con el estado verificado, no con planes como si ya estuvieran hechos.
6. Crea un commit descriptivo con formato `docs(ámbito): descripción` u otro tipo Conventional Commit apropiado.

## Push, Pull Requests y merge

Trabaja en una rama de tarea, nunca directamente en `main`. Publica la rama y abre un Pull Request hacia `main` solo con autorización explícita. Describe alcance, comprobaciones y enlace a `AGENTS.md`. Fusiona solo cuando el PR esté aprobado, los checks requeridos hayan pasado y el responsable autorice explícitamente; si falta cualquiera de esas condiciones, informa del estado y espera.

## Cuándo detenerse

Detente e informa si la fuente oficial no contiene un dato necesario, una fuente contradice otra, la tarea exige cambiar aplicaciones, hay cambios locales ajenos o aparece información sensible. No resuelvas la incertidumbre mediante suposiciones.
