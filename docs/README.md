# Documentación de Peashoot

App móvil local-first para gestionar los quehaceres del hogar, la alimentación y el mercado, el mantenimiento de equipos y los pagos de dos inmuebles. Empieza como app personal, con un núcleo genérico que admite dominios nuevos sin tocarlo.

## Dónde va cada cosa

| Carpeta | Contiene | Cambia cuando | No contiene |
| --- | --- | --- | --- |
| `discovery/` | Lo observado: entrevista y mercado | Casi nunca; es histórico | Decisiones |
| `product/` | La especificación canónica entre features: catálogo, recurrencia, modelo de datos, módulos | Una feature cambia el comportamiento global (se actualiza en el mismo PR) | Detalle de una sola feature (eso va en `specs/NNN-*/`) |
| `adr/` | Decisiones de arquitectura, una por archivo, inmutables | Nunca se edita una aceptada; se crea otra que la reemplaza | Roadmap o alcance |
| `process/` | Cómo se trabaja: Spec Kit, insumo de la constitución | Cambia el proceso | Producto |
| `../.specify/memory/roadmap.md` | Estado actual de hitos y features | Al abrir o cerrar features e hitos | Historia, justificaciones, principios |
| `../.specify/memory/roadmap-decisions.md` | Por qué cambió el roadmap, la más reciente arriba | Al cambiar alcance, orden o hitos | Estado actual |
| `../.specify/memory/constitution.md` | Solo invariantes (se enmienda con `/speckit-constitution` + ADR) | Rara vez, con ADR | Roadmap, alcance, fechas |
| `../specs/NNN-nombre/` | Una feature: `spec.md`, `plan.md`, `data-model.md` (solo el delta), `tasks.md` | Durante la feature | El esquema completo |

## Lectura recomendada

1. [Visión](product/vision.md)
2. [Catálogo de quehaceres](product/catalogo-quehaceres.md)
3. [Recurrencia](product/recurrencia.md) y [modelo de datos](product/modelo-de-datos.md)
4. [Roadmap](../.specify/memory/roadmap.md)
5. [Constitución](../.specify/memory/constitution.md)
6. [Proceso con Spec Kit](process/spec-kit.md)

## Fuente de verdad del esquema

Hasta que exista código, la fuente de verdad es el SQL de [modelo-de-datos.md](product/modelo-de-datos.md). Desde M0 pasa a ser `src/db/schema.ts` (Drizzle) y el documento se vuelve referencia: describe entidades e intención, y remite al código para tipos y columnas.
