# Documentación técnica

## Informe técnico

El informe técnico completo del proyecto está disponible en PDF.

| Ruta | Contenido |
| --- | --- |
| `entregables/OmniSafety_AI_Documento_APA.pdf` | Informe técnico completo: arquitectura, metodología, resultados y validación |

## Activos visuales

| Ruta | Contenido |
| --- | --- |
| `figuras/fig02_arquitectura_4_capas.png` | Arquitectura de referencia en cuatro capas |
| `figuras/fig04_latencia_tensorrt.png` | Latencia y throughput por configuración de inferencia (TensorRT) |
| `figuras/fig10_dashboard_streamlit.png` | Tablero operativo de monitoreo en Streamlit |
| `figuras/` | Ilustraciones adicionales generadas a 150 ppp |

## Regenerar las ilustraciones

```bash
python tools/generate_figures.py
```

## Notas

- El PDF es el artefacto final y no se regenera desde el repositorio.
- Las figuras de arquitectura y dashboard están versionadas para la portada del repositorio.
- Para generar una versión editable en Word existe la herramienta opcional `tools/build_docx.py`, que requiere el archivo fuente `entregables/OmniSafety_AI_Documento_APA.txt`. Ese `.txt` se conserva en `respaldos/`.