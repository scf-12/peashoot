<!--
SYNC IMPACT REPORT
==================
Version change: plantilla → 1.0.0
Bump rationale: MAJOR — ratificación inicial a partir de docs/process/constitution-input.md.

Principios añadidos:
  - I. Local-first y offline
  - II. TypeScript estricto
  - III. Stack fijo
  - IV. El esquema es la fuente de verdad
  - V. Núcleo genérico
  - VI. Lógica pura y probada (NO NEGOCIABLE)
  - VII. Autonomía en runtime
  - VIII. Los datos son del usuario
  - IX. Accesibilidad
  - X. Decisiones en ADR
Secciones añadidas: Restricciones técnicas, Flujo de trabajo, Gobernanza.

Plantillas revisadas:
  - .specify/templates/plan-template.md ✅ (su "Constitution Check" se llena con estos principios)
  - .specify/templates/spec-template.md ✅ (sin cambios)
  - .specify/templates/tasks-template.md ✅ (tests obligatorios del principio VI se reflejan por feature)

TODOs: ninguno.
-->

# Constitución de Peashoot

Solo invariantes: aplican a todos los hitos y a todas las features. El roadmap, el alcance y las fechas viven en [roadmap.md](roadmap.md) y en `docs/product/`, nunca aquí.

## Principios

### I. Local-first y offline

Toda funcionalidad funciona sin conexión. Los datos viven en el dispositivo; el servidor, cuando exista, solo sincroniza y nunca es requisito para usar la app. Ver [ADR 0002](../../docs/adr/0002-local-first-sqlite-drizzle.md).

### II. TypeScript estricto

TypeScript de punta a punta con `strict: true`. Sin `any` implícito; un `any` explícito necesita un comentario que lo justifique.

### III. Stack fijo

React Native + Expo + expo-sqlite + Drizzle ORM. Cambiar cualquiera de estas piezas requiere un ADR nuevo antes de tocar código. Ver [ADR 0001](../../docs/adr/0001-react-native-expo.md).

### IV. El esquema es la fuente de verdad

El esquema Drizzle (`src/db/schema.ts`) define el modelo de datos. La documentación lo describe y remite a él; no lo duplica. El `data-model.md` de cada feature describe solo el delta. Todo cambio de esquema va con su migración versionada.

### V. Núcleo genérico

El núcleo (`space`, `area`, `asset`, `counter`, `task_template`, `task_effect`, `occurrence`, `reading`) no conoce dominios. Los módulos (pagos, alimentación, mantenimiento) crean ocurrencias a través del núcleo; un dominio nuevo no modifica el núcleo.

### VI. Lógica pura y probada (NO NEGOCIABLE)

El motor de recurrencia y el planificador son funciones puras: sin I/O, sin reloj implícito (la fecha actual entra como parámetro). Tienen tests automatizados que cubren cada patrón y modificador, y un PR que los cambie no se mergea sin esos tests en verde.

### VII. Autonomía en runtime

La app no depende de servicios de IA ni de terceros para funcionar. Ninguna funcionalidad requiere una API externa.

### VIII. Los datos son del usuario

Todos los datos se pueden exportar completos en un formato abierto (JSON) e importar de vuelta sin pérdida.

### IX. Accesibilidad

Toda pantalla nueva tiene etiquetas de accesibilidad, respeta el tamaño de texto del sistema y tiene contraste suficiente. Se revisa en el PR de la feature.

### X. Decisiones en ADR

Las decisiones de arquitectura se registran en `docs/adr/`, una por archivo, en formato corto (contexto, decisión, alternativas, consecuencias). Un ADR aceptado no se edita: se reemplaza con otro.

## Restricciones técnicas

- Plataforma principal: iPhone. Android no se bloquea, pero no es criterio de salida de ningún hito.
- Notificaciones locales (expo-notifications); sin push desde servidor mientras no haya sync.
- Sin dependencias nativas propias (sin código en `/ios` ni `/android`); si una feature las necesita, primero un ADR.

## Flujo de trabajo

- Proceso: Spec Kit por feature (`specs/NNN-nombre/` + rama `NNN-nombre` + PR), agrupadas en hitos. Detalle en [docs/process/spec-kit.md](../../docs/process/spec-kit.md).
- Una feature solo entra a `/speckit-specify` si pertenece al hito activo del roadmap.
- Commits semánticos ([Conventional Commits](https://www.conventionalcommits.org/)), cortos, uno por conjunto lógico de archivos.
- Todo cambio entra por PR a `main`, con CI en verde (lint, typecheck, tests) desde que exista CI (M0).
- Si una feature cambia comportamiento global, actualiza `docs/product/` en el mismo PR.

## Gobernanza

Esta constitución prevalece sobre cualquier otra práctica del repo. Enmendarla requiere un ADR que la justifique y un PR que actualice este archivo con `/speckit-constitution`, incluido el Sync Impact Report. Versionado semántico: MAJOR si se elimina o redefine un principio, MINOR si se añade uno o se amplía una sección, PATCH para aclaraciones. `/speckit-plan` verifica el cumplimiento en su "Constitution Check"; toda desviación se justifica en la tabla de complejidad del plan.

**Version**: 1.0.0 | **Ratified**: 2026-12-11 | **Last Amended**: 2026-12-11
