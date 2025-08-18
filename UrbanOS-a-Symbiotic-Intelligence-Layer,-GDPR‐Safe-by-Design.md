---

# UrbanOS a Symbiotic Intelligence Layer, GDPR-Safe by Design

**One-sentence summary:** UrbanOS runs entirely inside the deployer’s environment, uses the deployer’s existing authentication and certificates, ingests only pseudonymous movement metadata, and turns it into real-time intelligence for hotspots, POIs, and routing, without introducing any new data-sharing or identity surface.

## Why it is symbiotic

UrbanOS does not replace an existing fleet platform, it sits next to it and adds predictive intelligence. The deployer keeps their apps, their backend, their certificates, and their dashboards. UrbanOS only needs a lightweight MQTT client in the app and a small set of environment variables to start producing value.

---

## Data ownership and trust model

**Data controller:** The deployer
**Data processor:** Also the deployer, since UrbanOS runs inside their environment
**UrbanOS role:** Software component under the deployer’s control

* **No identity layer inside UrbanOS.** Authentication and authorization stay exactly where they are today, in the deployer’s apps and backend.
* **No personal identifiers are required.** UrbanOS scopes everything by `client_id` and `session_id`, which are opaque tokens from the deployer.
* **No third-party transfer.** Data never leaves the deployer’s network. There is no upstream SaaS and no hidden sink.
* **No human DB access path.** Modules read and write to the database. Dashboards and APIs read results. That is it.

---

## How ingestion works

**On device:**

* The deployer’s app includes a **lightweight MQTT client**.
* The app publishes **small JSON messages** on a **private per-client topic**. Example:

```text
Topic: client/{client_id}/session/{session_id}
Payload: { "lat": 59.334, "lon": 18.066, "speed": 1.3, "elevation": 23.4, "activity": "walking", "timestamp": "2025-08-18T15:20:41Z" }
```

**Transport security:**

* The app uses the **deployer’s TLS certificate**.
* UrbanOS does not terminate TLS and does not need to know about the certificate. The deployer remains in full control of transport security.
* If required, the deployer can decrypt or rotate because it is their certificate and their infrastructure.

**At the broker and subscriber:**

* MQTT broker receives messages, including when devices reconnect.
* The subscriber validates and stores records as **pseudonymous metadata**: latitude, longitude, speed, elevation, activity, and timestamp, keyed by `client_id` and `session_id`.

---

## What UrbanOS does with the data

UrbanOS converts high-frequency movement metadata into **useful, privacy-respecting signals**:

* **Trajectories** per client, stored as geometry plus timestamps, with short retention for raw geodata and medium retention for trajectories.
* **POIs** detected from dwell and visit patterns.
* **Predicted POI sequences** for daily and weekly horizons.
* **Hotspots** for demand concentration and likely pickup areas.
* **Routing candidates** using A\* and MAPF, aligned to public transport constraints.
* **APIs and views** that dashboards can consume directly.

This turns “where devices were and when” into “where demand will be and when”, which improves dispatch, reduces idle time, and increases customer satisfaction.

---

## What UrbanOS never does

* It does not identify a person.
* It does not ask for names, phone numbers, emails, or payment data.
* It does not create an identity graph.
* It does not export data to a third party.
* It does not require new data processing agreements, because processing remains **in-house** under the deployer’s control.

---

## GDPR alignment in plain language

* **Lawfulness and purpose limitation.** Processing is done by the deployer for the same mobility service already provided to the user, inside the same environment, with the same security context.
* **Data minimization.** Only movement metadata is ingested, keyed by opaque tokens. No direct identifiers are required.
* **Storage limitation.** Raw geodata is short-lived. Trajectories and derived intelligence carry finite retention tuned by the deployer.
* **Integrity and confidentiality.** Transport uses the deployer’s TLS. Data stays on the deployer’s network. UrbanOS modules interact with the database using service credentials only.
* **Transparency and control.** Results are exposed as internal APIs and views. The deployer integrates them into existing dashboards and consent flows.

UrbanOS is a **tool**. The deployer remains the controller and keeps existing user notices, consent, and DPIA in place, now with simpler scope since data never leaves.

---

## Minimal deployment steps

1. **Run UrbanOS modules** using Docker or Kubernetes in the deployer’s environment.
2. **Point the app’s MQTT client** to the internal broker over TLS.
3. **Publish per-client messages** on private topics with `client_id` and `session_id`.
4. **Set retention and module schedules** according to internal policy.
5. **Wire dashboards** to UrbanOS read-only APIs and views for hotspots, POIs, predicted sequences, and routing candidates.

That is enough to go from reactive to predictive.

---

## Security notes for architects

* **Upstream auth stays upstream.** UrbanOS trusts the deployer’s identity layer and only needs client and session tokens.
* **Service accounts, not user roles.** The database is accessed by modules using service credentials. No per-end-user grants are needed.
* **Private topics by construction.** Each client publishes to its own topic. The broker can enforce per-topic ACLs as desired by the deployer.
* **Self-healing defaults.** Modules drop corrupt data, log warnings, and continue. Late or persisted messages are supported.

---

## What this enables for taxi platforms

* **Predictive hotspots** and **POIs** that reflect real rider habits, not only static maps.
* **Daily and weekly demand timing**, so fleets pre-position before requests arrive.
* **Alignment with public transport windows** for smooth multimodal trips.
* **Higher satisfaction** and **lower wait time**, which narrows the gap with global ride-hailing competitors while staying local and privacy-respecting.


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


