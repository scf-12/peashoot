# Peashoot

App móvil para definir, organizar y mantener los quehaceres del hogar: limpieza, alimentación y mercado, mantenimiento y pagos.

> **Estado:** en desarrollo temprano. Aún no hay versión publicada. Hito activo: **M0 · Fundaciones** ([roadmap](.specify/memory/roadmap.md)).

## Qué la hace distinta

- **Motor de recurrencia unificado**: seis patrones reales (`fixed`, `floating`, `counter`, `need`, `event`, `consumption`) y dos modificadores reducidos a una sola urgencia, en una lista "Hoy". Ver [recurrencia](docs/product/recurrencia.md).
- **Medición de tiempo**: Iniciar / Terminar en cada quehacer; la duración estimada se aprende del historial. Ver [medición de tiempo](docs/product/medicion-tiempo.md).
- **Plan por capacidad**: la lista del día no supera los minutos disponibles.
- **Tareas que nacen de datos**: el menú genera el descongelado, el inventario genera el mercado, los usos generan el mantenimiento.
- **Local-first**: funciona sin conexión y los datos se exportan completos.

Más contexto en la [visión del producto](docs/product/vision.md).

## Stack

React Native + Expo + TypeScript, con SQLite local (expo-sqlite + Drizzle). Sincronización multi-dispositivo prevista con Supabase + PowerSync. Las decisiones están en [`docs/adr/`](docs/adr/).

## Estructura del repositorio

```text
.
├── .specify/
│   ├── memory/
│   │   ├── constitution.md   # Principios invariantes del proyecto
│   │   ├── roadmap.md        # Hitos M0..M5, features y estado actual
│   │   └── roadmap-decisions.md  # Por qué cambió el roadmap
│   ├── templates/            # Plantillas de Spec Kit (spec, plan, tasks…)
│   ├── scripts/              # Scripts de Spec Kit
│   └── workflows/
├── .claude/skills/           # Comandos /speckit-* para el agente
├── docs/
│   ├── discovery/            # Entrevista y benchmark (histórico)
│   ├── product/              # Especificación canónica entre features
│   ├── adr/                  # Decisiones de arquitectura
│   └── process/              # Cómo se trabaja con Spec Kit
└── specs/                    # Una carpeta por feature (se crea con /speckit-specify)
```

El índice de la documentación y las reglas de dónde va cada cosa están en [docs/README.md](docs/README.md).

## Cómo se trabaja

El desarrollo sigue [Spec Kit](https://github.com/github/spec-kit) (v1.5.0): cada capacidad es una feature con su `spec.md`, `plan.md` y `tasks.md` en `specs/NNN-nombre/`, en su propia rama y PR. Las features se agrupan en hitos según el [roadmap](.specify/memory/roadmap.md) y todas respetan la [constitución](.specify/memory/constitution.md). Detalle del proceso en [docs/process/spec-kit.md](docs/process/spec-kit.md).

Convenciones:

- Todo cambio entra por pull request a `main`.
- Commits semánticos ([Conventional Commits](https://www.conventionalcommits.org/)), cortos y uno por conjunto lógico de archivos.

## Licencia

Código fuente disponible bajo la [PolyForm Noncommercial License 1.0.0](LICENSE). Se permite usarlo, estudiarlo y modificarlo con fines no comerciales.

Cualquier uso comercial, incluida la publicación o monetización de la app o de obras derivadas, requiere una licencia aparte del autor. Para solicitarla, abre un issue o contacta a [@scf-12](https://github.com/scf-12).

Copyright (c) 2026 Santiago Cortés.
