# Incident Command // SEV-1 — Catastrophic Outage

Welcome to your worst shift ever. Developed by **Barduck Studio**, **Incident Command** is an immersive, real-time Site Reliability Engineering (SRE) and IT infrastructure simulator that drops you directly into the hot seat during a catastrophic system outage.

A bad deployment has hit production, a memory leak is expanding, a massive traffic spike is hitting the gateway, and the system health is plummeting fast. Your job? Stabilize the cluster before you lose your job.

---

## 🛠️ Key Features

* **Interactive Infrastructure Topology:** Visual web of microservices, data stores, and edge nodes. Click on any shaking, failing node directly on the canvas to trigger a hard reboot.


* **Real-time Telemetry & KPIs:** Live-updating charts mapping CPU Utilization, Memory Pressure, and Network I/O, paired with detailed metrics like P99 latency, error rates, and queue depth.


* **The Incident Shell (`/bin/icsh`):** A fully functional terminal emulator to diagnose anomalies, horizontal scale infrastructure, flush DNS caches, and execute cluster rollbacks.


* **Dynamic Alert Stream:** A continuous, color-coded feed of logs ranging from mundane debugging lines to critical kernel panic reports.



---

## 🤖 Meet S.A.G.E. (System Analytics & Guidance Entity)

You aren't entirely alone in the dark, though you might wish you were. **S.A.G.E. v4.2.1** is your AI companion throughout the crisis.

> "My predictive models gave you a 99.8% chance of failing in the first ten minutes. Let's see if you can surprise me. Probably not." — **S.A.G.E.**
> 

S.A.G.E. monitors your every move, dynamically analyzing the cluster's stability index and providing highly analytical—yet deeply sarcastic—commentary as the infrastructure crumbles around you.

---

## ⌨️ Command Line Interface Interface (`/bin/icsh`)

When the GUI isn't enough, your keyboard is your best weapon. The integrated terminal supports a variety of SRE commands:

* `status` — Displays the overall cluster health, stability index, and deployment versions.


* `list nodes` — Outputs a text inventory of all infrastructure node IDs and their current states.


* `ping [node]` — Measures connection reachability and latency to a targeted service.


* `restart [node]` — Sends a `SIGTERM` to the node's PID to force-recover a frozen service.


* `scale [node] [count]` — Dynamically triggers a horizontal autoscaler to distribute incoming traffic loads.


* `flush_dns` — Clears routing caches across edge servers to optimize network overhead.


* `deploy --rollback` — Reverts the entire system image to the last known stable production release to patch active memory leaks.


* `clear` — Wipes the shell screen history.



---

## 📉 Game Mechanics

As time ticks forward, the incident progresses through escalating phases:

1. **Phase 1 (The Calm):** Standard baseline operations with minimal errors.


2. **Phase 2 (The Anomaly):** Massive traffic volumes surge into the API Gateway, and nodes enter degraded states.


3. **Phase 3 (Cascading Failure):** DEFCON ONE is declared. A runaway memory leak causes services to drop offline entirely. Total system failure is imminent unless you coordinate precise scaling, manual reboots, and an emergency rollback.
