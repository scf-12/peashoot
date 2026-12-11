# Catálogo de quehaceres

38 quehaceres en 6 dominios (`aseo`, `ropa`, `mantenimiento`, `plantas`, `alimentacion`, `pagos`), más 15 obligaciones de pago que se expanden de las filas de pagos. Este catálogo es la semilla de datos de M1 y M2: el `id` se usa tal cual en `task_template.id` y los seeds.

La recurrencia usa los seis tipos de [recurrencia.md](recurrencia.md). 15 quehaceres dependen hoy de memoria o de revisar a ojo: los 12 `need`, los 2 `consumption` y el descongelado. Ahí es donde la app aporta más. (El perfil original contaba 13 porque tenía fogones y basura de cocina en otros tipos.)

## Quehaceres

| id | Quehacer | Dominio | Zona o activo | Recurrencia | Regla actual |
| --- | --- | --- | --- | --- | --- |
| `robot-aspirar` | Robot aspira y trapea | aseo | Dúplex (2 pisos) | fixed | Miércoles y domingo |
| `robot-vaciar` | Vaciar depósito del robot | mantenimiento | Robot | counter | Cada N usos (N por definir) |
| `robot-agua` | Llenar agua limpia y botar agua sucia | mantenimiento | Robot | event | Antes y después de cada uso |
| `cocina-limpiar` | Limpiar cocina tras cocinar | aseo | Cocina | event | Después de cada comida |
| `cocina-fogones` | Limpiar fogones | aseo | Cocina | need ¹ | 1 a 2 veces por semana |
| `cocina-profunda` | Limpieza profunda de cocina (grasa, piso) | aseo | Cocina | fixed | Semanal |
| `nevera-limpiar` | Limpiar nevera y congelador | mantenimiento | Nevera | need | Sin definir |
| `inodoros` | Limpiar inodoros | aseo | Baño 1, Baño 2 | fixed | Semanal |
| `espejos` | Limpiar espejos | aseo | Baño 1, Baño 2 | need | Sin definir |
| `ducha-vidrio` | Vidrio de la ducha | aseo | Baños | fixed | Mensual |
| `ducha-juntas` | Juntas de la ducha | aseo | Baños | need | Casi nunca; quiere mejorarlo |
| `bano1-profunda` | Limpieza profunda baño 1er piso | aseo | Baño 1 | need | Sin definir |
| `bano2-profunda` | Limpieza profunda baño 2º piso | aseo | Baño 2 | need | Sin definir |
| `polvo` | Quitar polvo de muebles | aseo | Sala, estudio, cuarto, comedor | need | "Cada cierto tiempo" |
| `balcon` | Barrer el balcón | aseo | Balcón | need | Sin definir |
| `ropa-lavar` | Lavar ropa por tipo (pantalones, color, delicada, blanca) | ropa | Lavadora + tendedero | fixed + recurso | Miércoles y domingo, tandas en serie |
| `toallas` | Lavar toallas | ropa | Lavadora + tendedero | fixed + recurso | Domingo |
| `ropa-cama` | Lavar ropa de cama | ropa | Lavadora + tendedero | floating + recurso | Cada ~14 días |
| `lavadora-tambor` | Limpiar tambor de la lavadora | mantenimiento | Lavadora | counter | Cada 30 lavadas |
| `basura-cocina` | Sacar basura de cocina | aseo | Cocina | need + ventana ² | 2 a 3 veces por semana; camión lun, mié, vie |
| `basura-banos` | Sacar basura de baños | aseo | Baños | need | 1 a 2 semanas según llenado |
| `filtro-1` | Cambiar filtro de agua 1 | mantenimiento | Filtro 1 | floating | Cada 90 días |
| `filtro-2` | Cambiar filtro de agua 2 | mantenimiento | Filtro 2 | floating | Cada 180 días |
| `plantas-regar` | Regar cada planta | plantas | 7 plantas (un template por planta) | need + medición | Según medidor de humedad |
| `plantas-hojas` | Limpiar hojas | plantas | 7 plantas | need | Sin definir |
| `plantas-suplemento` | Suplemento en el riego | plantas | 7 plantas | fixed | Mensual |
| `desayuno` | Cocinar desayuno | alimentacion | Cocina | fixed | Diario |
| `almuerzo-cena` | Cocinar almuerzo y cena | alimentacion | Cocina | fixed | Diario |
| `descongelar` | Descongelar proteína y verduras | alimentacion | Congelador | event (del menú) | Cada mañana; se olvida |
| `batch-carbos` | Batch de carbohidratos y legumbres | alimentacion | Cocina | consumption | Cada ~3 días |
| `mercado` | Mercado (Fruver y Éxito) | alimentacion | Tiendas | consumption | Fin de semana, si falta algo |
| `pago-arriendo` | Pagar arriendo | pagos | Dúplex | fixed mensual | Ver tabla de pagos |
| `pago-agua-duplex` | Pagar agua | pagos | Dúplex | fixed mensual | |
| `pago-etb` | Pagar internet ETB | pagos | Dúplex | fixed mensual | |
| `verif-luz-gas-duplex` | Verificar débito de luz y gas | pagos | Dúplex | fixed mensual | |
| `pago-apto` | Pagar agua, luz y administración | pagos | Apartamento propio | fixed mensual | |
| `verif-hipoteca-lineas` | Verificar hipoteca y líneas móviles | pagos | Apartamento propio, personal | fixed mensual | Revisión opcional |
| `suscripciones` | Suscripciones | pagos | Personal | fixed mensual | Solo informativo |

