# 0004 · Proceso con Spec Kit y roadmap por hitos

- Estado: propuesta
- Fecha: 2026-11-29

## Contexto

Spec Kit trabaja por feature (`specs/NNN-nombre/`) y no tiene concepto de roadmap ni de fase de producto. El MVP está planteado por hitos.

## Decisión

Cinco niveles: constitución (invariantes) → `docs/product/` (especificación canónica) → roadmap de hitos en `.specify/memory/roadmap.md` + GitHub Milestones → una feature Spec Kit por capacidad del tamaño de un PR → fases internas de `tasks.md`. Se usa "Hito" para el nivel de producto. Detalle en [process/spec-kit.md](../process/spec-kit.md).

## Alternativas descartadas

- Un spec por hito: `plan.md` y `tasks.md` enormes, `/speckit-analyze` pierde precisión, ramas de vida larga.
- Un spec global: Spec Kit no está diseñado para eso.
- Plugin `feature-dev`: duplica el pipeline `/speckit-plan` → `/speckit-implement`.

## Consecuencias

- Spec Kit fijado en v1.5.0 (`.specify/init-options.json`); se actualiza con un PR propio.
- El roadmap es markdown plano sin extensión: `roadmap.md` guarda solo el estado y `roadmap-decisions.md` el porqué de cada cambio. Se descartó `speckit-roadmap` porque mezcla ambos en un archivo.
- Plugin oficial `code-review` solo para revisar PRs.
