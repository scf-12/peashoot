# 0003 · Sincronización con Supabase + PowerSync

- Estado: propuesta (se implementa en M4)
- Fecha: 2026-10-31

## Contexto

Multi-dispositivo no es necesario para el MVP, pero el modelo local-first debe permitir sincronizar después sin reescribir la capa de datos.

## Decisión

Supabase (Postgres) como backend y PowerSync como motor de sync local-first sobre SQLite.

## Alternativas

- Sin servidor, solo exportación JSON: es el estado de M0 a M3.

## Consecuencias

- El esquema local debe ser compatible con las reglas de sync de PowerSync; revisar antes de cerrar M1.
- Si M4 se complica, evaluar la extensión `spec-kit-epic`.
