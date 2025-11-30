---

# UrbanOS-PoC Whitepaper

---


*“Transit isn’t just supply. It’s supply + human behavior. UrbanOS is the first system that optimizes the human side in real-time, without stress or coercion.”*  
— *Emil Karlsson, Creator of UrbanOS and Sovereign, Self-Healing AI*

---

## Introduction

UrbanOS is a Autonomous **Intelligent Transport System/Multimodal Travel Information Services (ITS/MMTIS)**, open source and production ready intelligence layer that transforms raw movement data into predictive insights. The architecture is **symbiotic** by design, meaning it does not replace existing systems but **works alongside** them to **increase data insight value**.

Cities and mobility providers face the same challenge everywhere, data exists in large volumes but it is fragmented, reactive, and often underused. Operators struggle with demand peaks, passengers experience unnecessary waiting times, and global ride-hailing platforms gain advantage through faster data-driven reactions. But even these platforms remain reactive rather than predictive.

UrbanOS solves this by providing a sovereign and GDPR safe protocol that runs entirely inside the deployer’s environment. Authentication and certificates stay exactly as they are today, and no new data agreements are required. The system ingests only pseudonymous metadata, processes it through modular microservices, and produces intelligence such as hotspots, points of interest, daily and weekly movement forecasts, and routing candidates.

With UrbanOS, cities and operators can move from reactive systems toward predictive systems, using an architecture that is lightweight, resilient, and entirely under their control.

---

## UrbanOS as an ITS Layer

UrbanOS aligns with established Intelligent Transportation System (ITS) domains, particularly MMTIS (Multimodal Travel Information Services) and TMS (Traffic Management Systems). The system ingests real-time geospatial data, GTFS/GTFS-RT feeds, and behavioral patterns to generate predictive routing and mobility intelligence. Because UrbanOS is hardware-agnostic and vendor-neutral, it operates as a pure software ITS backbone rather than a vehicle-bound telematics product.

---



## Why UrbanOS

Modern urban mobility platforms are fragmented and heavily dependent on siloed data. Most operate reactively, meaning they wait for events to happen before responding. This limits efficiency and creates poor user experiences.

UrbanOS addresses these problems by:

* Converting geospatial metadata into predictive insights.
* Running inside the deployer’s environment, keeping data under local ownership.
* Using a modular architecture that is easy to integrate with existing platforms.
* Supporting GDPR compliance by design, with no identity data leaving the deployer’s control.

---

## Architecture Overview

UrbanOS is built on a modular microservices architecture, fully containerized with Docker and orchestrated through a PostgreSQL and PostGIS database. Each module runs independently, reading and writing only to the database, ensuring resilience and isolation.
UrbanOS operates at OSI Transport layer.

**Core data flow:**

1. **MQTT ingestion**:A lightweight client inside the deployer’s app publishes JSON payloads containing latitude, longitude, speed, activity, elevation, and timestamps.
2. **Subscriber module**:Consumes data from private MQTT topics and stores it in the `geodata` table, scoped by `client_id` and `session_id`.
3. **Geodata processor**:Migrates raw data into structured trajectories once sessions complete, supporting late arriving data through MQTT persistence.
4. **Predictive modules**: POIs, hotspots, and movement patterns are extracted from trajectories and stored as intelligence tables.
5. **Routing modules**: A\*, MAPF, and timeing filtration generate candidate routes, which are filtered against public transport schedules and real time conditions.
6. **Producer module**: Exposes results through API endpoints for direct use in dashboards or fleet management systems.

---

## Modules Explained

