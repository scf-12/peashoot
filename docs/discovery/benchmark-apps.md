# Benchmark de apps de tareas, quehaceres y hábitos

Investigación de mercado de octubre de 2026. Precios en USD tomados de las páginas enlazadas en ese mes; las filas sin enlace usan datos generales no verificados ese mes, y *aprox.* marca lo no confirmado. La propuesta que salió de aquí vive ahora en [visión](../product/vision.md), los [ADR](../adr/) y el [roadmap](../../.specify/memory/roadmap.md).

## Resumen

Ninguna app cubre a la vez tareas puntuales, quehaceres recurrentes del hogar y hábitos. Cada categoría resuelve una parte:

- **Gestores de tareas** (Todoist, TickTick, Things) capturan y fechan muy bien, pero tratan un quehacer como fecha fija: si te atrasas, se acumula en rojo y no se reprograma con lógica.
- **Apps de hogar** (Tody, Sweepy) modelan la recurrencia por *necesidad*, que es lo correcto para limpieza, pero son débiles para tareas puntuales, no tienen API y Tody solo existe en Apple.
- **Apps de hábitos** (Habitica, Habitify, Loop) miden constancia, pero no saben de esfuerzo, duración ni hogar.

Frente a Recordatorios de iPhone, que solo cubre la recurrencia fija, la oportunidad es un motor de recurrencia unificado con plan diario por capacidad en minutos y medición de tiempo, algo que ninguna app de quehaceres hace hoy.

## Alcance del benchmark

| Categoría | Apps | Qué resuelven |
| --- | --- | --- |
| Gestores de tareas | Todoist, TickTick, Things 3, Microsoft To Do, Any.do, Google Tasks, Apple Recordatorios | Capturar, fechar y priorizar tareas |
| Quehaceres del hogar | Tody, Sweepy, Flatastic, OurHome (descontinuada) | Limpieza recurrente y reparto en casa |
| Hábitos y gamificación | Habitica, Habitify, Streaks, Loop | Constancia y rachas |
| Todo-en-uno | Notion | Sistemas a medida sobre bases de datos |

Criterios: plataformas, precio, modelo de recurrencia, colaboración, uso sin conexión, API o exportación, y motivación.

## Tabla comparativa

Solo Tody y Sweepy reprograman por necesidad real, y solo Todoist, TickTick, Habitica, Microsoft To Do, Google Tasks y Notion ofrecen API pública.

