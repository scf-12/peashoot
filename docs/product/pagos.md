# Pagos e inmuebles

Cada obligación es un `bill` con una acción: **Pagar** (manual), **Verificar** (débito automático que conviene revisar) o **Ninguna** (solo informativa). Módulo de M3. La lista de las 15 obligaciones está en el [catálogo](catalogo-quehaceres.md#pagos).

## Reglas

- El día límite o de cobro (`bill.due_day`) lo configura el usuario en la app y es editable. No se precarga.
- Cada `bill` con acción `pay` o `verify` genera una ocurrencia mensual `fixed` con `source = 'bill'`.
- `none` no genera ocurrencias; aparece solo en la vista por inmueble.
- Vista agrupada por `space`: Dúplex, Apartamento propio, Personal.
- `link` guarda el enlace de pago (PSE) para abrirlo desde la ocurrencia.

## Fuera de alcance

Control de gasto, montos históricos y consumo de servicios. Las tareas futuras del apartamento a arrendar (contrato, predial, arreglos) se crean como quehaceres normales cuando surjan.
