
---

# InfluxDB Aggregation Feed Example

---

## 📖 Overview

UrbanOS produces client-scoped, time-stamped outputs in PostgreSQL.
Deployers can optionally stream **anonymized aggregates** into an external **InfluxDB cluster**.

**Purpose**:

* Enable cross-cluster comparison (operators, cities, regions).
* Detect alignment in flows (peaks, drops, delays).
* Train generalized models on aligned timeseries **without cross-cluster leakage**.

---

## 🔑 Key Design Principles

* **Privacy first**: InfluxDB never receives `client_id` or `session_id`.
* **Trigger point**: Data is sent only when a new trajectory is available (`view_latest_client_trajectories`).
* **Unsupervised**: Only aggregate values (counts, errors, hit rates, etc.) are written.
* **Retention**: UOS clusters keep raw data \~2–3 months (deployer decides). InfluxDB stores **only anonymized aggregates**.

---

## 🏗 Architecture

This setup requires an exporter module that listens for new trajectories and streams anonymized KPIs to Influx.
We provide this as a standalone open-source component:
👉 [**[UOS-New-Trajectories-Listener](https://github.com/pablo-chacon/UOS-New-Trajectories-Listener)**](https://github.com/pablo-chacon/UOS-New-Trajectories-Listener)

```mermaid
flowchart TD
    subgraph UOS_Cluster
        DB[(Postgres DB)]
        VIEWS["Postgres Views<br/>e.g. view_latest_client_trajectories,<br/>view_eta_accuracy_seconds,<br/>view_boarding_window_hit_rate"]
        Exporter["UOS-New-Trajectories-Listener"]
    end

    DB --> VIEWS
    VIEWS --> Exporter

    Exporter -->|anonymous aggregates| InfluxDB[(Central InfluxDB)]

    subgraph InfluxDB
        TS["Timeseries Storage<br/>Anonymous Metrics Only"]
        Analytics["Cross-Cluster Analytics<br/>Regression & Streamlining"]
    end

    InfluxDB --> TS
    TS --> Analytics
```

---

## ⚙️ Step-by-Step Setup

1. **Start InfluxDB (central)** → provision a bucket/org/token.
2. **Configure `.env`** in the listener with Influx URL + token.
3. **Deploy [[UOS-New-Trajectories-Listener](https://github.com/pablo-chacon/UOS-New-Trajectories-Listener)](https://github.com/pablo-chacon/UOS-New-Trajectories-Listener)** in your cluster.
4. **Enable DB Trigger** for `trajectories` inserts.
5. **Start the service** and check logs for exports.
6. **Verify in Influx** that `uos_kpi` measurements appear (boarding hit %, ETA errors, active clients, routes today).
7. *(Optional)* Add a **central mixer** for k-anonymity and further privacy.
8. **Feed priors back into models** by caching global signals locally.

---

## 🖼 Diagrams

### Cluster-to-Central Architecture

```mermaid
flowchart TD
    subgraph UOS_Cluster
        DB[(Postgres DB)]
        VIEWS["Postgres Views<br/>e.g. view_latest_client_trajectories,<br/>view_eta_accuracy_seconds,<br/>view_boarding_window_hit_rate"]
        Exporter["UOS-New-Trajectories-Listener"]
    end

    DB --> VIEWS
    VIEWS --> Exporter

    Exporter -->|anonymous aggregates| InfluxDB[(Central InfluxDB)]

    subgraph InfluxDB
        TS["Timeseries Storage<br/>Anonymous Metrics Only"]
        Analytics["Cross-Cluster Analytics<br/>Regression & Streamlining"]
    end

    InfluxDB --> TS
    TS --> Analytics
```

---

### Full Feedback Loop

```mermaid
flowchart LR
  subgraph ClusterA["UOS Cluster A"]
    GA[(Postgres<br/>geodata/trajectories)]
    VA["Curated Views"]
    EA["UOS-New-Trajectories-Listener"]
    MA["Models + Routing<br/>(A*/MAPF/ETA)"]
    GA --> VA --> EA
    MA -->|routing decisions| GA
  end

  subgraph ClusterB["UOS Cluster B"]
    GB[(Postgres)]
    VB["Curated Views"]
    EB["UOS-New-Trajectories-Listener"]
    MB["Models + Routing"]
    GB --> VB --> EB
    MB -->|routing decisions| GB
  end

  EA -- "anonymous KPIs (time-bucketed)" --> INFLUX[(Central InfluxDB)]
  EB -- "anonymous KPIs (time-bucketed)" --> INFLUX

  subgraph Central["Central Aggregation (Optional Mixer in front)"]
    INFLUX --> PRIORS["Global Priors / Policy Pack<br/>(rolling medians, volatility, seasonality)"]
  end

  PRIORS -- "pull periodically<br/>(cached locally)" --> MA
  PRIORS -- "pull periodically<br/>(cached locally)" --> MB

  classDef anon fill:#eef7ff,stroke:#6aa0ff,color:#0b3d91;
  class EA,EB anon
  classDef central fill:#fff7e6,stroke:#ffab00,color:#7a4b00;
  class Central,INFLUX,PRIORS central
```

---

### 🔍 How to read it

* The first diagram shows **how clusters export aggregates to the central InfluxDB** for cross-cluster analytics.
* The second diagram extends this by showing the **full loop**: exports trigger global priors, which flow back into clusters and continuously improve models and routing.
* Both together illustrate the **sovereign but collaborative** nature of the system.

---

## 🚀 Outcome

* Each cluster remains **sovereign** and processes its own client data locally.
* Only **anonymized aggregates** are exported, so the central InfluxDB never learns anything about individual clients or operators.
* The **central aggregation** produces global priors, such as rolling medians, volatility, and seasonality. These priors are pulled back into clusters, cached locally, and used to improve models and routing.
* This creates a **feedback loop**:

  * New trajectories trigger anonymous exports.
  * Global priors are updated across all contributors.
  * Models and routing inside each cluster adapt automatically.
* Routing stays **accurate and adaptive** even when behavioral patterns change, and convergence emerges naturally across operators and regions without cross-cluster leakage.
* Non-transport deployers such as retail or venues can also participate, their aggregates flowing into the same loop. The result is streamlined flows **across multiple sectors of society** while preserving privacy.

---

## 🔗 See also

* [**[Data Warehouse Feed Example](https://github.com/pablo-chacon/UrbanOS-POC/wiki/Datawarehouse-feed-example)**](https://github.com/pablo-chacon/UrbanOS-POC/wiki/Datawarehouse-feed-example)
* [**[UOS-New-Trajectories-Listener](https://github.com/pablo-chacon/UOS-New-Trajectories-Listener)**](https://github.com/pablo-chacon/UOS-New-Trajectories-Listener)

---

