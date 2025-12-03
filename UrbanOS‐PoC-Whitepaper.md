
---

# UrbanOS-PoC Whitepaper

*“Transit is not only supply. It is the combination of supply and human behavior. UrbanOS is the first system that optimizes the human side in real time without stress or coercion.”*
*Emil Karlsson, Creator of UrbanOS and Sovereign, Self-Healing AI

---

## Introduction

UrbanOS is an autonomous **Intelligent Transport System and Multimodal Travel Information Service (ITS/MMTIS)**. It is an open source, production ready intelligence layer that transforms raw movement signals into predictive mobility insights. The architecture is **symbiotic** by design. It does not replace existing platforms. Instead, it operates alongside them to **increase operational awareness and decision quality**.

Cities and mobility providers face the same recurring challenge. Data exists in large quantities, but it is fragmented, reactive, and rarely used in a predictive context. Operators struggle with demand spikes. Passengers experience unnecessary waiting times. Large ride hailing platforms outperform traditional operators by reacting faster, yet even these systems remain reactive.

UrbanOS addresses this by offering a sovereign and GDPR aligned intelligence layer that runs entirely inside the deployer environment. Authentication, authorization, and certificates remain unchanged. No new data agreements are required. The system collects only pseudonymous metadata, processes it through modular microservices, and produces intelligence outputs including hotspots, points of interest, daily and weekly movement forecasts, and routing candidates.

UrbanOS enables cities and operators to shift from reactive operations toward predictive operations, using an architecture that is lightweight, resilient, and entirely under their control.

---

## UrbanOS as an ITS and MMTIS Layer

UrbanOS aligns with European ITS and MMTIS definitions.

**Intelligent Transport Systems (ITS)** are defined as advanced systems that apply information, communication, and data processing technologies to improve transport operations, mobility management, and traveler services.

UrbanOS satisfies this definition by ingesting real time mobility data, geospatial signals, GTFS and GTFS-RT feeds, and behavioral movement patterns, which it transforms into actionable routing intelligence. The system operates as a pure software ITS backbone and does not require proprietary telematics devices or specialized hardware.

**Multimodal Travel Information Services (MMTIS)** require the ability to unify schedules, real time updates, predicted arrivals, stops, routes, and trip planning across transport modes.

UrbanOS aligns with MMTIS by importing static and real time public transport data, predicting feasible departures for each client, generating personalized routing candidates, and exposing all outputs through a standardized and open interface.

Because UrbanOS is hardware agnostic and vendor neutral, it can integrate seamlessly with existing transport infrastructure, MMTIS platforms, and operator systems.

---

## Why UrbanOS

Modern mobility systems are fragmented. Most operate with isolated datasets, and their logic is fundamentally reactive. This creates inefficiency, prevents anticipatory planning, and reduces service reliability.

UrbanOS solves this by:

* Converting geospatial metadata into predictive intelligence.
* Operating entirely inside the deployer environment to preserve data ownership.
* Using a modular and explainable architecture that integrates with existing systems.
* Supporting GDPR compliance by design, since no identity data leaves the deployer’s control.
* Running on commodity hardware without requiring GPUs or proprietary vendors.

The result is a sovereign intelligence layer that increases operational capability without increasing risk.

---

## Architecture Overview

UrbanOS is built as a fully containerized microservice architecture orchestrated through PostgreSQL and PostGIS. Each module operates independently in an asynchronous pipeline. No module directly communicates with another. Integration happens exclusively through the database. This ensures resilience, fault isolation, and predictable behavior.

UrbanOS operates conceptually at the transport layer of the OSI model.

**Core data flow**

1. **MQTT ingestion**
   A lightweight client inside the deployer application publishes JSON payloads including latitude, longitude, speed, elevation, activity, and timestamps.

2. **Subscriber module**
   Consumes data from private per client MQTT topics and saves it into the geodata table using `client_id` and `session_id`.

3. **Geodata processor**
   Migrates raw points into structured trajectories after session boundaries. Supports late arriving MQTT data through persistent message delivery.

4. **Predictive modules**
   Extract movement patterns, hotspots, points of interest, and predicted future points of interest. These are stored in dedicated intelligence tables.

5. **Routing modules**
   A star, MAPF, and timing filtration generate routing candidates. These candidates are cross checked with public transport schedules and real time conditions.

6. **Producer and API modules**
   Expose all results through read only JSON endpoints for dashboards, fleet management applications, and planning systems.

The system infrastructure is visible in the docker compose stack and repository structure, making the architecture fully auditable.

---

## Modules Explained

* **Subscriber**
  Validates MQTT payloads and stores geodata.

* **Geodata processor**
  Converts raw geodata into long term trajectories and maintains session boundaries.

* **Patterns**
  Identifies spatiotemporal clusters and behavioral movement patterns.

* **POIs**
  Detects and ranks points of interest based on dwell times and recurrent visits.

* **Future POIs**
  Predicts next likely destinations and daily or weekly visit sequences.

