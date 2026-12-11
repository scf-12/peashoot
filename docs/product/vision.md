# Visión

Reemplazar Recordatorios de iPhone por una app móvil propia, local-first, que planifica el día a partir de los seis patrones reales de recurrencia de la casa y mide cuánto toma cada quehacer.

## Problema

Recordatorios solo modela recurrencia fija. 15 de los 38 quehaceres del [catálogo](catalogo-quehaceres.md) dependen de memoria o de revisar a ojo, y los dos dolores principales (olvidar descongelar y olvidar comprar algo) salen de lo mismo: el menú y el inventario viven en la cabeza. Ninguna app del [benchmark](../discovery/benchmark-apps.md) cubre más de dos de los seis patrones.

## Usuario

Una persona que vive sola en un dúplex arrendado, administra además un apartamento propio y trabaja en remoto. Detalle en la [entrevista](../discovery/entrevista-quehaceres.md).

## Alcance

| Dentro | Fuera |
| --- | --- |
| Aseo, ropa, basura y plantas | Ejercicio, salud, cuidado personal |
| Alimentación, inventario y mercado | Vehículo, documentos, trámites |
| Mantenimiento de equipos | Vida social |
| Pagos de servicios e inmuebles (Pagar / Verificar) | Control de gasto o consumo |
| | Hogar compartido y reparto entre personas (hoy vive solo) |

Que el núcleo sea extensible a otros dominios es un requisito de diseño, no una invitación a modelarlos ahora.

## Diferenciadores

1. **Motor de recurrencia unificado**: seis patrones y dos modificadores reducidos a una urgencia común, en una sola lista "Hoy".
2. **Medición de tiempo**: Iniciar / Terminar en cada ocurrencia; la duración estimada se aprende sola (mediana de las últimas 5).
3. **Plan por capacidad**: la lista del día no supera los minutos disponibles.
4. **Tareas que nacen de datos**: el menú genera el descongelado, el inventario genera el mercado, los usos generan el mantenimiento.
5. **Datos propios**: funciona sin conexión, sin Claude en runtime y sin depender de un tercero.

## Criterio de éxito

Santiago deja de usar Recordatorios para el hogar (salida de M1, ver [roadmap](../../.specify/memory/roadmap.md)).

## Ideas para después del MVP

Reprogramación de lo atrasado sin culpa, aprendizaje de intervalos, puntaje de constancia que decae suave (estilo Loop), disparadores por clima o festivos, widgets, integración con el robot, analítica de minutos por dominio.