¹ La fuente decía "frecuencia" (1 a 2 por semana), que no es uno de los seis tipos. Se modela como `need` con `ideal_days: 4`. Ver [P-1](preguntas-abiertas.md).
² La fuente la listaba como fija, pero la definición del modificador "ventana" la usa como ejemplo de `need`. Se toma `need` + `allowed_days: MO,WE,FR`. Ver [P-2](preguntas-abiertas.md).

Restricciones físicas que cambian la programación: el secado al sol obliga a lavar las tandas una tras otra (recurso `tendedero`, capacidad 1), y el camión de basura solo pasa lunes, miércoles y viernes.

## Pagos

Cada fila es un `bill`. Las filas de pagos de la tabla anterior agrupan estas obligaciones para la vista de quehaceres; el `bill` es la unidad real. El día límite o de cobro lo configura el usuario en la app (`bill.due_day`). Comportamiento en [pagos.md](pagos.md).

| Concepto | Inmueble | Método | Acción |
| --- | --- | --- | --- |
| Arriendo | Dúplex | Transferencia manual | Pagar |
| Agua | Dúplex | PSE manual | Pagar |
| Internet ETB | Dúplex | PSE manual | Pagar |
| Electricidad | Dúplex | Débito automático | Verificar |
| Gas | Dúplex | Débito automático | Verificar |
| Agua | Apartamento propio | PSE manual | Pagar |
| Electricidad | Apartamento propio | PSE manual | Pagar |
| Administración | Apartamento propio | PSE manual | Pagar |
| Hipoteca | Apartamento propio | Transferencia automática | Verificar (opcional) |
| Línea móvil Claro | Personal | Débito automático a ahorros | Verificar (opcional) |
| Línea móvil Movistar | Personal | Débito automático a ahorros | Verificar (opcional) |
| Netflix | Personal | Tarjeta de crédito | Ninguna |
| Spotify | Personal | Tarjeta de crédito | Ninguna |
| iCloud | Personal | Tarjeta de crédito | Ninguna |
| Claude | Personal | Tarjeta de crédito | Ninguna |

## Espacios, zonas y activos

| Tipo | Valores |
| --- | --- |
| space | Dúplex, Apartamento propio, Personal ³ |
| area (Dúplex) | Cocina, Baño 1, Baño 2, Sala, Estudio, Cuarto, Comedor, Balcón |
| asset | Robot, Lavadora, Tendedero, Nevera, Filtro 1, Filtro 2, Planta 1…7 |
| counter | `robot.usos`, `lavadora.ciclos` |

³ "Personal" no es un inmueble; se modela como `space` para agrupar pagos sin inmueble. Ver [P-5](preguntas-abiertas.md).
