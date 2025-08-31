
---

# UrbanOS as a Data Warehouse Feed

This page shows how UrbanOS outputs can be connected to a data warehouse. It provides an example mapping of tables and views into facts and dimensions, along with a diagram to illustrate how results flow into dashboards and BI tools. The goal is to make it easy for deployers to integrate UrbanOS into their existing analytics workflows.

UrbanOS outputs can be fed either into a warehouse as described on this page, or into a timeseries aggregator as described in the [[InfluxDB Aggregation Feed Example](https://github.com/pablo-chacon/UrbanOS-POC/wiki/InfluxDB-Aggregation-Feed-Example)]. These options are complementary, and deployers may choose to use one or both depending on their analytic needs.

UrbanOS is designed as a self-healing operational layer that continuously appends clean, verified data into PostgreSQL. Each module produces standardized tables and curated SQL views. Together these outputs form a semantic layer that is already structured for use in dashboards, BI tools, or downstream data warehouses.

This means that deployers can immediately connect their existing analysis solutions to UrbanOS and combine internal KPIs with UrbanOS results without additional processing.

---

## Why it fits a warehouse

UrbanOS outputs are perfect as a warehouse feed because:

* Data is **append-only, time-stamped, and client-scoped**, making it reliable for ELT.
* **Views act as ready-made staging models**, exposing meaningful business logic such as feasible departures, ETA accuracy, and boarding window hit rates.
* The schema is **normalized but queryable through materialized views**, which makes it lightweight for operations but rich for analytics.
* **Privacy is enforced at the design level**, since client IDs are pseudonymous and the system avoids identity-level tracking.

---

## Core Dimensions

In a warehouse setup, the following can be treated as dimensions:

* `dim_time` for calendar dates and time-of-day.
* `dim_client` as a pseudonymized representation of `client_id`.
* `dim_stop` from `gtfs_stops` with attributes like name, parent\_station, platform\_code, wheelchair accessibility.
* `dim_route` from `gtfs_routes` with attributes like mode, short name, long name.
* `dim_poi` from `pois` and `predicted_pois_sequence` with attributes like rank, type, and geom.

---

## Core Facts

The following tables and views are ideal as fact tables:

* `fact_routes` from `view_routes_unified` containing route decisions and outcomes.
* `fact_departure_candidates` from `view_departure_candidates` with candidate stops, ETAs, and trip data.
* `fact_eta_accuracy` from `view_eta_accuracy_seconds` measuring prediction error in seconds.
* `fact_boarding_window_hits` from `view_boarding_window_hit_rate` to track boarding success in the 40–90s window.
* `fact_poi_visits` from `pois` and `predicted_pois_sequence`.
* `fact_hotspots` from `view_hotspots_heatmap` for density and radius analysis.
* `fact_weekly_schedule` from `view_client_weekly_schedule_enriched` combining predicted POIs with nearest stops.

---

## Example dbt Mapping

Deployers using dbt can materialize UrbanOS views into warehouse facts and dimensions with simple models:

```sql
-- models/fact_routes.sql
{{ config(materialized='table') }}
select * from view_routes_unified;

-- models/fact_eta_accuracy.sql
{{ config(materialized='table') }}
select * from view_eta_accuracy_seconds;

-- models/dim_stop.sql
{{ config(materialized='table') }}
select stop_id, stop_name, parent_station, platform_code, stop_lat, stop_lon
from gtfs_stops;

-- models/fact_boarding_window_hits.sql
{{ config(materialized='table') }}
select * from view_boarding_window_hit_rate;
```

---

## Architecture Diagram

```mermaid
flowchart TD
    subgraph UrbanOS[UrbanOS Modules]
        A[subscriber] --> B[geodata_processor]
        B --> C[trajectories]
        C --> D[patterns]
        C --> E[pois]
        C --> F[hotspots]
        C --> G[future_pois]
        C --> H[models]
        C --> I[routing]
    end

    subgraph Database[PostgreSQL + PostGIS]
        J[(Tables & Views)]
    end

    subgraph Warehouse[Data Warehouse Layer]
        K[Dimensions\n dim_time, dim_client, dim_stop, dim_route, dim_poi]
        L[Facts\n routes, departures, ETA accuracy, boarding hits, POIs, hotspots]
    end

    subgraph BI[Dashboards / BI Tools]
        M[Metabase]
        N[Tableau]
        O[PowerBI]
        P[Superset]
    end

    A & B & D & E & F & G & H & I --> J
    J --> K
    J --> L
    K & L --> M
    K & L --> N
    K & L --> O
    K & L --> P
```

---

## Data Lifecycle Overview

The following diagram illustrates how data flows through UrbanOS from ingestion to dashboards.

```mermaid
sequenceDiagram
    participant Device as Client Device (MQTT)
    participant Broker as MQTT Broker
    participant DB as PostgreSQL + PostGIS
    participant UOS as UrbanOS Modules
    participant WH as Data Warehouse
    participant BI as Dashboards / BI Tools

    Device->>Broker: Publish geodata (lat, lon, speed, activity, timestamp)
    Broker->>DB: Store session and geodata
    DB->>UOS: Modules process data (trajectories, POIs, hotspots, routing)
    UOS->>DB: Write results as tables and views
    DB->>WH: ELT job, dbt or streaming, loads facts and dimensions
    WH->>BI: Dashboards query results for insights
```

---

## 🔗 See also

* [**[InfluxDB Aggregation Feed Example](https://github.com/pablo-chacon/UrbanOS-POC/wiki/InfluxDB-Aggregation-Feed-Example)**]
* [**[UOS-New-Trajectories-Listener](https://github.com/pablo-chacon/UOS-New-Trajectories-Listener)**]

---
