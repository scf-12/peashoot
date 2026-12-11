# Insumo para la constitución

Pasar este contenido a `/speckit-constitution`. Solo invariantes: nada de roadmap, alcance ni fechas. Cambiar un principio requiere un ADR.

## Principios

1. **Local-first y offline**: toda funcionalidad funciona sin conexión. El servidor, cuando exista, solo sincroniza. ([ADR 0002](../adr/0002-local-first-sqlite-drizzle.md))
2. **TypeScript estricto** de punta a punta (`strict: true`, sin `any` implícito).
3. **Stack fijo**: Expo + expo-sqlite + Drizzle. Cambiarlo requiere ADR. ([ADR 0001](../adr/0001-react-native-expo.md))
4. **El esquema Drizzle es la fuente de verdad** del modelo de datos; la documentación lo describe, no lo duplica.
5. **Núcleo genérico**: el núcleo (`space`, `area`, `asset`, `counter`, `task_template`, `task_effect`, `occurrence`, `reading`) no conoce dominios; los módulos crean ocurrencias.
6. **Planificador y motor de recurrencia como funciones puras**, con tests obligatorios antes de mergear.
7. **Sin dependencia de Claude en runtime** ni de servicios de terceros para funcionar.
8. **Los datos son del usuario**: siempre exportables completos.
9. **Accesibilidad** en toda pantalla.
10. **Decisiones en ADR** en `docs/adr/`, formato corto (contexto, decisión, alternativas, consecuencias).
