# Alimentación e inventario

Con porciones fijas (400 g de proteína, 3 huevos y 1 arepa al día), la app calcula el descongelado y la lista de mercado sin que el usuario registre casi nada. Módulo de M2; tablas `inventory_item` y `meal_slot` en [modelo-de-datos.md](modelo-de-datos.md).

## Porciones estándar

| Comida | Porción |
| --- | --- |
| Almuerzo y cena | 200 g proteína, 150 g verdura, 100 g carbohidrato |
| Desayuno | 3 huevos, 1 arepa, 150 g frutos rojos |

Seguimiento: proteína, huevos y arepas con `tracking = 'exact'`; verduras, arroz, papa y frutos rojos con `tracking = 'estimate'`.

## Cómo resuelve cada dolor

| Dolor | Qué hace la app | Qué hace el usuario |
| --- | --- | --- |
| Olvidar descongelar | Al definir el almuerzo crea la ocurrencia "Descongelar" con hora = almuerzo − `thaw_hours`. Si no hay menú a tiempo, propone la proteína con más stock y avisa a una hora fija (después del desayuno) | Un toque para confirmar o cambiar; al confirmar se descuentan 400 g del stock |
| Olvidar comprar algo | Lista = consumo diario × días hasta el próximo mercado + reserva − stock, agrupada por tienda (Fruver, Éxito) | Revisar y marcar lo comprado; lo `exact` se suma solo |
| Comprar de más | La lista muestra stock y días de cobertura por producto, y no sugiere lo que ya alcanza | Nada |
| Productos a ojo | Estima con el consumo teórico y el día de mercado pregunta "¿alcanza para N días?" | Sí o no por producto; la estimación se corrige sola |

## Tareas que genera

- `descongelar` (`event`, `source = 'meal_plan'`)
- `batch-carbos` y `mercado` (`consumption`, `source = 'inventory'`)
