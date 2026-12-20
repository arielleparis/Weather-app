# Weather-app
# Staff ML Weather Forecasting & C Serving Boundary

A reference project framing a weather application around **Staff Machine Learning Engineer** concerns: probabilistic forecasting (`p10`/`p50`/`p90`), leakage-free rolling-origin backtesting, schema-validated model artifacts, label-joiner evaluation + PSI drift telemetry, and a low-latency C HTTP boundary with TTL caching and stale-if-error fallbacks.

## Architecture

```text
weather-ml-staff/
├── README.md
├── pyproject.toml
├── artifacts/
│   ├── model_meta.json         # Exported feature list, schema metadata, CV metrics
│   └── ml_metrics.prom         # Prometheus textfile emitted by monitor.py
├── data/
│   ├── raw/                    # Immutable Open-Meteo historical parquet + snapshots
│   ├── features_hourly.parquet # Leakage-safe lagged features + horizon target
│   └── logs/predictions.jsonl  # Logged forecasts for label joining
├── src/
│   ├── ml/
│   │   ├── ingest.py           # Open-Meteo archive & forecast snapshot ingestion
│   │   ├── features.py         # Causal lags, rolling stats, cyclical encodings
│   │   ├── train_quantiles.py  # Rolling-origin CV, quantile models, artifact export
│   │   └── monitor.py          # Label joiner, MAE/coverage, PSI drift, .prom export
│   └── c_core/
│       ├── Makefile
│       ├── infer.h
│       ├── infer.c             # Artifact loader, fallback logic, quantile envelope
│       └── server.c            # POSIX HTTP server (/health, /metrics, /api/forecast)
└── web/
    ├── index.html
    ├── style.css
    └── app.js
