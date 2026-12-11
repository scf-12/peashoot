# Roadmap

Hitos del producto y sus features.

Estados de feature: `planned` → `specced` → `in-progress` → `verified`. Un hito cierra cuando todas sus features están `verified` y su criterio de salida se demostró en el iPhone.

**Hito activo:** M0.

## M0 · Fundaciones

Salida: la app vacía corre en un iPhone con la base de datos migrada y CI en verde.

| ID | Feature | Depende de | Estado |
| --- | --- | --- | --- |
| 001-fundacion | Expo + TypeScript estricto, lint, typecheck, tests con reloj inyectable, CI en GitHub Actions, expo-sqlite + Drizzle con migraciones versionadas, navegación base, validación de commits | ADR 0005 | planned |

## M1 · Reemplazar Recordatorios (MVP)

Salida: Santiago deja de usar Recordatorios de iPhone para el hogar y el plan del día respeta los minutos disponibles.

| ID | Feature | Depende de | Estado |
| --- | --- | --- | --- |
| 002-hoy-fijo-flotante | `task_template` y `occurrence`; recurrencia `fixed` y `floating`; vista Hoy por urgencia con lo atrasado arriba; hecho, saltar y posponer | 001, ADR 0006 | planned |
| 003-notificaciones | Avisos locales con expo-notifications | 002 | planned |
| 004-medicion-tiempo | Iniciar / Terminar; `effort_min` por mediana de las últimas 5 ([medición](../../docs/product/medicion-tiempo.md)) | 002 | planned |
| 005-export-import | Exportar e importar todo en JSON versionado, sin pérdida | 002 | planned |
| 006-espacios-zonas-activos | `space`, `area`, `asset`; asignar quehaceres y agrupar Hoy por zona | 002 | planned |
| 007-contadores | Recurrencia `counter` con `task_effect` | 006 | planned |
| 008-necesidad | Recurrencia `need` con `ideal_days` y "está sucio" | 002 | planned |
| 009-ventana-recurso | Modificadores `allowed_days` y `resource` | 008 | planned |
| 010-eventos | Recurrencia `event`: antes o después de otra tarea | 002 | planned |
| 011-catalogo-inicial | Carga de los 38 quehaceres del [catálogo](../../docs/product/catalogo-quehaceres.md) sobre el import | 005, 007, 008, 009, 010 | planned |
| 012-plan-por-capacidad | Minutos disponibles → lo más urgente que cabe | 004 | planned |

## M2 · Alimentación y mercado

Salida: una semana sin olvidar descongelar y con la lista de mercado generada por la app.

| ID | Feature | Depende de | Estado |
| --- | --- | --- | --- |
| 013-menu-descongelado | Proteínas con `thaw_hours`, `meal_slot` y ocurrencia "Descongelar" con aviso ([alimentación](../../docs/product/alimentacion.md)) | 003, 010 | planned |
| 014-inventario | `inventory_item` con stock exacto y estimado, ajuste rápido | 013 | planned |
| 015-lista-mercado | Recurrencia `consumption` y lista de compras por tienda | 014 | planned |

## M3 · Pagos e inmuebles

Salida: los 15 `bill` configurados y un mes completo de Pagar / Verificar desde la app.

| ID | Feature | Depende de | Estado |
| --- | --- | --- | --- |
| 016-pagos | `bill`, acciones Pagar / Verificar / Ninguna, `due_day` editable, vista por inmueble ([pagos](../../docs/product/pagos.md)) | 006 | planned |

## M4 · Sync multi-dispositivo

Salida: los mismos datos en dos dispositivos, con edición sin conexión en ambos.

| ID | Feature | Depende de | Estado |
| --- | --- | --- | --- |
| 017-sync | Supabase (Postgres) + PowerSync ([ADR 0003](../../docs/adr/0003-sync-supabase-powersync.md)) | 005 | planned |

## M5 · Inteligencia

Salida: intervalos y duraciones sugeridos a partir del historial, con analítica semanal.

| ID | Feature | Depende de | Estado |
| --- | --- | --- | --- |
| 018-lecturas-plantas | `reading` por planta y umbral de humedad | 008 | planned |
| 019-aprendizaje-intervalos | Ajuste de `ideal_days` con el historial | 008 | planned |
| 020-reprogramacion | Reparto de lo atrasado en los días siguientes | 002 | planned |
| 021-analitica | Minutos por semana por dominio y zona | 004 | planned |
