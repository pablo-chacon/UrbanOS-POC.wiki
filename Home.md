
---

# UrbanOS-PoC

**An open, commodity-hardware ITS/MMTIS kernel for cities**

UrbanOS-PoC is a proof-of-concept implementation of the **Sovereign, Self-Healing AI Architecture**, designed as a **fully open-source, vendor-neutral Intelligent Transport System (ITS)** and **Multimodal Travel Information Service (MMTIS)** running entirely on **commodity hardware**. It ingests real-time client geodata via MQTT, consumes static GTFS and GTFS-RT feeds, and automatically produces optimized routes, POIs, hotspots, predictive schedules, and multimodal analytics.

The system requires **no proprietary platforms, no cloud lock-ins, and no vendor-specific appliances**. It runs entirely on Docker + PostgreSQL/PostGIS and can be deployed on a laptop, NUC, Raspberry Pi cluster, cloud, or any generic server.

All modules operate as **autonomous microservices** (see stack in `docker-compose.yml`  and repo structure ). The system writes all intelligence into transparent database tables and read-only API views, making UrbanOS-PoC a **fully inspectable and explainable mobility kernel**.

---

# UrbanOS-PoC as an ITS/MMTIS System

## What is an ITS?

According to the EU ITS Directive, an **Intelligent Transport System (ITS)** refers to:

> “advanced systems in which information, data, and communication technologies are applied in support of transport operations, mobility management, and traveler services.”

In practice, ITS covers:

* Real-time mobility data ingestion
* Behavior prediction
* Routing and re-routing
* Performance analytics
* Multimodal coordination
* Infrastructure–traveler information synergy

**How UrbanOS-PoC aligns with ITS**
UrbanOS-PoC satisfies all major ITS characteristics:

| ITS Criterion                    | Alignment                                                |
| -------------------------------- | -------------------------------------------------------- |
| Real-time data ingestion         | MQTT → `geodata` with persistent sessions                |
| Multimodal transport integration | GTFS + GTFS-RT + autonomous routing engines              |
| Predictive intelligence          | POIs, hotspots, weekly schedules, LSTM-based ETA signals |
| Automated operations             | Every module runs independently and self-heals           |
| Traveler information             | All outputs exposed via read-only REST API views         |
| Infrastructure compatibility     | Vendor-neutral, standards-driven, PostGIS base           |

UrbanOS-PoC acts as a **city kernel**: a minimal, self-contained ITS logic layer that can run on any hardware and integrate with any dashboard, BI tool, or planner workflow.

---

## What is MMTIS?

The EU defines **Multimodal Travel Information Services (MMTIS)** as:

> “services that provide users with information about routes, timetables, real-time updates, and the ability to plan trips across multiple modes of transport.”

Core components of MMTIS:

* Real-time departure & arrival data
* Stop, station, & network information
* Trip planning
* Personalized or context-aware routing
* End-to-end multimodal linking

**How UrbanOS-PoC aligns with MMTIS**

| MMTIS Component                      | Alignment                                                        |
| ------------------------------------ | ---------------------------------------------------------------- |
| Static multimodal data               | Imported from GTFS (`gtfs_*`) into unified schema                |
| Real-time vehicle positions & delays | GTFS-RT in `vehicle_positions`, `trip_updates`, `service_alerts` |
| Predictive routing                   | A*, MAPF, POI prediction, departure-window optimization          |
| Multimodal logic                     | Stop-point detection + routing candidate views                   |
| Personalized information             | Per-client predictions (POIs, hotspots, schedules)               |
| Open integration                     | All results available as read-only JSON via API                  |

UrbanOS-PoC provides the **computational backend** for next-generation MMTIS platforms, without requiring any proprietary routing engines or cloud services.

---

# Commodity Hardware, Zero Vendor Lock-In

UrbanOS-PoC was designed to:

* Run on **any** hardware: laptop, VM, NUC, Raspberry Pi cluster.
* Require **no proprietary map providers**, **no closed SDKs**, **no GPU**, and **no cloud contracts**.
* Use only open standards: **MQTT**, **GTFS**, **GTFS-RT**, **PostGIS**, **Docker**, **Python**.

The entire ITS/MMTIS stack is powered by the open microservices visible in the repository tree  and orchestrated through the Docker Compose stack .

This makes UrbanOS-PoC a **fully sovereign mobility kernel**:

* deploy anywhere
* extend anywhere
* audit everything
* integrate with any front-end

---

# How to read this

