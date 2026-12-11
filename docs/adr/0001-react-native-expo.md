# 0001 · App móvil con React Native + Expo + TypeScript

- Estado: aceptada
- Fecha: 2026-10-31

## Contexto

Se quiere una app móvil propia, mantenible por una sola persona, que no dependa de Claude para ejecutarse ni modificarse. El iPhone es el dispositivo principal.

## Decisión

React Native con Expo y TypeScript de punta a punta.

## Consecuencias

- Un solo lenguaje para UI, motor de recurrencia y planificador.
- Acceso a expo-sqlite y expo-notifications sin código nativo propio.
- Flutter queda descartado; no se vuelve a evaluar salvo ADR nuevo.
