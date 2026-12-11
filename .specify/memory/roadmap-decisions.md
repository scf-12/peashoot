# Decisiones y cambios del roadmap

Registro de por qué el [roadmap](roadmap.md) es como es. Una entrada por cambio de alcance, orden, hito o proceso; la más reciente arriba. Los cambios de estado de una feature no se registran aquí: quedan en el historial de git.

Las decisiones de arquitectura van en [`docs/adr/`](../../docs/adr/); una entrada de este registro las enlaza cuando las provoca.

## R-003 · 2026-12-11 · Features verticales por patrón y Alimentación antes que Pagos

**Decisión**

- M0 pasa a ser una sola feature (`001-fundacion`). La CI es una tarea de la fundación, y el esquema entra por deltas en cada feature en vez de crearse completo al inicio.
- M1 se corta en rebanadas verticales: un esqueleto andante (`fixed` + `floating` + Hoy) y una feature por patrón o modificador, cada una con su UI, su comportamiento en Hoy y la semilla de sus quehaceres.
- El catálogo de 38 quehaceres pasa al final de M1, sobre el import JSON.
- El plan por minutos disponibles sale de la vista Hoy y queda como feature propia al final de M1.
- Alimentación pasa a M2 y Pagos a M3. Dentro de Alimentación, el descongelado va primero.

**Motivo**

- `005-motor-recurrencia` (5 patrones y 2 modificadores) y `006-vista-hoy` eran capas horizontales: no se podían probar por separado como usuario y superaban el tamaño de un PR revisable.
- Cargar el catálogo exige que existan todos los patrones.
- Olvidar descongelar es el dolor n.º 1 de la [entrevista](../../docs/discovery/entrevista-quehaceres.md); nunca se ha pasado un pago. En M1 los pagos se cubren con recurrencia `fixed` mensual.
- El aprendizaje de intervalos y las lecturas de plantas se quedan en M5 porque necesitan historial.

**Antes → después**

| Antes | Después |
| --- | --- |
| 001-scaffold-expo, 002-ci, 003-db-base | 001-fundacion |
| 004-catalogo | 006-espacios-zonas-activos y 011-catalogo-inicial |
| 005-motor-recurrencia | 002-hoy-fijo-flotante, 007-contadores, 008-necesidad, 009-ventana-recurso, 010-eventos |
| 006-vista-hoy | 002-hoy-fijo-flotante y 012-plan-por-capacidad |
| 007-medicion-tiempo | 004-medicion-tiempo |
| 008-notificaciones | 003-notificaciones |
| 009-export-import | 005-export-import |
| 010-pagos (M2) | 016-pagos (M3) |
| 011-inventario, 012-menu-descongelado, 013-lista-mercado (M3) | 013-menu-descongelado, 014-inventario, 015-lista-mercado (M2) |
| 014-sync | 017-sync |
| 015..018 (M5) | 018..021 (M5) |

**Pendiente que bloquea features:** ADR 0005 (IDs y timestamps compatibles con sync, antes de 001) y ADR 0006 (modelo de tiempo y materialización de ocurrencias, antes de 002).

## R-002 · 2026-12-11 · Estado y decisiones en archivos separados; sin extensión `speckit-roadmap`

**Decisión:** `roadmap.md` describe solo el estado actual y se reescribe en cada cambio. Las decisiones y su historia van en este archivo. Se descarta la extensión `speckit-roadmap`.

**Motivo:** la extensión (v0.1.1) obliga a lo contrario: guarda un Sync Impact Report y una sección de decisiones dentro del roadmap, y tacha el contenido reemplazado en vez de borrarlo. Sus comandos `brief`, `debrief` y `sync` son de solo lectura; los cubren `/speckit-analyze` y la revisión del PR.

## R-001 · 2026-11-29 · Roadmap inicial M0..M5

Primer roadmap con las features 001..018. Los criterios de salida de M0 y M1 vienen del plan original; los de M2 a M5 se propusieron al consolidar la documentación. `consumption` y el descongelado pasaron de M1 a M3, y el export JSON entró a M1 (ver P-3 y P-4 en [preguntas abiertas](../../docs/product/preguntas-abiertas.md)).
