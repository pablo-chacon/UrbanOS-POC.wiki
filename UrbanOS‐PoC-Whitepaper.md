# UrbanOS-PoC Whitepaper

---

## Abstract

UrbanOS-PoC is a **Proof of Concept** of the Sovereign, Self-Healing AI Architecture. It demonstrates how cities can achieve privacy-respecting, real-time transit optimization without centralized control, vendor lock-in, or surveillance. UrbanOS-PoC enables modular, containerized AI for urban flow using MQTT, PostgreSQL/PostGIS, and GTFS-compatible data.

---

## 1. Introduction

Urban mobility systems today suffer from inefficiency, over-engineering, and planning based on assumptions instead of behavior. UrbanOS-PoC shows what becomes possible when city optimization is built on behavioral signals and constrained, stateless AI that never requires manual input.

This release is not GDPR-aligned by default — the responsibility for data protection lies entirely with the deployer. UrbanOS-PoC collects no identifying information by design, and does not require knowing who a person is to perform advanced transit optimization.

A fully production-ready version of UrbanOS is in the making.

---

## 2. Philosophy of Sovereign, Self-Healing AI

_(Full philosophy section as previously authored is inserted here.)_

---

## 3. System Architecture (UrbanOS-PoC)

UrbanOS-PoC is structured as an event-driven, privacy-aware AI system composed of microservices. Each component is containerized and runs asynchronously. Modules interact only through a shared PostgreSQL database.

### Core Modules

- **MQTT Broker** – Encrypted real-time data ingest
- **Subscriber** – Only module allowed to store client data
- **Geodata Processor** – Migrates 26h window of session data to trajectories
- **Routing Stack** – A*, MAPF, LBRP compute real-time paths based on learned behavior
- **Prediction & ML** – Future POIs, Patterns, and Schedules
- **API Layer** – Read-only views of analysis for planners and clients

---

## 4. Data Compliance Responsibility

UrbanOS-PoC is not certified for GDPR, HIPAA, or any regulatory compliance by default. The deployer is solely responsible for:

- Authenticating and authorizing all clients
- Managing retention policies and access
- Ensuring lawful data use

UrbanOS-PoC enforces privacy boundaries **structurally**: no input APIs, no IDs, no feedback loops. But real-world compliance depends on the environment in which it is deployed.

---

## 5. Module Overview

| Module         | Function |
|----------------|----------|
| `subscriber`   | Accepts MQTT data |
| `geodata_processor` | Migrates to `trajectories` |
| `patterns`     | Learns spatial behavior |
| `hotspots`     | Detects dense areas |
| `pois`         | Detects and ranks POIs |
| `future_pois`  | Predicts next POIs |
| `models`       | LSTM behavioral models |
| `astar`, `mapf`, `lbrp` | Pathfinding |
| `routing`      | Chooses routes |
| `routing_planner` | Generates weekly schedule |
| `producer`     | Sends results |
| `uos_api`      | Exposes endpoints |
| `retention`    | Enforces TTL for storage |
| `static_gtfs`, `rtd` | SL and GTFS feed integration |

_The `geo_fencing` module is not included in UrbanOS-PoC._

---

## 6. Deployment & Simulation

Run locally with Docker Compose:

```bash
git clone https://github.com/pablo-chacon/urbanos-poc.git
cd urbanos-poc
cp .env.example .env
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d --build
```

Verify system health:

```bash
docker compose ps
docker compose exec postgres pg_isready -U "$POSTGRES_USER" -d "$POSTGRES_DB"
./health.sh uos_full/uos_full --stop-on-fail
```

Example API calls:

```bash
curl -s http://localhost:8181/api/trajectories | jq
curl -s http://localhost:8181/api/predicted_pois_sequence | jq
curl -s http://localhost:8181/api/view_astar_eta | jq
```

---

## 7. Ethics and Safety

UrbanOS-PoC is a PoC and **not certified for production use in safety-critical applications**.

Deployer is responsible for all legal, ethical, and operational concerns.

Use of UrbanOS-PoC for **surveillance, re-identification, predictive policing, or discrimination** is strictly prohibited.

---

## 8. Conclusion

UrbanOS-PoC shows that real-time, intelligent routing is possible without centralized AI clouds, mass data extraction, or identity-based tracking. The full production version of UrbanOS will push this vision further — into sovereign infrastructure that cities can trust.

This is not a framework for control. It is a protocol for liberation.