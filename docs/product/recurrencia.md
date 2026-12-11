# Recurrencia

Seis patrones cubren los 38 quehaceres, y dos modificadores aplican sobre cualquiera. Todos se reducen a una urgencia normalizada para ordenarlos juntos en la vista "Hoy".

## Urgencia

```latex
u = \frac{\text{tiempo (o uso) transcurrido}}{\text{intervalo ideal}}
```

u ≥ 1 significa que ya toca. Por tipo: la fija vale 1 en su fecha, la flotante es la fórmula exacta en días, el contador usa `valor / umbral`, y la de necesidad usa el intervalo aprendido.

## Patrones

| `recurrence_kind` | Qué dispara la tarea | Próxima fecha | Ejemplos |
| --- | --- | --- | --- |
| `fixed` | Calendario (RRULE, RFC 5545) | Siguiente ocurrencia de la regla, sin importar cuándo se completó | Robot mié y dom, toallas los domingos, pagos mensuales |
| `floating` | Tiempo desde la última vez | Última completada + intervalo | Ropa de cama 14 días, filtros 90 y 180 días |
| `counter` | Usos de un activo | Cuando el contador llega al umbral; se reinicia al completar | Tambor a las 30 lavadas, vaciar robot cada N usos |
| `need` | Estado observado o medido | Intervalo aprendido del historial; se adelanta si se registra "está sucio" o una lectura bajo el umbral | Riego por humedad, espejos, polvo, basura de baños |
| `consumption` | Inventario que se agota | Stock / consumo diario, menos la anticipación | Mercado, batch de carbohidratos |
| `event` | Otra tarea o un plan | Relativa a otra tarea: antes (anticipación) o después | Descongelar antes del almuerzo, limpiar cocina después de cocinar, agua del robot |

## Modificadores

- **Ventana permitida** (`allowed_days`): días en que la tarea puede hacerse. La basura de cocina es `need` y solo se programa lunes, miércoles o viernes.
- **Recurso compartido** (`resource`): el tendedero tiene capacidad de una tanda, así que las tandas de ropa se encadenan en vez de programarse en paralelo.

## Aprendizaje del intervalo (`need`)

Cada vez que se completa, se guarda cuántos días pasaron y se ajusta el intervalo ideal, por ejemplo con una media móvil. Para las plantas: se registra la humedad en cada riego (`reading`) y el intervalo de cada planta sale de los datos.

## Ejemplos del campo `recurrence`

```json
{ "kind": "fixed",       "rrule": "FREQ=WEEKLY;BYDAY=WE,SU" }
{ "kind": "floating",    "every_days": 90 }
{ "kind": "counter",     "counter_id": "lavadora.ciclos", "threshold": 30 }
{ "kind": "need",        "ideal_days": 5, "learn": true, "metric": "humedad", "below": 3 }
{ "kind": "consumption", "item_id": "arroz", "lead_days": 1 }
{ "kind": "event",       "after": "cocinar_almuerzo" }
```

Para `fixed` se usa la librería [`rrule`](https://github.com/jkbrzt/rrule) (JS).

## Comparación con los modelos del mercado

El benchmark encontró cuatro modelos en el mercado. Se mapean así:

| Modelo del mercado | Patrón aquí | Quién lo tiene |
| --- | --- | --- |
| Fija (calendario) | `fixed` | Todas |
| Flotante (tras completar) | `floating` | Todoist, TickTick, Things |
| Por necesidad | `need` | Tody, Sweepy |
| Por frecuencia (hábito, X por semana) | No se usa: se modela como `need` con `ideal_days` | Apps de hábitos, TickTick |
| — | `counter`, `consumption`, `event` | Ninguna |
