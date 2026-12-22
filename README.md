# Madad | Modern Data Engineering Pipeline

**Prepared by: Ammar Yasser Al Haider**

Madad is a modern data engineering project that implements a Mini-Lakehouse pipeline for processing order fulfillment and shipment events using Apache Spark and Delta Lake.

The project follows the Medallion Architecture, transforming incoming JSON Lines records through three data layers:

**Raw Data → Bronze → Silver → Gold**

It focuses on data traceability, validation, event deduplication, quarantine management, point-in-time processing, and batch-to-streaming reconciliation.

## 1. Business Problem

Order fulfillment systems receive shipment events from multiple warehouses. However, incoming records may contain missing or invalid values, duplicate arrivals, conflicting event identifiers, or events that arrive after the decision time.

Processing these records without proper validation can result in inaccurate shipment statuses and unreliable analytical outputs.

Madad addresses these challenges by implementing a data pipeline that:

- Preserves every incoming record for traceability.
- Validates incoming events and isolates invalid records.
- Identifies exact replays and conflicting event identifiers.
- Prevents late-arriving information from affecting historical snapshots.
- Protects published Gold data against logically inconsistent shipment sequences.

## 2. Project Objectives

The main objectives are to:

- Implement batch and streaming data ingestion.
- Establish Bronze, Silver, and Gold Delta Lake layers.
- Enforce data contracts and business validation rules.
- Maintain Quarantine and Replay Audit datasets.
- Generate point-in-time shipment features using a strict 09:00 UTC cutoff.
- Validate historical consistency through Delta Lake versioning and targeted backfills.
- Reconcile independent batch and streaming processing results.

## 3. Project Architecture

The pipeline follows a Medallion Architecture with two additional traceability paths.

| Component | Purpose |
|---|---|
| Bronze | Stores every incoming record while preserving the original JSON payload and source file metadata. |
| Silver | Stores validated and unique events, maintaining one accepted record per event identifier. |
| Gold | Contains order-level shipment snapshots generated at defined decision times. |
| Quarantine | Stores invalid and conflicting records with explicit rejection reasons. |
| Replay Audit | Records exact repeated arrivals without creating duplicate Silver events. |

### Point-in-Time Processing

Gold snapshots apply a strict 09:00 UTC cutoff.

An event is eligible for inclusion only when both its event timestamp and arrival timestamp are strictly earlier than the snapshot cutoff.

This prevents information that arrived after the decision time from influencing historical snapshots.

## 4. Technology Stack

- **Python** – Pipeline implementation and validation logic.
- **Apache Spark / PySpark** – Data processing and Structured Streaming.
- **Delta Lake** – Transactional storage, table versioning, and historical recovery.
- **JSON Lines** – Source data format.
- **Google Colab (CPU)** – Development and execution environment.

## 5. Implementation

The project was implemented incrementally over three days within a single Jupyter Notebook.

### Day 1 – Batch Ingestion and Bronze Layer

- Defined the source event structure and generated synthetic shipment event data.
- Implemented initial batch ingestion using Apache Spark.
- Preserved original JSON payloads and source file information.
- Implemented and compared ETL and ELT processing approaches.
- Validated source-to-Bronze record consistency.

### Day 2 – Data Validation, Event Processing and Gold Layer

- Implemented data contracts and event classification.
- Separated accepted events, quarantined records, and exact replays.
- Persisted validated events in Silver.
- Generated point-in-time Gold shipment features.
- Implemented business validation to reject inconsistent shipment sequences.
- Verified failed publishing behavior and targeted historical backfills.

### Day 3 – Streaming and Batch Reconciliation

- Implemented Spark Structured Streaming using a local JSON Lines file source.
- Configured persistent checkpointing to prevent duplicate ingestion.
- Validated independent batch processing against streaming-derived results.
- Verified single-order and bulk feature consistency.
- Generated a final data quality report.

## 6. Validation Results

The final execution produced the following results:

| Metric | Result |
|---|---:|
| Total Bronze arrivals | 17 |
| Unique valid Silver events | 12 |
| Quarantined records | 3 |
| Exact replays | 2 |
| Gold snapshot rows | 5 |
| New arrivals on checkpoint reread | 0 |
| Batch and Streaming reconciliation | PASS |
| Bulk and Single-order consistency | PASS |

### Technical Self-Check

The final automated technical self-check passed all covered validation criteria:

**65 / 65 automatically verified technical points.**

All automated checks covering Day 1, Day 2, and the assessed Day 3 components passed.

Additional trainer-reviewed evidence covers:

- Checkpoint idempotency and zero new arrivals on reread.
- Reproducibility from a fresh Colab runtime.
- Correct handling of exact replay A16.
- Correct treatment of late-arriving event E15.

## 7. Repository Structure

```text
Madad/
├── README.md
└── notebooks/
    └── Ammar-Al-Haider_SDAIA_Madad_Modern-Data-Engineering.ipynb
```

## 8. How to Run

1. Open the project notebook in Google Colab.
2. Select a CPU runtime.
3. Execute the notebook sequentially, starting from the Setup section.
4. Allow the notebook to install the required dependencies and initialize Spark and Delta Lake.
5. Run all three implementation stages.
6. Execute the final technical self-check to verify the pipeline.

The notebook generates synthetic input data and processes it locally. No external dataset, GPU, Docker environment, or API credentials are required.

## 9. Scope and Limitations

- The project uses synthetic workshop data rather than real operational shipment records.
- Streaming ingestion uses a local file source and bounded micro-batches.
- The implementation is a training-oriented Mini-Lakehouse, not a production deployment.
- Performance measurements are limited to the execution environment and do not establish production scalability or real-time service-level guarantees.
- No machine learning model or user interface is trained or deployed as part of this project.

## 10. Training Reference and Acknowledgment

This project was developed as part of the Modern Data Engineering Workshop, guided by the SDAIA Academy AE-306 teaching reference.

**SDAIA Academy GitHub:** https://github.com/SDAIAAcademy

---

**Author:** Ammar Yasser Al Haider

**Project:** Madad – Modern Data Engineering Pipeline