* **Subscriber**: Validates and stores geodata from client MQTT topics.
* **Geodata processor**: Migrates raw data into structured trajectories for long term analysis.
* **Patterns**: Identifies behavioral clusters and movement patterns per client.
* **POIs**: Detects and ranks points of interest, storing dwell times and visit counts.
* **Future POIs**: Predicts next likely destinations based on user patterns.
* **Hotspots**: Finds areas of high demand or concentration, useful for dispatch and resource allocation.
* **Models**: Machine learning layer, primarily LSTM, for predictive trajectory analysis.
* **Routing (A\*\, MAPF, Timeing filtration)**: Generates personalized route options, balancing speed, crowding, and efficiency.
* **uos_api**: API endpoints that output the results client MQTT data and GTFS, GTFS-RT data.
* **Retention**: Cleans up old data, keeping storage efficient while supporting policy based retention windows.

---

## Use Cases

UrbanOS is not limited to one sector. It can be deployed in any environment where movement data is available and predictive intelligence creates value.

* **Taxi and ride hailing**: Predict hotspots, pre-position fleets, reduce idle time, compete with Uber and Bolt.
* **Public transport**: Align demand with departures, reduce wait times, improve transfer reliability.
* **Logistics and delivery**: Anticipate demand zones, optimize fleet dispatch, lower congestion costs.
* **Insurance**: Use anonymized trajectories to build risk models and reward safe driving patterns.
* **Smart cities**: Feed dashboards with predictive hotspots and POIs for urban planning.
* **Emergency response**: Predict population movement during events, enabling faster and more efficient deployment.

---

### Personalized Route Planning

UrbanOS provides the foundation for route planning applications that go beyond generic shortest-path algorithms. Instead of outputting routes that may look optimal on paper but fail in real life, UrbanOS dynamically combines infrastructural constraints with individual geo-spatial behavioral patterns.

This means the system generates routes that reflect what is possible for each client in their everyday life, aligning personal mobility habits with real-time transit conditions. The result is more realistic and effective guidance, adapting seamlessly as conditions change.

Through this mechanism, UrbanOS enables one-click route planning where the choices offered are not only technically feasible but also personally relevant, allowing individuals to make the most of what is systematically available to them.

---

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

## Compliance and Trust

UrbanOS is GDPR safe by design.

* **Controller remains the controller.**: Data never leaves the deployer’s environment.
* **Authentication and authorization**: remain exactly as they exist today, using the deployer’s certificates.
* **Only metadata is processed.**: No personal identifiers are required, only client and session tokens.
* **Short and medium retention.**: Raw geodata is held temporarily, trajectories and intelligence data are retained for configurable windows.
* **APIs only.**: Humans never interact with raw data, dashboards consume results through read-only endpoints.

This alignment means UrbanOS can be introduced without triggering new data processing agreements or DPIAs, since the controller and processor remain the same.

---

## Deployment

UrbanOS runs on commodity hardware and requires no GPUs. Deployment is simple:

1. Install modules using Docker Compose or Kubernetes.
2. Configure the MQTT broker and client inside the deployer’s app.
3. Publish private per-client topics using `client_id` and `session_id`.
4. Tune retention policies and module schedules.
5. Connect dashboards or fleet systems to API endpoints for predictive insights.

The modular structure allows each service to run independently, supporting resilience and self-healing defaults.

---

## FAQ

**Does UrbanOS need our user accounts or tokens**
No. It only needs `client_id` and `session_id` that you already generate.

**Do we need new data processing agreements**
No. UrbanOS runs inside your environment. You remain the controller and processor.

**Can we control retention and frequency**
Yes. Both are tunable to your policy.

**Will we have to replace our existing systems**
No. UrbanOS is a symbiotic layer that feeds your existing dashboards and platforms with predictive signals.

---

## Conclusion

UrbanOS demonstrates that a sovereign and GDPR safe intelligence layer for cities is not only possible but already deployable today. It runs on commodity hardware, uses well known technologies such as Docker, PostgreSQL, and MQTT, and is modular so that deployers can configure it for their environment without replacing existing systems.

The result is a kernel for cities, free and open source, that enhances current platforms rather than competing with them. UrbanOS allows operators to anticipate demand instead of reacting to it, to improve efficiency without compromising privacy, and to provide a better service while keeping data ownership intact.

The kernel is built, and it is ready. The question is who will deploy it first.

---
