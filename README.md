# PathoScope: Distributed Edge-Telemetry Pipeline for Real-Time Antibiogram Forecasting

> **Real-Time Antibiogram Forecasting Without Compromising Patient Privacy**

## Overview
Hospitals rely on cumulative antibiograms to guide urgent empirical antibiotic prescriptions before laboratory culture results return (48–72 hours). Currently, antibiograms are compiled statically once a year, while strict patient privacy laws prevent hospitals from pooling raw Electronic Health Records (EHR) into a central cloud.

**PathoScope** solves both challenges through a privacy-preserving, edge-to-cloud telemetry pipeline:
- **Local Edge Processing:** Each hospital node processes raw microbiology logs locally and strips all patient identifiers before transmission.
- **Clinical Accuracy (CLSI M39):** Enforces first-isolate deduplication, minimum sample threshold flagging ($n \ge 30$), strict `%S` calculation, and ward-level stratification (`ICU`, `ER`, `Inpatient`).
- **Real-Time Telemetry & Forecasting:** Streams lightweight anonymised JSON summaries over WebSockets to a central FastAPI server for live threshold alerts ($>40\%$ resistance) and 3-month resistance forecasting.

---

## Core Computer Science Mapping
| Domain | Implementation in PathoScope |
| :--- | :--- |
| **Object-Oriented Programming (OOP)** | Extensible parser hierarchy (`AbstractLabParser` $\rightarrow$ `CSVLabParser`) using the Strategy pattern. |
| **Operating Systems (OS)** | Concurrent batch ingestion using `concurrent.futures.ThreadPoolExecutor` to prevent single-thread I/O bottlenecks. |
| **Computer Networks** | Full-duplex WebSocket client-server telemetry streaming using compact JSON payloads. |
| **Data Analytics & ML** | Multi-hospital temporal aggregation with Pandas/SQLite and 3-month regression forecasting via Scikit-Learn. |

---

## Repository Structure
```text
pathoscope-amr-engine/
├── hospital-node/     # Edge node: ARMD data prep, OOP parser, CLSI M39 logic, multithreading & WebSocket client
├── central-server/    # Cloud brain: FastAPI WebSocket receiver, SQLite storage, ML forecasting & Streamlit UI
└── README.md
