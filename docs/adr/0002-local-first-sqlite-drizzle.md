# 0002 · Datos local-first con expo-sqlite + Drizzle

- Estado: aceptada
- Fecha: 2026-10-31

## Contexto

La app debe funcionar sin conexión y sin un servidor de terceros. El benchmark mostró el riesgo de depender de apps que se descontinúan (OurHome).

## Decisión

SQLite en el dispositivo con expo-sqlite y Drizzle ORM. El esquema Drizzle (`src/db/schema.ts`) es la fuente de verdad del modelo de datos desde M0.

## Alternativas

- WatermelonDB: descartada como opción principal; queda como alternativa.

## Consecuencias

- Migraciones versionadas con Drizzle.
- El `data-model.md` de cada feature describe solo el delta y referencia el esquema.
- Exportar e importar JSON (M1) protege los datos hasta tener sync.