UrbanOS-PoC behaves like a **kernel for cities**.
Each module runs independently, processes its own responsibility, and writes its results into the database. All intelligence is exposed via **tables and views**, and the REST API simply forwards those results as JSON.

No message buses, no proprietary streaming, and no custom logic needed. Planners, dashboards, or BI tools can connect directly to the views.

---

# Features

* **Commodity hardware ready**: No GPU, minimal RAM, database-driven intelligence.
* **Zero vendor lock-in**: All components are OSS and replaceable.
* **GDPR-aligned design**: No direct user identity stored; `client_id` is pseudonymous.
* **Full microservice stack**: Ingestion, prediction, routing, analytics, retention.
* **Global GTFS compatibility**: Static + real-time feeds unify into one schema.
* **Autonomous pipelines**: Each module self-runs and self-heals.
* **Explainable AI outputs**: Everything stored in transparent tables and views.
* **REST API**: All tables and views available read-only.

---

# Quick start

1. Add your GTFS and GTFS-RT API keys to `.env`.
2. Run:

```bash
docker-compose up --build
```

3. UrbanOS-PoC will wait for MQTT data and start ingestion + routing automatically.

---

# API endpoints

(All are read-only; all map directly to database tables or views.)

### Tables

* `fetch_astar_routes`
* `fetch_mapf_routes`
* `fetch_trajectories`
* `fetch_pois`
* `fetch_predicted_pois_sequence`
* `fetch_hotspots`
* `fetch_user_patterns`
* `fetch_stop_points`
* `fetch_lines`

### Views

* `fetch_view_routing_candidates_gtfsrt`
* `fetch_view_static_gtfs_unified`
* `fetch_view_active_clients_geodata`
* `fetch_view_current_session_id_from_geodata`
* `fetch_view_astar_eta`
* `fetch_view_top_daily_poi`
* `fetch_view_combined_pois`
* `fetch_view_hotspots_heatmap`
* `fetch_view_latest_client_trajectories`
* `fetch_view_departure_candidates`
* `fetch_view_predicted_routes_schedule`
* `fetch_view_hotspot_overlay`
* `fetch_view_daily_routing_summary`
* `fetch_view_mapf_active_routes`
* `fetch_view_routes_history`
* `fetch_view_routes_unified_latest`
* `fetch_view_routes_live`
* `fetch_view_routes_unified`
* `fetch_view_eta_active_points`
* `fetch_view_pois_nearest_stop`
* `fetch_view_pois_stops_within_300m`
* `fetch_view_latest_client_routes`
* `fetch_view_latest_routes_and_trajectories`
* `fetch_view_routes_astar_mapf_unified`
* `fetch_view_routes_astar_mapf_latest`
* `fetch_view_eta_accuracy_seconds`
* `fetch_view_boarding_window_hit_rate`
* `fetch_view_geodata_latest_point`
* `fetch_view_stop_usage_7d`
* `fetch_view_predicted_poi_nearest_stop`
* `fetch_view_client_weekly_schedule_enriched`
* `fetch_view_next_feasible_departure_per_client`

---

# Technical Limitations in Current PoC

* GDPR compliance depends on deployer.
* `producer` module optional; API already provides structured results.
* Some views/tables has a delay and remain empty until GTFS + client data is present.

---

# Schema and Views

UrbanOS-PoC includes a complete ITS/MMTIS schema (from `lbrp_db.sql` ):

* Core ingestion: `mqtt_sessions`, `geodata`, `trajectories`
* Intelligence: `pois`, `user_patterns`, `hotspots`, `predicted_pois_sequence`
* Routing: `astar_routes`, `mapf_routes`, `optimized_routes`, `reroutes`
* GTFS/GTFS-RT: `gtfs_*`, `vehicle_positions`, `trip_updates`, `service_alerts`
* Views for analytics, predictions, KPIs, and real-time routing

---

# Services (From Compose)

From `docker-compose.yml` :

**Core**: postgres, mqtt-broker, subscriber, process-geodata
**Intelligence**: patterns, pois, future-pois, hotspots, models
**Routing**: astar, mapf, routing, routing-planner
**Feeds**: static-gtfs, rtd
**Housekeeping**: retention
**API**: uos-api
**Optional**: producer

UrbanOS exposes intelligence through read-only JSON views, mirroring a kernel/data-plane architecture where deployers decide UX and policy.

---

# Next Steps

* GTFS-RT candidate view improvements

---

# Contact

[pablo-chacon-ai@proton.me](mailto:pablo-chacon-ai@proton.me)

---

