# Roadmap

Hitos de producto (M0..M5). Cada hito lista sus features con ID tentativo, estado y un criterio de salida verificable. "Hito" es el nivel de producto; "phase" queda reservado para las fases internas de `tasks.md`. Reglas del proceso en [docs/process/spec-kit.md](../../docs/process/spec-kit.md).

- Estados de feature: `planned` → `in-progress` → `verified`.
- Una feature solo entra a `/speckit-specify` si pertenece al hito activo.
- Un hito cierra cuando todas sus features están `verified` y el criterio de salida se demostró en dispositivo. Se etiqueta `m0`, `m1`…
- Cada hito es un GitHub Milestone; cada feature, un issue + rama `NNN-nombre` + PR.

**Hito activo:** M0. Repo creado y Spec Kit inicializado el 2026-12-11; [constitución](constitution.md) v1.0.0 ratificada.

Los criterios de salida de M0 y M1 vienen del plan original; los de M2 a M5 y la lista de features con ID son propuestas de la consolidación del 2026-11-29, a validar con `/speckit-roadmap-write`.

## M0 · Fundaciones

Salida: la app vacía corre en un iPhone con la base de datos migrada y CI en verde.

| ID | Feature | Estado |
| --- | --- | --- |
| 001-scaffold-expo | Expo + TypeScript estricto, lint, typecheck | planned |
| 002-ci | GitHub Actions: lint, typecheck, tests | planned |
| 003-db-base | expo-sqlite + Drizzle, núcleo del [modelo de datos](../../docs/product/modelo-de-datos.md), migraciones | planned |

La constitución ya está ratificada; la siguiente feature es 001.

## M1 · Reemplazar Recordatorios (MVP)

Salida: Santiago deja de usar Recordatorios de iPhone para el hogar.

| ID | Feature | Estado |
| --- | --- | --- |
| 004-catalogo | Espacios, zonas, activos y los 38 quehaceres precargados ([catálogo](../../docs/product/catalogo-quehaceres.md)) | planned |
| 005-motor-recurrencia | `fixed`, `floating`, `counter`, `need`, `event` + ventana y recurso; urgencia común ([recurrencia](../../docs/product/recurrencia.md)) | planned |
| 006-vista-hoy | Lista por urgencia, limitada por minutos disponibles; lo atrasado queda arriba | planned |
| 007-medicion-tiempo | Iniciar / Terminar, `effort_min` por mediana de 5 ([medición](../../docs/product/medicion-tiempo.md)) | planned |
| 008-notificaciones | expo-notifications locales programadas | planned |
| 009-export-import | Exportar e importar todo en JSON | planned |

## M2 · Pagos e inmuebles

Salida: los 15 `bill` configurados y un mes completo de Pagar / Verificar desde la app.

| ID | Feature | Estado |
| --- | --- | --- |
| 010-pagos | `bill`, acciones Pagar / Verificar / Ninguna, `due_day` editable, vista por inmueble ([pagos](../../docs/product/pagos.md)) | planned |

## M3 · Alimentación y mercado

Salida: una semana sin olvidar descongelar y con la lista de mercado generada por la app.

| ID | Feature | Estado |
| --- | --- | --- |
| 011-inventario | `inventory_item`, stock exacto y estimado | planned |
| 012-menu-descongelado | `meal_slot` y ocurrencia "Descongelar" derivada | planned |
| 013-lista-mercado | Recurrencia `consumption` y lista por tienda ([alimentación](../../docs/product/alimentacion.md)) | planned |

## M4 · Sync multi-dispositivo

Salida: los mismos datos en dos dispositivos, con edición sin conexión en ambos. Evaluar `spec-kit-epic` aquí.

| ID | Feature | Estado |
| --- | --- | --- |
| 014-sync | Supabase (Postgres) + PowerSync ([ADR 0003](../../docs/adr/0003-sync-supabase-powersync.md)) | planned |

## M5 · Inteligencia

Salida: intervalos y duraciones sugeridos a partir del historial, con analítica semanal.

| ID | Feature | Estado |
| --- | --- | --- |
| 015-lecturas-plantas | `reading` por planta y umbral de humedad | planned |
| 016-aprendizaje-intervalos | Ajuste de `ideal_days` con el historial | planned |
| 017-reprogramacion | Reparto de lo atrasado en los días siguientes | planned |
| 018-analitica | Minutos por semana por dominio y zona | planned |