* **Hotspots**
  Detects density zones and high demand clusters for operational planning.

* **Models**
  Machine learning layer, primarily LSTM based, for temporal prediction tasks.

* **Routing**
  A star, MAPF, and timing based filtration generate multimodal routing candidates per client.

* **uos_api**
  Exposes the full intelligence surface through read only REST endpoints.

* **Retention**
  Implements rolling cleanup policies for efficient storage and compliance.

---

## Use Cases

UrbanOS applies to any environment where movement data is available and predictive intelligence creates operational value.

* **Taxi and ride hailing**
  Predict hotspots, reduce idle time, pre position fleets, and improve dispatch accuracy.

* **Public transport**
  Align capacity with demand, improve transfer reliability, and reduce waiting times.

* **Logistics and delivery**
  Anticipate demand zones, optimize dispatching, and reduce congestion costs.

* **Insurance**
  Generate anonymized risk models using high resolution trajectory patterns.

* **Smart cities**
  Feed real time and predictive intelligence to urban dashboards.

* **Emergency response**
  Predict population flow during events and allocate resources more effectively.

---

### Personalized Route Planning

UrbanOS enables personalized route planning that integrates both infrastructure constraints and individual movement behavior. Instead of relying solely on shortest path calculations, the system generates routing options that reflect actual client capabilities and habits, combined with real time public transport conditions.

This produces realistic route suggestions that align with how individuals naturally move through their environments. UrbanOS adjusts continuously as conditions change, enabling one click planning where the available options remain both feasible and personally relevant.

---

## Load Test Results

A Locust test was executed with approximately 150 concurrent clients.

All requests completed with **0.00 percent failures** across **73,518 total requests**.

| Endpoint                                 | Requests   | Failures | Avg (ms) | Median (ms) | P95 (ms) | P99 (ms) | Max (ms) | Req/s     |
| ---------------------------------------- | ---------- | -------- | -------- | ----------- | -------- | -------- | -------- | --------- |
| GET `/api/astar_routes`                  | 18,381     | 0        | 9        | 9           | 21       | 33       | 121      | 12.25     |
| GET `/api/mapf_routes`                   | 18,380     | 0        | 5        | 5           | 14       | 24       | 94       | 12.25     |
| GET `/api/view_eta_accuracy_seconds`     | 18,378     | 0        | 5        | 4           | 14       | 24       | 65       | 12.25     |
| GET `/api/view_routes_astar_mapf_latest` | 18,379     | 0        | 9        | 8           | 20       | 30       | 100      | 12.25     |
| **Aggregated**                           | **73,518** | **0**    | **7**    | **6**       | **18**   | **29**   | **121**  | **49.01** |

**Interpretation**
Median latencies fall between 4 and 9 milliseconds. The 95th percentile remains at or below 21 milliseconds. The highest observed latency is approximately 120 milliseconds. Given the 40 to 90 second boarding window for public transport, these results meet the requirement for real time routing.

---

## Compliance and Trust

UrbanOS is aligned with GDPR principles by design.

* Data never leaves the deployer environment.
* The deployer remains the data controller and processor.
* The system handles only pseudonymous metadata.
* Retention policies are short and configurable.
* All human consumption occurs through read only endpoints.
* No personal accounts, tokens, or identifiers are required.

This design allows UrbanOS to be deployed without changes to existing data protection agreements.

---

## Deployment

UrbanOS runs on commodity hardware. No GPUs or specialized servers are required.

Deployment process:

1. Deploy modules using Docker Compose or Kubernetes.
2. Configure the MQTT broker and integrate the client within the deployer application.
3. Publish private per client topics using the deployer’s own `client_id` and `session_id`.
4. Configure retention policies and processing schedules.
5. Connect dashboards or operational systems to the read only API endpoints.

Each module operates independently. The system self heals, restarts cleanly, and remains consistent even under partial failures.

---

## FAQ

**Does UrbanOS require user accounts or identity tokens**
No. It requires only `client_id` and `session_id` managed by the deployer.

**Do we need new data processing agreements**
No. The controller and processor remain unchanged.

**Can retention and processing frequency be tuned**
Yes. All retention and scheduling values are configurable.

**Does UrbanOS replace existing systems**
No. It is a symbiotic intelligence layer that enhances current dashboards and decision systems.

---

## Conclusion

UrbanOS demonstrates that a sovereign, GDPR aligned, predictive intelligence layer for cities is achievable with open source components and commodity hardware. The system uses established technologies such as Docker, PostgreSQL, PostGIS, and MQTT, combined with a modular microservice architecture that supports resilience and independent scaling.

UrbanOS does not replace existing systems. Instead, it enhances them with predictive capabilities, enabling operators to anticipate demand rather than simply react to it. The system preserves privacy, maintains local data ownership, and avoids vendor lock in.

UrbanOS functions as a kernel for cities. It is available, open source, and ready for deployment.

The question is who will deploy it first.

---

# Contact

[pablo-chacon-ai@proton.me](mailto:pablo-chacon-ai@proton.me)

---