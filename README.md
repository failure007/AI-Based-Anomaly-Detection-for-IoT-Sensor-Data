# AI-Based Anomaly Detection for IoT Sensor Data

A reproducible academic prototype that compares an Isolation Forest machine learning model with a statistical threshold baseline for simulated temperature and humidity sensor readings.

**Academic context:** Southwest Baptist University (SBU Worldwide Campus) · Ph.D. in Technology – Artificial Intelligence · Big Data Analytics for IoT · Project Management and Teamwork (Module 5).

**Status:** Working offline prototype; synthetic-data experiment, not a production system or completed team research project. The accompanying three-week project plan describes proposed collaborative roles and activities.

## Objective

Develop and evaluate an AI anomaly detection prototype for IoT readings. Compare precision, recall, false alarm rate and F1 on an untouched chronological test set. The design also connects sensor analytics with API engineering through a proposed data-ingestion interface.

## Results from the included run

Seed 42; 6,000 readings from four simulated sensors; 3,600 training, 1,200 validation and 1,200 test records. The test set contains 94 injected anomalies. Both models train on known-normal training examples, choose thresholds on validation data only, and are evaluated on the held-out test split.

| Model | Precision | Recall | False alarm rate | F1 | TP / FP / FN / TN |
|---|---:|---:|---:|---:|---|
| Statistical threshold | 94.12% | 68.09% | 0.36% | 79.01% | 64 / 4 / 30 / 1102 |
| Isolation Forest | 86.42% | 74.47% | 0.99% | 80.00% | 70 / 11 / 24 / 1095 |

Isolation Forest detects six more anomalies but creates seven additional false alarms compared with the baseline. This is a trade-off, not evidence that AI always outperforms simpler methods. The 5% false alarm target is a validation design choice, not a guarantee for future data.

![Held-out model comparison](results/model_comparison.png)

![Synthetic sensor test readings](results/sensor_scatter.png)

## Architecture

```mermaid
flowchart LR
    A[Simulated IoT sensors] --> B[Validate and prepare readings]
    B --> C[Chronological split]
    C --> D[Fit on normal training data]
    D --> E[Threshold baseline and Isolation Forest]
    C --> F[Validation data]
    E --> G[Threshold selection]
    F --> G
    G --> H[Held-out test evaluation]
    C --> H
    H --> I[CSV reports and plots]
```

A proposed API interface is described in [API ingestion design](docs/api_ingestion_design.md). This is a design only; no live API or physical sensors are required.

## Quick start

Use Python 3.11–3.13 (the included results were generated with Python 3.13.5). From the repository root:

**Windows PowerShell**

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e ".[dev]"
.\.venv\Scripts\python.exe -m iot_anomaly.pipeline
.\.venv\Scripts\python.exe -m pytest -q
```

If Python 3.13 is unavailable, use `py -3.12` or `py -3.11` instead.

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e ".[dev]"
python -m iot_anomaly.pipeline
python -m pytest -q
```

The pipeline regenerates `data/sensor_data.csv` and `results/` in the current directory. To run a different experiment without replacing the included results:

```bash
python -m iot_anomaly.pipeline --seed 123 --output experiments/seed123
```

Open `notebooks/anomaly_detection.ipynb` in JupyterLab (`python -m jupyterlab`) or VS Code using the project environment. The notebook includes the model comparison and actual outputs. On Windows, use the virtual environment's Python path if not activated.

## Repository structure

```text
.
├── README.md
├── pyproject.toml
├── requirements.txt
├── data/                     # Generated CSV and dictionary
├── src/iot_anomaly/          # Generation, validation, training and evaluation
├── notebooks/               # Executed educational notebook
├── results/                 # Metrics, predictions, tuning audit and plots
├── tests/                   # Automated unit and end-to-end tests
├── docs/                    # Project plan, leadership, API design, interpretation
└── .github/workflows/        # GitHub Actions test configuration
```

## Academic and ethical considerations

- No company data, personal information, production credentials or real patient data are used.
- Anomaly labels come from the synthetic generator, not from human experts; training on known-normal data is an experimental assumption.
- Chronological splits prevent the same timestamp from appearing in multiple partitions. The test set is not used in threshold selection.
- False positives can cause unnecessary intervention, while missed anomalies can leave real problems unnoticed. See [limitations](docs/evaluation.md).
- The proposed team plan emphasizes collaboration, listening, service, respectful feedback and transparent reporting, inspired by Ecclesiastes 4:9–10.
- AI assistance was used to prepare this starter implementation and documentation. Review, run, understand and adapt it before presenting it as coursework; follow institutional policies on AI assistance and attribution.

## Technical references

- Liu, F. T., Ting, K. M., & Zhou, Z.-H. (2008). Isolation Forest. *2008 Eighth IEEE International Conference on Data Mining*, 413–422. https://doi.org/10.1109/ICDM.2008.17
- scikit-learn IsolationForest: https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.IsolationForest.html
- scikit-learn outlier detection overview: https://scikit-learn.org/stable/modules/outlier_detection.html

No third-party GitHub project was copied. No license has been selected for this academic repository; the repository owner can choose one if they intend to permit redistribution.
