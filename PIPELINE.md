# Dataset pipeline

The numbered modules describe the order of execution:

```text
pipeline_01_ingesta
  → pipeline_02_procesamiento
  → pipeline_03_anotacion
  → pipeline_04_validacion
  → pipeline_05_exportacion
  → pipeline_06_analisis
  → pipeline_07_herramientas
```

`main.py pipeline SESSION_ID` is the canonical sequential runner for the
technical stages:

1. normalize audio and video;
2. extract frames;
3. extract baseline features.

Human annotation, validation, export and analysis remain explicit commands.
The original `scripts/` and `tools/` paths are compatibility wrappers.
