---

# UrbanOS-PoC

UrbanOS-PoC is a proof-of-concept implementation of the **Sovereign, Self-Healing AI Architecture**, designed for **urban mobility intelligence**. It collects real-time client data via MQTT, ingests static GTFS and GTFS-RT feeds, and automatically produces optimized routes, POIs, hotspots, and predictive schedules. All modules run as containerized microservices, and all outputs are exposed through database tables and read-only views available via the REST API.

The PoC shows how an entire planning and routing stack can run fully automated without manual interaction, while respecting **privacy and sovereignty principles**.

---

## 🔎 How to read this

UrbanOS-PoC works like a **kernel for cities**. Each module runs in isolation, processes its own scope, and writes results into the database. All intelligence is exposed through **tables and views**, and the REST API simply makes these views available for dashboards, BI tools, or planners. Nothing in UrbanOS-PoC requires custom integration or streaming feeds, the outputs are already structured as endpoints you can query at any time.

---

## ✨ Features

* **GDPR-aligned design**: The system itself cannot identify end users, deployers are responsible for ensuring compliance in their integration.
* **Full microservice stack**: MQTT broker, PostgreSQL + PostGIS, ingestion, processing, prediction, routing, and retention.
* **GTFS + GTFS-RT support**: Unified schema for static and real-time feeds, enabling global deployability.
* **Automated pipelines**: Every module consumes data and writes results to the database, no human-in-the-loop required.
* **Unified API**: REST endpoints provide direct access to results and analytics via database views.
* **Self-healing**: Geodata cleared after 26 hours, trajectories retained for 28 days, modules restart automatically on failure.
* **Explainable outputs**: All results are stored in transparent tables and views, always available for dashboards or BI tools.

---

## 📦 Quick start

1. Add API keys for your Static GTFS and GTFS-RT feeds to your `.env`.
2. Build and start the stack:

```bash
docker-compose up --build
```

3. The system will wait for incoming client MQTT data while collecting static GTFS and GTFS-RT. Once client data arrives, ingestion and routing pipelines activate automatically.

---

## 🌐 API endpoints

All endpoints are read-only and map directly to database tables or views.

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

### Existing Views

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

Together these endpoints represent the full intelligence surface of UrbanOS-PoC, covering ingestion, prediction, routing, and performance KPIs.

[[Datwarehouse Feed Example](https://github.com/pablo-chacon/UrbanOS-POC/wiki/Datawarehouse-feed-example)]

---

## 🛠️ Technical Limitations in Current PoC

* The geo\_fencing module is not included in UrbanOS-PoC.
* The system is not GDPR-aligned by default, compliance is the deployer’s responsibility.
* The producer module is optional, since optimized routes and analytics are already available through the API views.
* Some views may return empty results until client data or GTFS data is present.

---

## 📊 Schema and Views

The database schema includes:

* Core ingestion: `mqtt_sessions`, `geodata`, `trajectories`.
* Intelligence: `pois`, `user_patterns`, `hotspots`, `predicted_pois_sequence`.
* Routing: `astar_routes`, `mapf_routes`, `optimized_routes`, `reroutes`.
* Feeds: `gtfs_*` and GTFS-RT tables (`vehicle_positions`, `trip_updates`, `service_alerts`, `vehicle_arrivals`).
* Views for API exposure: covering live routes, historical routes, POIs, hotspots, predictions, GTFS integration, and KPIs.

---

## 🐳 Services

From `docker-compose.yml`, the stack runs:

* **Core**: `postgres`, `mqtt-broker`, `subscriber`, `process-geodata`
* **Intelligence**: `patterns`, `pois`, `future-pois`, `hotspots`, `models`
* **Routing**: `astar`, `mapf`, `routing`, `routing-planner`
* **Feeds**: `static-gtfs`, `rtd`
* **Housekeeping**: `retention`
* **API**: `uos-api`

UrbanOS exposes intelligence through read-only JSON endpoints that map 1:1 to database views. Filtering, aggregation, and business policy are intentionally left to the deployer, who knows their needs best. This mirrors a kernel philosophy, where distributions decide their flavor on top of a stable core.

The `producer` service exists but is not required when using the REST API.

---

## 📈 Next Steps

* GTFS-RT candidate view.
* Geo-Fence is/was legacy might update it to Area Of Interest (AOIS) in the future. 
---

## Contact:
Contact: pablo-chacon-ai@proton.me


