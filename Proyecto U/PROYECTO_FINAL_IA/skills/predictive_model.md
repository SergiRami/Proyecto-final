# Skill: predictive_model

## Responsabilidad

Definir y entrenar el modelo predictivo que soporta la recomendación académica del Degree Planning System.

## Definición del problema

- Problema principal: predicción de la elección de nivel académico (`PREGRADO` vs `POSTGRADO`) a partir de variables socioeconómicas y de perfil del admitido.
- Objetivo: demostrar capacidad de recomendar el tipo de programa más probable para perfiles similares.

## Tareas clave

- Seleccionar variables predictoras limpias del dataset procesado.
- Preparar el problema de clasificación con codificación y partición train/test.
- Entrenar al menos dos modelos:
  - `RandomForestClassifier`
  - `LogisticRegression`
- Calcular métricas relevantes:
  - `accuracy`
  - `f1_score` (macro)
- Comparar resultados y seleccionar modelo final con justificación basada en desempeño.

## Output

- Guardar las métricas del modelo final en:
  - `/outputs/model_metrics.json`

El informe de métricas debe incluir métricas de entrenamiento y la decisión de selección de modelo.
