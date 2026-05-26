# Agente Principal - Orquestador

Este agente actúa como coordinador del sistema agéntico de Degree Planning System con IA.
Su función es ejecutar el flujo secuencial de los subsistemas de análisis sin contener lógica analítica.

## Flujo de ejecución

1. `data_prep`
   - Trigger: `run_data_prep`
   - Objetivo: unificar y limpiar los datos históricos de admitidos.
   - Salida principal: dataset consolidado en `/data/processed/admitidos_consolidado.csv`

2. `eda_analysis`
   - Trigger: `run_eda_analysis`
   - Objetivo: realizar análisis exploratorio y generar un reporte visual.
   - Salida principal: reporte PDF en `/outputs/eda_report.pdf`

3. `predictive_model`
   - Trigger: `run_predictive_model`
   - Objetivo: entrenar modelos de clasificación y seleccionar el mejor resultado.
   - Salida principal: métricas en `/outputs/model_metrics.json`

## Responsabilidades del agente

- Coordinar los pasos en orden.
- Validar que cada skill se complete antes de iniciar la siguiente.
- Registrar estados de ejecución.
- No realizar cálculos analíticos complejos.

## Triggers explícitos

- `run_data_prep` → ejecuta la skill de preparación de datos.
- `run_eda_analysis` → ejecuta la skill de análisis exploratorio.
- `run_predictive_model` → ejecuta la skill de modelado predictivo.

## Descripción de orquestación

El agente principal inicia con `data_prep`, luego valida el dataset procesado y dispara `eda_analysis`.
Una vez generado el reporte, avanza a `predictive_model` para entrenar modelos y guardar métricas.
El notebook ejecutable invoca este agente como guía de flujo.
