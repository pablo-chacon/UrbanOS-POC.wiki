
## Load Test Results

A Locust test was executed with ~150 concurrent clients hitting the routing API.  
All requests completed successfully with **0.00% failures** across **73,518 requests**.

| Endpoint | # Requests | Failures | Avg (ms) | Median (ms) | P95 (ms) | P99 (ms) | Max (ms) | Req/s |
|----------|------------|----------|----------|-------------|----------|----------|----------|-------|
| GET `/api/astar_routes` | 18,381 | 0 (0.00%) | 9 | 9 | 21 | 33 | 121 | 12.25 |
| GET `/api/mapf_routes` | 18,380 | 0 (0.00%) | 5 | 5 | 14 | 24 | 94 | 12.25 |
| GET `/api/view_eta_accuracy_seconds` | 18,378 | 0 (0.00%) | 5 | 4 | 14 | 24 | 65 | 12.25 |
| GET `/api/view_routes_astar_mapf_latest` | 18,379 | 0 (0.00%) | 9 | 8 | 20 | 30 | 100 | 12.25 |
| **Aggregated** | **73,518** | **0 (0.00%)** | **7** | **6** | **18** | **29** | **121** | **49.01** |

**Interpretation:**  
Median latencies are **4–9 ms**, 95th percentile ≤ **21 ms**, and even the worst observed values are ~120 ms.  
Given the 40–90 second boarding window in public transit, this is **tight enough to qualify as true real-time routing**.

---

## AI Approach in Urban Flow

| Dimension | **UrbanOS (Sovereign, Self-Healing AI)** | **Google Maps / Uber / Apple** | **OpenAI / Big LLM AI** |
|-----------|------------------------------------------|--------------------------------|--------------------------|
| **Core Approach** | Deterministic routing (A*, MAPF, LBRP) + lightweight ML (LSTM) in self-healing loops | Centralized trip planning + ad-driven personalization | Massive foundation models predicting text/images |
| **Latency** | **5–20 ms (Locust test P95)** → true real-time | Seconds (API calls, server aggregation) | 100 ms – 10s depending on model |
| **Scope** | Each client_id/session_id fully independent → sovereignty by design | Centralized accounts, shared data pools | Shared models trained on web-scale data |
| **Adaptation** | 26h–28d continuous loop; automatically updates ETA accuracy, POIs, patterns, hotspots | Periodic updates (map refreshes, traffic feeds) | Fine-tuning / retraining cycles costing millions |
| **Data Source** | Raw IoT streams (MQTT), GTFS / GTFS-RT feeds | Aggregated smartphone telemetry, fleet data, ads ecosystem | General internet content, curated corpora |
| **Compute Need** | Runs on commodity CPUs in Docker/EKS, no GPUs | Cloud clusters, GPUs for prediction and map rendering | GPU/TPU superclusters, massive energy cost |
| **Transparency** | Outputs = SQL views (e.g. `view_eta_accuracy_seconds`) → explainable | Proprietary black boxes, limited visibility | Black-box predictions, limited interpretability |
| **Resilience** | One client’s failure never breaks another; append-only DB + late data support | Centralized → regional outages possible | Centralized model → single point of failure |
| **Optimization Goal** | Boarding window hit (40–90s), flow stability, minimal stress | Fastest trip, maximize engagement/revenue | Next token prediction (general intelligence) |
| **Ethics & Privacy** | No personal IDs stored; client sovereignty; ethical use policy against surveillance | Ad ecosystem incentivizes profiling; surveillance risk | Dependent on training data; not scoped for urban ethics |

---
