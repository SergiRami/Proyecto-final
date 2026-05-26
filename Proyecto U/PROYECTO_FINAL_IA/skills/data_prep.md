# Skill: data_prep

## Responsabilidad

Unificar y limpiar los tres archivos de admitidos. Esta skill prepara el dataset que alimentará el análisis y el modelado.

## Tareas clave

- Leer los archivos CSV de `/data/raw/`.
- Normalizar nombres de columnas y contenido textual.
- Detectar y manejar valores nulos.
- Corregir codificaciones y estandarizar campos como `ESTRATO`, `MODALIDAD`, `FACULTAD` y `CIUDAD_RESI`.
- Eliminar duplicados y consolidar registros por `DOCUMENTO`, `PROGRAMA`, `MODALIDAD`, `ESTRATO` y `CIUDAD_RESI`.

## Feature engineering

- Codificar variables categóricas relevantes para aprendizaje automático.
- Crear variables derivadas como:
  - `PROGRAMA_NIVEL` a partir de `MODALIDAD`.
  - `RUTA_RESIDENCIA` combinando `DEPA_RESI` y `CIUDAD_RESI`.
  - `TIPO_PROGRAMA` para agrupar niveles de ingreso (`PREGRADO` / `POSTGRADO`).

## Output

Guardar el dataset consolidado en:

- `/data/processed/admitidos_consolidado.csv`

Este archivo será la entrada principal para las siguientes skills.
