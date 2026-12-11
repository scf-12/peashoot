# Medición de tiempo

La app mide cuánto toma cada quehacer en vez de pedir que se estime. Recordatorios no tiene nada parecido, y es la base del plan del día por capacidad. Parte de M1.

- **Captura**: botones Iniciar y Terminar en cada ocurrencia, guardados en `occurrence.started_at` y `completed_at`. Si solo se marca Terminar, se guarda sin duración y no cuenta para la estimación.
- **Estimación**: `task_template.effort_min` es calculado: mediana de las últimas 5 duraciones, para que un día raro no la distorsione.
- **Plan**: el usuario indica cuántos minutos tiene hoy y la vista "Hoy" muestra lo más urgente que cabe.
- **Analítica** (M5): minutos por semana por dominio y por zona, y cuánto ahorran el robot y los batch.
