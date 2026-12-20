# Backend AI Model Integration & Retraining Pipeline Specification

> **Issue:** `#48` — Documentation and architectural specifications for backend model integration and retraining pipelines.

## 1. Current Component Map

| Layer | File | Key Symbols | Responsibility |
| :--- | :--- | :--- | :--- |
| Model Abstraction | `services/volatility_model.py` | `BaseVolatilityModel`, `VolatilityGRUModel`, `VolatilityLSTMModel`, `VolatilityModelWrapper` | Volatility inference and model selection behind a unified wrapper |
| Live Risk Engine | `services/live_risk.py` | `select_rate_series`, `sample_interval_seconds`, `realized_volatility`, `scale_to_horizon`, `volatility_score`, `compute_live_risk`, `InsufficientRateHistory` | Computes realized volatility and scaled horizon risk scores from FX rate history |
| Drift Detection | `services/drift_detection.py` | `compute_rolling_mae`, `compute_rolling_rmse`, `ADWINDetector`, `PageHinkleyDetector`, `DriftMonitor`, `DriftReport` | Tracks forecast error degradation and signals statistical concept drift |
| Ingestion | `services/forex_ingester.py`, `services/sentiment_ingester.py` | — | Feeds raw FX and sentiment series into backend storage |
| Serving API | `api/risk.py` | `GET /current` (`get_current_risk`), `GET /history` (`get_risk_history`), `CurrentRiskResponse`, `PredictionPoint`, `_risk_level` | Exposes current risk scores and prediction history to clients and keeper services |
| Execution | `services/keeper_bot.py`, `services/keeper_metrics.py`, `api/keeper.py` | — | Consumes risk outputs and emits operational telemetry |

## 2. Inference Pipeline Flow

```text
forex_ingester / sentiment_ingester
          │
          ▼
   Rate History Storage (db/)
          │
          ├──► services/live_risk.py :: compute_live_risk()
          │       └─ validates history (raises InsufficientRateHistory when sparse)
          │       └─ realized_volatility() -> scale_to_horizon() -> volatility_score()
          │
          └──► services/volatility_model.py :: VolatilityModelWrapper
                  └─ delegates to VolatilityGRUModel or VolatilityLSTMModel
          │
          ▼
   api/risk.py :: get_current_risk() / get_risk_history()
          └─ maps numeric score via _risk_level() into CurrentRiskResponse
```

## 3. Model Wrapper Contract

All model implementations integrated into `VolatilityModelWrapper` must satisfy `BaseVolatilityModel`:

1. **Deterministic Input/Output Shape:** Accept cleaned time-series windows derived from `select_rate_series` and return bounded numeric volatility estimates compatible with `PredictionPoint`.
2. **Safe Fallback:** When historical data is below `MIN_DATA_POINTS`, surface `InsufficientRateHistory` cleanly rather than emitting NaN or uncalibrated predictions.
3. **Version Traceability:** Model artifacts promoted through retraining must record training window boundaries, architecture (`GRU` or `LSTM`), validation MAE/RMSE, and checksum before replacing the active model.

## 4. Drift-Triggered Retraining Pipeline Specification

1. **Online Error Capture:** Pair issued `PredictionPoint` forecasts with realized outcomes computed by `realized_volatility`.
2. **Rolling Metrics & Change Detection:** Feed residuals into `DriftMonitor` combining:
   - `compute_rolling_mae` and `compute_rolling_rmse` for baseline magnitude tracking.
   - `ADWINDetector` for adaptive window distribution shifts.
   - `PageHinkleyDetector` for sequential mean-shift detection.
3. **Retraining Trigger:** When `DriftReport` flags sustained drift across the configured monitoring window, enqueue an offline retraining job on the latest verified FX + sentiment dataset.
4. **Offline Evaluation Gate (Promotion Criteria):**
   - Candidate model (`VolatilityGRUModel` or `VolatilityLSTMModel`) must outperform or match the incumbent on out-of-sample MAE and RMSE.
   - Backtest verification via `services/backtest_engine.py` / `api/backtest.py` must complete with no regressions.
   - Dry-run API schema check against `CurrentRiskResponse` and `PredictionPoint`.
5. **Shadow Rollout & Rollback:**
   - Run candidate predictions alongside the incumbent while logging divergence metrics via `api/metrics.py` and `api/monitoring.py`.
   - Retain the previous verified model artifact for immediate rollback if post-promotion error spikes or `DriftReport` re-triggers.

## 5. Observability & Operational Controls

- **Health:** `api/health.py` reports service readiness independently of retraining jobs.
- **Metrics & Alerts:** Export rolling MAE/RMSE, drift alert events, and inference latency to Prometheus/Grafana configurations under `grafana/` and `alerting/`.
- **Failure Handling:** Keep retraining isolated from the serving path so a failed training run never interrupts `GET /current` or `GET /history`.
