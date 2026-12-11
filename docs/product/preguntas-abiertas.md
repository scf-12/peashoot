# Preguntas abiertas

Inconsistencias encontradas al consolidar los documentos (2026-11-29). Cada una tiene la resolución que se aplicó en estos docs; confirmar o cambiar antes de la feature indicada.

| id | Tema | Conflicto en las fuentes | Resolución aplicada | Confirmar antes de |
| --- | --- | --- | --- | --- |
| P-1 | Fogones | El perfil usa "frecuencia" (1 a 2 por semana), que no es uno de los seis tipos | `need` con `ideal_days: 4` | Feature de catálogo (M1) |
| P-2 | Basura de cocina | El perfil la lista como fija, pero la usa como ejemplo de `need` + ventana | `need` + `allowed_days: MO,WE,FR` | Feature de recurrencia (M1) |
| P-3 | Patrones en M1 | El plan de Spec Kit pone "6 patrones" en M1, pero `consumption` necesita inventario (M3) y el descongelado necesita menú (M3) | M1: `fixed`, `floating`, `counter`, `need`, `event` entre tareas y los dos modificadores. `consumption` y el descongelado pasan a M3 | Escribir el roadmap con `/speckit-roadmap-write` |
| P-4 | Exportar / importar JSON | Estaba en el MVP del benchmark y no en el roadmap | Añadido a M1 como feature `planned` (protege los datos antes de tener sync en M4) | Inicio de M1 |
| P-5 | Espacio "Personal" | Pagos personales (líneas, suscripciones) no tienen inmueble | Se modela como un `space` más | Feature de pagos (M2) |
| P-6 | Reprogramar lo atrasado | En el MVP del benchmark; no en el roadmap | En M1 lo atrasado queda arriba por urgencia (u > 1). El reparto explícito en días siguientes pasa a M5 | Inicio de M1 |
| P-7 | Duración del MVP | El benchmark estimaba 4 a 6 semanas para un MVP que incluía pagos | Se toma como estimación para M1 + M2 | Cierre de M0 |
| P-8 | Vaciar robot | Umbral N de usos sin definir | Por defecto N = 1 (tras cada uso), editable | Feature de catálogo (M1) |
| P-9 | Formato de `roadmap.md` | La extensión `speckit-roadmap` genera su propio formato (ledger con Sync Impact Report y estados propios) | Verificado en v0.1.1: `speckit.roadmap.write` enmienda un roadmap existente sin borrar contenido. El roadmap actual se conserva y la extensión lo adapta en la primera ejecución | `/speckit-roadmap-write` |
