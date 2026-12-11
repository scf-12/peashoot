# Proceso con Spec Kit

Versión instalada: Spec Kit **v1.5.0** (última release al 2026-12-11), fijada en [`.specify/init-options.json`](../../.specify/init-options.json). Decisión registrada en [ADR 0004](../adr/0004-proceso-spec-kit.md).

Spec Kit no tiene concepto de roadmap, epic ni fase de producto: su unidad es la **feature** (`specs/NNN-nombre/` + rama `NNN-nombre`), y la regla oficial es "create a constitution once per project and repeat the remaining steps for each feature". Los hitos viven un nivel por encima.

## Niveles

| Nivel | Qué es | Dónde vive | Herramienta |
| --- | --- | --- | --- |
| Principios | Invariantes que aplican a todos los hitos | `.specify/memory/constitution.md` | `/speckit-constitution` con [constitution-input.md](constitution-input.md) |
| Producto | Visión, catálogo, recurrencia, modelo de datos, módulos | `docs/product/` | Manual, en el mismo PR que la feature que lo cambia |
| Descubrimiento | Entrevista y benchmark | `docs/discovery/` | Histórico, no se edita |
| Decisiones | ADR | `docs/adr/` | Manual |
| Roadmap | Hitos M0..M5, features, estado, criterio de salida | `.specify/memory/roadmap.md` + GitHub Milestones | Extensión `speckit-roadmap` |
| Feature | Una capacidad entregable en 1 PR (o pocos) | `specs/NNN-nombre/` + rama | `specify → clarify → plan → tasks → analyze → implement` |
| Tareas | Fases internas de la feature | `specs/NNN-nombre/tasks.md` | `/speckit-tasks` |

Vocabulario: **Hito** para el nivel de roadmap; "phase" solo para `tasks.md` (Setup → Foundational → una fase por user story → Polish).

## Reglas

1. **Constitución** = solo lo que no cambia entre hitos. Nunca el roadmap, el alcance ni fechas.
2. **Esquema**: el canónico vive en `src/db/schema.ts` y se describe en `docs/product/modelo-de-datos.md`. El `data-model.md` de cada feature describe solo el delta.
3. **Roadmap**: una feature solo entra a `/speckit-specify` si está en el hito activo.
4. **Cierre de hito**: todas sus features `verified` y el criterio de salida demostrado en dispositivo. Etiqueta git `m0`, `m1`…
5. **GitHub**: hito = Milestone; feature = issue + rama `NNN-nombre` + PR; `specs/` se mergea con el código.
6. **Features grandes** (sync en M4): solo entonces evaluar `spec-kit-epic`.
7. **`/speckit-specify`** de una feature referencia los archivos de `docs/product/` que toca, en vez de copiarlos.

## Herramientas

| Herramienta | Uso | Notas |
| --- | --- | --- |
| [`speckit-roadmap`](https://github.com/srobroek/speckit-roadmap) v0.1.1 (Apache-2.0, requiere Spec Kit ≥0.11.6) | `roadmap.write` (after_constitution), `roadmap.brief` (before_implement), `roadmap.debrief` (after_implement, propone `verified`), `roadmap.sync` | Muy temprana (envío al catálogo en revisión, [issue #3150](https://github.com/github/spec-kit/issues/3150)). Fijar la versión. Su configuración por defecto ya coincide con este repo: roadmap en `.specify/memory/roadmap.md`, ADR en `docs/adr/`, PRD en `docs/product/**` |
| Plugin oficial `code-review` (`claude-plugins-official`) | Revisión de PRs de cada feature | Complementario |

Descartadas: `feature-dev` (duplica el pipeline), [`spec-kit-epic`](https://github.com/pmckeown/spec-kit-epic) (sobra hasta M4), `spec-kit-flow-roadmap` (fork sin release), kits SDD comunitarios (pipelines alternativos). En `anthropics/skills` no se encontraron skills de planificación o roadmap (no evidencia, no ausencia confirmada).

## Arranque

El repo ya está inicializado (Spec Kit v1.5.0, integración `claude` con `--no-model-invocation`). Para reproducirlo o actualizarlo:

```bash
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git@v1.5.0
specify init --here --force --non-interactive --integration claude --integration-options="--no-model-invocation"
```

Pendiente: instalar la extensión de roadmap (pide confirmación por venir de una URL fuera del catálogo):

```bash
specify extension add roadmap --from https://codeload.github.com/srobroek/speckit-roadmap/zip/refs/tags/v0.1.1
specify extension enable roadmap
```

Los comandos quedan como skills en `.claude/skills/speckit-*/` y se invocan con guion. `--no-model-invocation` marca las skills con `disable-model-invocation: true`, así que el agente no las dispara por su cuenta. Flujo por feature: `/speckit-specify` → `/speckit-clarify` → `/speckit-plan` → `/speckit-tasks` → `/speckit-analyze` → `/speckit-implement`. La constitución ([`.specify/memory/constitution.md`](../../.specify/memory/constitution.md)) ya está ratificada; se enmienda con `/speckit-constitution` y un ADR. La primera feature es `001-scaffold-expo`.

Archivos de Spec Kit en el repo:

| Ruta | Qué es | Se edita |
| --- | --- | --- |
| `.specify/memory/constitution.md` | Principios | Con `/speckit-constitution` + ADR |
| `.specify/memory/roadmap.md` | Hitos y features | A mano o con `/speckit-roadmap-write` |
| `.specify/templates/`, `.specify/scripts/`, `.specify/workflows/` | Plantillas y scripts de Spec Kit | No; los regenera `specify init` |
| `.specify/integrations/*.manifest.json` | Hashes de lo instalado, para actualizaciones con diff | No |
| `.claude/skills/speckit-*/` | Comandos de Spec Kit para el agente | No |
| `specs/NNN-nombre/` | Una feature | Durante la feature |

## Fuentes

- [Spec Kit](https://github.com/github/spec-kit) (v1.5.0) y [metodología](https://github.com/github/spec-kit/blob/main/spec-driven.md)
- [Integración con Claude](https://github.github.io/spec-kit/integrations/claude.html)
- [Extensiones](https://github.github.io/spec-kit/extensions/overview.html)
- [Marketplace oficial de plugins](https://code.claude.com/docs/en/plugins/anthropic-marketplaces.md)
