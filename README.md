# Industrial SCADA / MES — Live Technical Demo

🔗 **[Launch Interactive Live Demo](https://lukssrossi.github.io/scada-industrial-demo/)**

An anonymized, interactive 4-screen **SCADA / MES / MRP** web demonstration modeled after a production plant-floor architecture built on **Node-RED / FlowFuse**, **Vue 3**, **Microsoft SQL Server**, and **InfluxDB**. All data shown in the live GitHub Pages demo is 100% client-side simulated.

---

## Purdue Reference Architecture (Levels 0–4)

```mermaid
flowchart LR
    L01["L0/L1 Field\nDelta & Fatek PLCs\n14+ Industrial Machines"] -->|OPC UA / Modbus / RS-485 / UDP| L2["L2 Control & Edge\nHMI + Modular Node-RED / FlowFuse\nFault & Reconnect Handling"]
    L2 -->|Normalized Events| L3["L3 MES & Data\nSQL Server (Lot Traceability, RBAC)\nInfluxDB (Time-Series Telemetry)"]
    L3 -->|Vue 3 / Dashboard| UI["Plant Operators & Supervisors\nLive SCADA · MRP · History · Summary"]
    L3 -->|Idempotent REST API Sync| L4["L4 Enterprise\nERP Audit & Sync (Finnegans)"]
```

---

## Architecture & Engineering Trade-offs

- **Modular Flow Separation by Domain:** Flows are separated by responsibility (machine acquisition, alarm/fault handling, MRP scheduling, maintenance/CMMS, and ERP sync) rather than monolithic flows, enabling safe updates without halting plant telemetry.
- **Dual Persistence (Relational + Time-Series):** Operational transactions, lot traceability, and Role-Based Access Control (**RBAC**) live in normalized **Microsoft SQL Server** tables, while high-frequency sensor and cycle telemetry is routed to **InfluxDB**.
- **In-House Cost Control:** Built on open standards (**Node-RED / FlowFuse**, **OPC UA**, **Modbus**) to eliminate recurring per-tag and per-seat licensing fees typical of proprietary SCADA suites.
- **Fault Tolerance & Decoupled ERP Sync:** Plant-floor acquisition keeps operating locally if upstream ERP endpoints are unreachable, queuing audit events for retry.

---

## Sample Telemetry Payload

```json
{
  "timestamp": "2026-12-08T14:32:10Z",
  "machine_id": "PRESS-04",
  "protocol": "OPC-UA",
  "state": "RUNNING",
  "work_order": "WO-2026-1148",
  "lot_id": "LOT-8842-A",
  "cycle_count": 412,
  "rate_per_min": 18.4,
  "furnace_temp_c": 412.6,
  "alarm_code": 0
}
```

---

## Demo Screens

1. **01 · Live SCADA Dashboard** — Real-time status cards across 15 simulated industrial machines (cycle rate, active product, daily output, quality & maintenance actions).
2. **02 · Production Planning & MRP** — Monthly scheduling calendar, daily production by work center, and MRP target tracking.
3. **03 · Production History & Logs** — Multi-filter historical audit table across products, machines, and KPIs.
4. **04 · Executive Production Summary** — Daily/multi-date reconciliation (`Logged`, `Pending`, `Voided`) and monthly target progress.

---

## Author

**Lucas Rossi González** — Industrial Automation & IIoT Engineer (OT/IT)  
[LinkedIn](https://www.linkedin.com/in/lucasrossigonzalez/) · [GitHub](https://github.com/lukssrossi) · `lucas.rossi@outlook.com.ar`
