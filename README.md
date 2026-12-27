# OmniSafety AI

### Plataforma Industrial Multimodal para Inspección Visual, Mantenimiento Predictivo y Asistencia Operativa

**Industrial Multimodal Platform for Visual Inspection, Predictive Maintenance & Operator Assistance**

[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.38-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![YOLOv11](https://img.shields.io/badge/Vision-YOLOv11--L-1F3B73)](https://docs.ultralytics.com/)
[![RAG](https://img.shields.io/badge/RAG-Hybrid%20BM25%20%2B%20Dense-2E86AB)](#arquitectura-del-sistema-4-capas)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](#licencia)

---

## Resumen ejecutivo · Executive Summary

**ES —** OmniSafety AI convierte datos heterogéneos del piso industrial —video de cámaras, telemetría IIoT y documentación técnica— en decisiones operativas auditables y en tiempo real. La plataforma reduce las pérdidas por fallas no planificadas, detecta defectos de calidad en línea y supervisa el cumplimiento de Equipo de Protección Personal (EPP) en plantas de manufactura y almacenes, con modelos optimizados para despliegue Edge/GPU.

**EN —** OmniSafety AI turns heterogeneous plant-floor data —camera feeds, IIoT telemetry and technical documentation— into auditable, real-time operational decisions. It reduces unplanned-downtime losses, catches quality defects in-line and monitors Personal Protective Equipment (PPE) compliance across factories and warehouses, with models optimized for Edge/GPU deployment.

---

## Impacto de negocio · Business Impact

| Desafío industrial | Capacidad OmniSafety AI | Resultado de negocio |
| --- | --- | --- |
| **Fallas no planificadas** que detienen la línea y elevan el costo de mantenimiento correctivo | Mantenimiento predictivo con ensemble `XGBoost-LSTM` sobre telemetría IIoT (vibración, temperatura, presión, corriente) y umbral de alerta configurable | `ROC-AUC = 0.941` y **-16.7 % en falsos negativos**; priorización de intervenciones antes de la falla |
| **Defectos de calidad** detectados tarde, con retrabajo, merma y reclamos | Inspección visual automática con `YOLOv11-L` sobre seis clases de defecto superficial (grieta, abolladura, rayadura, corrosión, mancha y poro) | `mAP@0.5 = 0.837`; inferencia en línea de **12.4 ms (80.6 FPS)** con `ONNX` + `TensorRT INT8` |
| **Riesgos de seguridad y EPP** difíciles de auditar en tiempo real | Monitoreo de EPP con lógica de alerta de tres condiciones para reducir falsos positivos por detecciones aisladas | **87.3 %** de cumplimiento promedio en turno, con registro de eventos trazable |
| **Conocimiento técnico disperso** en manuales, normas e historial de mantenimiento | Asistente `RAG` híbrido (embeddings densos + `BM25` con fusión por rangos recíprocos) sobre `ChromaDB` | `Recall@10 = 0.940`, **+13.3 %** frente a búsqueda densa pura, con respuestas fundamentadas en fuentes |
| **Decisiones de IA no auditables** para operación y mantenimiento | Explicabilidad con `SHAP / TreeSHAP` por variable y por decisión | **Fidelidad local de 0.940** y trazabilidad completa de cada predicción |
| **Servicios frágiles** bajo picos de demanda de planta | API REST en `FastAPI` con verificación de estado y detección automática de GPU | **150 req/s sostenidos** con tasa de error **< 0.12 %** |

---

## Arquitectura del sistema (4 capas)

OmniSafety AI se organiza en cuatro capas desacopladas cuyo flujo va desde la captura en piso hasta la decisión en el tablero operativo.

```mermaid
flowchart TB
    subgraph Presentacion["4 · Presentación"]
        DASH["Dashboard Streamlit"]
        API["API REST FastAPI"]
    end

    subgraph IA["3 · Inteligencia Artificial"]
        VIS["Visión · YOLOv11-L"]
        TS["Series temporales · XGBoost-LSTM"]
        RAG["RAG híbrido · BM25 + vectores"]
        XAI["Explicabilidad · SHAP / TreeSHAP"]
    end

    subgraph Datos["2 · Datos"]
        SQL[("SQL / NoSQL")]
        VEC[("ChromaDB")]
        OBJ[("S3 / Object Storage")]
    end

    subgraph Ingesta["1 · Ingesta"]
        CAM["Cámaras industriales 640×640"]
        IIOT["Sensores IIoT"]
        DOC["Manuales y documentos técnicos"]
    end

    CAM --> VIS
    IIOT --> TS
    DOC --> RAG
    VIS --> XAI
    TS --> XAI
    VIS --> SQL
    TS --> SQL
    RAG --> VEC
    VIS --> OBJ
    TS --> OBJ
    SQL --> API
    VEC --> API
    OBJ --> API
    API --> DASH
```

![Arquitectura de referencia de OmniSafety AI en cuatro capas](docs/figuras/fig02_arquitectura_4_capas.png)

*Figura: arquitectura de referencia en cuatro capas, desde la ingesta hasta la capa de presentación.*

| Capa | Componentes | Responsabilidad |
| --- | --- | --- |
| **1 · Ingesta** | Cámaras industriales `640×640`, sensores IIoT, manuales y documentación técnica | Captura y normalización de datos heterogéneos del piso de producción y almacén |
| **2 · Datos** | SQL/NoSQL para telemetría, `ChromaDB` para vectores, `S3` para modelos y objetos | Persistencia, versionado, búsqueda vectorial y trazabilidad de datos y artefactos |
| **3 · Inteligencia Artificial** | `YOLOv11-L`, `XGBoost-LSTM`, `RAG` híbrido con `BM25`, explicabilidad `SHAP / TreeSHAP` | Inferencia multimodal, recuperación documental con fuentes y explicaciones auditables |
| **4 · Presentación** | `FastAPI` + `Streamlit` | Exposición de servicios REST, tablero operativo de cinco pestañas, alertas y monitoreo |

---

## Métricas clave y optimización Edge/GPU

### Resultados validados

| Módulo | Modelo / técnica | Métrica | Resultado validado | Impacto operativo |
| --- | --- | --- | --- | --- |
| Inspección visual | `YOLOv11-L` | `mAP@0.5` | **0.837** | Detección de seis clases de defecto superficial en línea |
| Mantenimiento predictivo | Ensemble `XGBoost-LSTM` | `ROC-AUC` | **0.941** | **-16.7 %** en falsos negativos frente a la línea base |
| Recuperación documental | `RAG` híbrido (denso + `BM25`) | `Recall@10` | **0.940** | **+13.3 %** frente a búsqueda densa pura |
| Explicabilidad | `TreeSHAP` | Fidelidad local | **0.940** | Atribuciones por variable y decisiones auditables |
| Rendimiento de API | `FastAPI` | Throughput / error | **150 req/s** · error **< 0.12 %** | Servicio estable bajo carga sostenida |
| Optimización Edge/GPU | `ONNX` + `TensorRT INT8` | Latencia / FPS | **12.4 ms** · **80.6 FPS** | **-84.2 %** de latencia (base `78.3 ms`) |

### Optimización Edge/GPU

| Configuración | Latencia (ms) | Throughput (FPS) | Aceleración |
| --- | ---: | ---: | ---: |
| PyTorch FP32 | 78.3 | 12.8 | 1.0 × |
| ONNX FP32 | 52.1 | 19.2 | 1.5 × |
| ONNX FP16 | 31.4 | 31.8 | 2.5 × |
| TensorRT FP16 | 18.7 | 53.5 | 4.2 × |
| **TensorRT INT8** | **12.4** | **80.6** | **6.3 ×** |

La compilación a `ONNX` y la cuantización `TensorRT INT8` reducen la latencia de inferencia en **-84.2 %**, habilitando inspección visual en línea a 80.6 FPS en equipos Edge/GPU. El sistema opera íntegramente en CPU y aprovecha CUDA automáticamente cuando está disponible.

---

## Vista operativa · Streamlit Dashboard

![Tablero de monitoreo de OmniSafety AI en Streamlit](docs/figuras/fig10_dashboard_streamlit.png)

*Figura: prototipo del tablero operativo con indicadores clave, series temporales y registro de eventos.*

El tablero se organiza en cinco pestañas: **Dashboard general**, **Visión industrial**, **Mantenimiento predictivo**, **Asistente RAG** y **Métricas del sistema**. El intervalo de actualización es configurable entre 1 y 10 segundos.

---

## Despliegue rápido · Quickstart

**Requisitos:** Python 3.11+, 8 GB de RAM. Docker y Docker Compose son opcionales. Una GPU NVIDIA con CUDA acelera la inferencia, pero no es obligatoria.

### Opción A · Local

```bash
git clone https://github.com/pitsburg8280-cmyk/Proyecto_OmniSafety_AI.git
cd Proyecto_OmniSafety_AI

python -m venv .venv
.venv\Scripts\activate          # Windows
# source .venv/bin/activate     # Linux / macOS

pip install -r requirements.txt

# Terminal 1 — API REST
uvicorn src.api.main:app --host 0.0.0.0 --port 8000

# Terminal 2 — Dashboard Streamlit
streamlit run src/dashboard/app.py --server.port 8501
```

### Opción B · Docker Compose

```bash
docker compose up --build
```

### Servicios y verificación

| Servicio | URL |
| --- | --- |
| API REST | http://localhost:8000 |
| Documentación interactiva | http://localhost:8000/docs |
| Verificación de estado | http://localhost:8000/health |
| Dashboard | http://localhost:8501 |

```bash
curl http://localhost:8000/health
# {"status":"ok","gpu_available":false,"device":"cpu"}
```

### Endpoints principales

| Método | Endpoint | Descripción |
| --- | --- | --- |
| GET | `/health` | Estado del servicio y disponibilidad de GPU |
| POST | `/vision/defects/detect` | Detección de defectos superficiales |
| POST | `/maintenance/predict` | Predicción del riesgo de falla |
| POST | `/rag/query` | Consulta a la documentación técnica |

---

## Documentación técnica

El informe técnico completo —arquitectura, metodología, resultados y validación— está disponible en [`docs/entregables/`](docs/entregables/):

- [**Informe técnico completo — OmniSafety AI (PDF)**](docs/entregables/OmniSafety_AI_Documento_APA.pdf)
- [Guía de documentación y figuras](docs/README.md)

---

## Licencia

Distribuido bajo la licencia MIT. Consulta [`LICENSE`](LICENSE) para más detalles.