| App | Plataformas | Precio (USD) | Recurrencia | Colaboración | API / exportación |
| --- | --- | --- | --- | --- | --- |
| [Todoist](https://costbench.com/software/project-management/todoist/) | iOS, Android, web, Mac, Windows, Watch | Gratis (5 proyectos) · Pro 5/mes anual · Business 8/usuario | Fija y tras completar (`every!`), lenguaje natural | Proyectos compartidos | API REST, webhooks |
| [TickTick](https://makerstack.co/reviews/ticktick-review/) | iOS, Android, web, Mac, Windows, Watch | Gratis · Premium 35,99/año | Fija y tras completar, hábitos aparte | Listas compartidas | Open API (limitada) |
| [Things 3](https://lifestack.ai/blog/things-3-pricing) | Solo Apple | Pago único: 9,99 iPhone · 19,99 iPad · 49,99 Mac | Fija y tras completar; mejorada en [v3.23](https://borncity.com/news/things-3-23-cultured-code-ueberarbeitet-wiederholungs-system/) | No | URL scheme, Atajos |
| Microsoft To Do | iOS, Android, Windows, Mac, web | Gratis | Fija | Listas compartidas | Microsoft Graph |
| [Any.do](https://lifestack.ai/blog/anydo-pricing) | iOS, Android, web, Mac, Windows | Gratis (sin recurrentes) · Premium 4,99/mes anual · Family 8,33/mes | Fija, solo en Premium | Family: lista de mercado y 4 proyectos | Limitada |
| Google Tasks | iOS, Android, web | Gratis | Fija | No (salvo Workspace) | Tasks API |
| Apple Recordatorios | Solo Apple | Gratis | Fija | Listas compartidas | EventKit, Atajos |
| [Tody](https://apps.apple.com/us/app/-/id595339588) | iOS, Mac, Vision Pro | Pago único: Solo 9,99 · Duo 24,99 · Family 39,99 | Por necesidad (indicador verde a rojo) | Hogar, FairShare | No |
| [Sweepy](https://apps.apple.com/app/id1498897320) | iOS, Android | 3,99/mes o 19,99/año | Por suciedad de cada cuarto | Reparto automático | No |
| [Flatastic](https://www.flatastic-app.com/en/premium/) | iOS, Android | Gratis con anuncios · Premium por hogar | Fija con rotación | Hogar, gastos compartidos | CSV de gastos |
| [OurHome](https://alternativeto.net/software/ourhome/about/) | Descontinuada | — | — | — | — |
| [Habitica](https://toolradar.com/tools/habitica/pricing) | iOS, Android, web | Gratis · desde 4,99/mes | Hábitos, diarias y pendientes | Grupos | API pública, código abierto |
| [Habitify](https://toolradar.com/tools/habitify/pricing) | iOS, Android, Mac, web | Gratis (3 hábitos) · 2,49/mes · 59,99 de por vida | Frecuencia de hábito | No | API y exportación |
| Streaks | Solo Apple | Pago único (aprox. 5) | Frecuencia de hábito | No | Salud, Atajos |
| Loop Habit Tracker | Android | Gratis, código abierto | Frecuencia con puntaje de fuerza | No | CSV, SQLite |
| [Notion](https://tinycommand.com/blogs/notion-pricing-2026) | iOS, Android, web, Mac, Windows | Gratis · Plus 12/usuario/mes anual | Plantillas repetidas | Total | API pública |

## Fortalezas y brechas por categoría

### Gestores de tareas

| App | Fortalezas | Brechas para quehaceres |
| --- | --- | --- |
| Todoist | Lenguaje natural, recurrencia tras completar, API e integraciones | Gratis limitado a 5 proyectos; lo atrasado se acumula; sin duración en el plan gratuito |
| TickTick | Tareas, hábitos, pomodoro y calendario en una app; barato | Hábitos y tareas son mundos separados; API limitada |
| Things 3 | Flujo "Hoy / Pronto / Algún día" muy pulido; pago único | Solo Apple; sin colaboración; sin API real |
| Microsoft To Do | Gratis, "Mi día", integración con Outlook | Recurrencia solo fija; Microsoft empuja Planner, según reportes de 2026 |
| Any.do | Planificador diario, recordatorios por WhatsApp y ubicación | Recurrentes tras el muro de pago |
| Google Tasks | Integrado a Gmail y Calendar | Muy básico: sin etiquetas ni prioridades |
| Apple Recordatorios | Gratis, listas inteligentes, Siri | Solo Apple; recurrencia fija; sin estadísticas |

### Quehaceres del hogar

| App | Fortalezas | Brechas |
| --- | --- | --- |
| Tody | Sin fechas límite: indicador de verde a rojo por frecuencia; retos y premios | Solo Apple; sin API; solo limpieza |
| Sweepy | Mide suciedad por cuarto, prioriza lo urgente, plan diario | Suscripción para lo importante; sin API; ignora el tiempo disponible hoy |
| Flatastic | Rotación de turnos, gastos y mercado para roommates | Recurrencia fija; pensada para pisos compartidos |
| OurHome | Puntos y recompensas | Descontinuada: riesgo real de depender de terceros |

Home Routines (iOS, pago único) usa "zonas de enfoque" que rotan cada semana; patrón útil para limpieza profunda, estado actual no verificado.

### Hábitos y todo-en-uno

| App | Fortalezas | Brechas |
| --- | --- | --- |
| Habitica | RPG con grupos y misiones; código abierto y API | La gamificación cansa; castiga en vez de ajustar |
| Habitify | Interfaz limpia, estadísticas, plan de por vida | Gratis solo 3 hábitos; sin tareas puntuales |
| Streaks | Marca hábitos con datos de Salud de Apple | Solo Apple; máximo de hábitos limitado |
| Loop | Gratis y abierto; "fuerza del hábito" que no se reinicia por un día perdido | Solo Android; sin nube |
| Notion | Bases de datos, vistas, fórmulas y API | Móvil y recordatorios lentos; sin recurrencia por necesidad; mantenerlo recae en ti |

Idea rescatable de Loop: medir la constancia como un puntaje que decae suave, no como una racha que se rompe.

## Cobertura del mercado frente a los quehaceres reales

Recordatorios de iPhone solo cubre bien el patrón fijo, y ninguna app cubre más de dos de los seis patrones del [catálogo](../product/catalogo-quehaceres.md).

| Patrón | Recordatorios de iPhone | Mejor app del mercado | Qué le falta al mercado |
| --- | --- | --- | --- |
| Fija | Sí | Todas | Nada relevante |
| Flotante | No | Todoist, TickTick, Things | — |
| Contador | No | Ninguna | Que completar "lavar ropa" sume al contador del activo |
| Por necesidad o medición | No | Tody, Sweepy (sin mediciones) | Registrar lecturas y aprender el intervalo por planta o zona |
| Por consumo | No | Ninguna | Inventario con consumo diario que genere lista y tarea |
| Evento o dependencia | No (solo ubicación) | Ninguna | Tareas relativas a otra, con horas de anticipación |
| Ventana permitida | No | Ninguna | Restringir una tarea por necesidad a ciertos días |
| Recurso compartido | No | Ninguna | Encadenar tareas que comparten un recurso |
| Pagos | Solo aviso | Ninguna | Método, acción Pagar o Verificar y vista por inmueble |
| Medición de tiempo | No | TickTick (pomodoro) | Iniciar y Terminar por quehacer y estimación automática |

Los 13 quehaceres que hoy dependen de memoria caen justo en las filas sin cobertura (necesidad, consumo, evento).

## Brechas y oportunidades

Ordenadas por impacto en el día a día. Las marcadas *(fuera de alcance)* aplican a hogares compartidos y se conservan solo como referencia.

1. **Un solo modelo de recurrencia por app.** Motor unificado con una urgencia común.
2. **Lo atrasado se acumula en rojo.** Reprogramación automática por prioridad, sin culpa.
3. **No existe capacidad diaria.** Duración por tarea y un plan que no supera los minutos disponibles.
4. **Tareas, quehaceres y hábitos en apps separadas.** Una entidad con tipo y varias vistas.
5. **Reparto manual en el hogar.** Reparto por carga en minutos. *(fuera de alcance: vive solo)*
6. **Sin contexto.** Disparadores por clima (no regar si llovió), día laboral o festivo.
7. **Datos cerrados y riesgo de cierre.** Local-first, exportación total.
8. **Gamificación que castiga.** Puntaje de constancia que decae suave.
9. **Estimaciones que nunca aprenden.** Ajustar duración e intervalo con el historial real.
10. **Consumibles desconectados.** Tareas que nacen de un consumible (filtro, gas) con vida útil.

## Fuentes

- [Todoist: planes y precios (CostBench)](https://costbench.com/software/project-management/todoist/)
- [TickTick: reseña y precios (MakerStack)](https://makerstack.co/reviews/ticktick-review/)
- [Things 3: precios (Lifestack)](https://lifestack.ai/blog/things-3-pricing)
- [Things 3.23: cambios en repeticiones (BornCity)](https://borncity.com/news/things-3-23-cultured-code-ueberarbeitet-wiederholungs-system/)
- [Any.do: precios (Lifestack)](https://lifestack.ai/blog/anydo-pricing)
- [Tody en App Store](https://apps.apple.com/us/app/-/id595339588)
- [Sweepy en App Store](https://apps.apple.com/app/id1498897320)
- [Flatastic Premium](https://www.flatastic-app.com/en/premium/)
- [OurHome descontinuada (AlternativeTo)](https://alternativeto.net/software/ourhome/about/)
- [Habitica: precios (Toolradar)](https://toolradar.com/tools/habitica/pricing)
- [Habitify: precios (Toolradar)](https://toolradar.com/tools/habitify/pricing)
- [Notion: precios 2026 (TinyCommand)](https://tinycommand.com/blogs/notion-pricing-2026)
