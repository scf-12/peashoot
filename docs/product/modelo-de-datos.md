# Modelo de datos

El núcleo es genérico (espacios, zonas, activos, plantillas, ocurrencias) y no sabe nada de cocina ni de pagos. Alimentación y pagos son módulos que crean ocurrencias, así que un dominio nuevo no toca el núcleo.

Este SQL es la referencia de diseño hasta M0. Desde entonces la fuente de verdad es `src/db/schema.ts` (Drizzle, ver [ADR 0002](../adr/0002-local-first-sqlite-drizzle.md)), y el `data-model.md` de cada feature describe solo su delta respecto a este documento.

## Entidades

| Entidad | Para qué | Ejemplos |
| --- | --- | --- |
| `space` | Un lugar que se administra | Dúplex, Apartamento propio |
| `area` | Zona dentro de un espacio | Cocina, Baño 1, Baño 2, Balcón, Sala |
| `asset` | Cosa con mantenimiento propio, opcionalmente con contadores | Robot, Lavadora, Filtro 1, Nevera, cada planta |
| `counter` | Medida acumulada de un activo | `lavadora.ciclos`, `robot.usos` |
| `task_template` | Definición del quehacer y su recurrencia | "Limpiar tambor" con contador ≥ 30 |
| `task_effect` | Lo que una tarea hace al completarse | "Lavar ropa" suma 1 a `lavadora.ciclos` |
| `occurrence` | Cada instancia concreta, con estado | Lavar toallas, domingo 2 de noviembre |
| `reading` | Medición registrada al completar | Humedad de la planta 3 = 4 |
| `inventory_item` | Producto con stock y consumo | Pechuga 400 g/día, huevos 3/día |
| `meal_slot` | Qué se come y cuándo | Almuerzo y cena del martes: res + brócoli |
| `bill` | Obligación de pago y su método | Agua del apartamento propio, PSE manual |

## SQL de referencia

```sql
-- Núcleo
CREATE TABLE space (
  id TEXT PRIMARY KEY, name TEXT NOT NULL
);
CREATE TABLE area (
  id TEXT PRIMARY KEY, space_id TEXT NOT NULL REFERENCES space(id), name TEXT NOT NULL
);
CREATE TABLE asset (
  id TEXT PRIMARY KEY, area_id TEXT REFERENCES area(id),
  kind TEXT NOT NULL,            -- 'appliance' | 'plant' | 'filter' | ...
  name TEXT NOT NULL, attrs JSON -- p. ej. umbral de humedad de una planta
);
CREATE TABLE counter (
  id TEXT PRIMARY KEY, asset_id TEXT NOT NULL REFERENCES asset(id),
  name TEXT NOT NULL, value REAL NOT NULL DEFAULT 0, unit TEXT
);
CREATE TABLE task_template (
  id TEXT PRIMARY KEY,
  title TEXT NOT NULL,
  domain TEXT NOT NULL,          -- 'aseo' | 'ropa' | 'alimentacion' | 'mantenimiento' | 'plantas' | 'pagos' | ...
  area_id TEXT REFERENCES area(id),
  asset_id TEXT REFERENCES asset(id),
  recurrence_kind TEXT NOT NULL, -- 'fixed' | 'floating' | 'counter' | 'need' | 'consumption' | 'event'
  recurrence JSON NOT NULL,      -- ver recurrencia.md
  allowed_days TEXT,             -- p. ej. 'MO,WE,FR' para la basura
  resource TEXT,                 -- p. ej. 'tendedero' (capacidad 1)
  effort_min INTEGER,            -- calculado: mediana de las últimas 5 duraciones
  priority INTEGER DEFAULT 2,
  checklist JSON,
  active INTEGER NOT NULL DEFAULT 1
);
CREATE TABLE task_effect (
  template_id TEXT NOT NULL REFERENCES task_template(id),
  counter_id TEXT NOT NULL REFERENCES counter(id),
  op TEXT NOT NULL,              -- 'increment' | 'reset'
  amount REAL DEFAULT 1
);
CREATE TABLE occurrence (
  id TEXT PRIMARY KEY,
  template_id TEXT NOT NULL REFERENCES task_template(id),
  due_at TEXT, window_end TEXT,
  status TEXT NOT NULL,          -- 'pending' | 'done' | 'skipped' | 'snoozed'
  started_at TEXT,               -- Iniciar; NULL si solo se marcó Terminar
  completed_at TEXT,             -- Terminar
  actual_min INTEGER,            -- derivado de started_at y completed_at
  note TEXT,
  source TEXT                    -- 'scheduler' | 'inventory' | 'meal_plan' | 'bill' | 'manual'
);
CREATE TABLE reading (
  occurrence_id TEXT NOT NULL REFERENCES occurrence(id),
  asset_id TEXT REFERENCES asset(id),
  metric TEXT NOT NULL, value REAL NOT NULL, taken_at TEXT NOT NULL
);

-- Módulo de alimentación (M2)
CREATE TABLE inventory_item (
  id TEXT PRIMARY KEY, name TEXT NOT NULL, unit TEXT NOT NULL,
  storage TEXT,                  -- 'congelador' | 'nevera' | 'despensa'
  store TEXT,                    -- 'Fruver' | 'Éxito'
  tracking TEXT NOT NULL,        -- 'exact' | 'estimate'
  stock REAL, thaw_hours INTEGER -- horas de descongelado, si aplica
);
CREATE TABLE meal_slot (
  date TEXT NOT NULL, slot TEXT NOT NULL, -- 'desayuno' | 'almuerzo' | 'cena'
  item_id TEXT NOT NULL REFERENCES inventory_item(id), qty REAL NOT NULL
);

-- Módulo de pagos (M3)
CREATE TABLE bill (
  id TEXT PRIMARY KEY, payee TEXT NOT NULL, space_id TEXT REFERENCES space(id),
  method TEXT NOT NULL,          -- 'manual_pse' | 'transfer' | 'auto_debit' | 'auto_card'
  action TEXT NOT NULL,          -- 'pay' | 'verify' | 'none'
  due_day INTEGER,               -- lo configura el usuario
  link TEXT
);
```

Cambio respecto al perfil original: `occurrence.started_at` ya está incluido (el perfil lo pedía como cambio pendiente).

## Planificador

El planificador es una función pura:

```ts
plan(input: {
  templates: TaskTemplate[];
  history: Occurrence[];
  counters: Counter[];
  inventory: InventoryItem[];
  meals: MealSlot[];
  today: string;          // ISO date
  availableMin?: number;  // capacidad del día
}): Occurrence[]          // ordenadas por urgencia, recortadas por capacidad
```

Al ser pura se prueba sin interfaz (tests obligatorios, ver la [constitución](../process/constitution-input.md)) y se puede reutilizar en otro cliente.
