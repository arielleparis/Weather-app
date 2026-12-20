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


Key Engineering Decisions
Leakage-free features: features.py shifts observations strictly into the past (shift(lag) and shift(1) before rolling windows) and drops trailing rows lacking the horizon_h target.

Explicit serving boundary: C handles HTTP routing, TTL caching (X-Cache: HIT | MISS | STALE), stale-if-error degradation (--fail-upstream), and /metrics exposition while Python owns training, backtesting, and drift checks.

Fallback safety: If model_meta.json is missing or fails schema checks, infer.c marks used_fallback: true and widens the uncertainty envelope rather than failing silently.

Setup
Python Environment
Bash
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
C Toolchain
Any C11 compiler with POSIX sockets and libm (for example, gcc or clang on Linux/macOS).

End-to-End Workflow
1. Ingest & Build Features
Bash
weather-ingest --lat 30.51 --lon -97.82 --start-date 2024-01-01 --end-date 2026-12-01 --mode both
weather-features --input data/raw/hist_30.51_-97.82_2024-01-01_2026-12-01.parquet --output data/features_hourly.parquet --horizon-h 24
2. Train Quantile Models & Export Artifact
Bash
weather-train
3. Build & Run the C Server
Bash
cd src/c_core && make
./weather_server --port 8080 --manifest ../../artifacts/model_meta.json --prom ../../artifacts/ml_metrics.prom --web ../../web
Open http://127.0.0.1:8080/ to inspect forecasts, cache states, and telemetry.

4. Monitor Drift & Calibration
Bash
weather-monitor \
  --preds data/logs/predictions.jsonl \
  --actuals data/raw/hist_30.51_-97.82_2024-01-01_2026-12-01.parquet \
  --baseline-features data/features_hourly.parquet \
  --current-features data/features_hourly.parquet \
  --prom-out artifacts/ml_metrics.prom
Verification & Failover Drills
Bash
# Cache MISS -> HIT -> STALE failover check
curl -i "[http://127.0.0.1:8080/api/forecast?lat=30.51&lon=-97.82&horizon_h=24](http://127.0.0.1:8080/api/forecast?lat=30.51&lon=-97.82&horizon_h=24)"
curl -i "[http://127.0.0.1:8080/api/forecast?lat=30.51&lon=-97.82&horizon_h=24](http://127.0.0.1:8080/api/forecast?lat=30.51&lon=-97.82&horizon_h=24)"
curl -s "[http://127.0.0.1:8080/metrics](http://127.0.0.1:8080/metrics)" | grep weather_cache_
Limitations & Current Gaps
train_quantiles.py writes artifacts/model_meta.json with features and metrics; add a SHA-256 schema_hash and model_version field (plus serialized tree/ONNX export) for strict artifact pinning.

server.c is a single-threaded accept() loop suitable for local demos and replay harnesses, not high-concurrency production traffic.

