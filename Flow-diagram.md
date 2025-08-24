# Lily Bridge – System Architecture

```mermaid
flowchart LR
  %% Styles
  classDef cloud fill:#e8f3ff,stroke:#2b6cb0,stroke-width:1px,color:#1a365d;
  classDef app fill:#eefcf3,stroke:#2f855a,stroke-width:1px,color:#22543d;
  classDef edge fill:#fff7ed,stroke:#c05621,stroke-width:1px,color:#7b341e;
  classDef integ fill:#f5f3ff,stroke:#553c9a,stroke-width:1px,color:#44337a;
  classDef storage fill:#f0fff4,stroke:#2f855a,stroke-width:1px,color:#22543d;

  %% Edge / Device layer
  subgraph Edge_Device[Edge / Device]
    direction TB
    ESP["ESP32 + DS18B20\nCustom firmware"]:::edge
  end

  %% Cloud (DigitalOcean)
  subgraph DO[DigitalOcean Cloud]
    direction TB
    MOSQ["Mosquitto MQTT Broker\n(publish/subscribe)"]:::cloud
    MDB[("MongoDB Database\n(Managed DB)")]:::storage
  end

  %% Application layer
  subgraph App[Lily Bridge Application]
    direction TB
    LB_BE["Backend (Node.js/Express.js)\n• MQTT client (mqttService)\n• REST API (Swagger)\n• Auth (JWT + cookies)"]:::app
    LB_FE["Frontend (EJS templates + JS/HTML)\n• Views & layouts\n• Charts (Chart.js)"]:::app
  end

  %% Integrations
  subgraph Chains[External Integrations]
    direction TB
    IOTA["IOTA Tangle\n(data anchoring/upload)"]:::integ
    SIGNUM["Signum blockchain\n(data upload)"]:::integ
  end

  %% Users
  USER["End User (Browser)"]:::app

  %% Flows
  ESP -- "MQTT PUBLISH\n(temp readings)" --> MOSQ
  LB_BE -- "MQTT SUBSCRIBE\n(ingest readings)" --> MOSQ
  LB_BE -- "Persist telemetry" --> MDB
  USER -- "HTTPS (GET/POST)\nLogin, views, APIs" --> LB_BE
  LB_BE -- "Server‑rendered pages (EJS)\nJSON responses" --> USER
  LB_BE -- "Render data/graphs" --> LB_FE
  LB_FE -- "HTML/CSS/JS" --> USER
  LB_BE -- "On demand: upload/anchor data" --> IOTA
  LB_BE -- "On demand: upload data" --> SIGNUM

  %% Notes
  note right of LB_BE
    Validation, auth middleware,\nmessage purge routes, protected APIs
  end
```

---

## Legend

* **Edge / Device**: Custom ESP32 with DS18B20 periodically measures temperature and *publishes* MQTT messages.
* **DigitalOcean Cloud**: Mosquitto broker receives device messages; MongoDB stores processed/validated readings.
* **Lily Bridge Backend**: Express.js app subscribes to MQTT topics (via `mqttService`), exposes REST endpoints, handles auth (JWT), and writes to MongoDB.
* **Lily Bridge Frontend**: EJS templates generate server‑rendered pages; Chart.js visualizes telemetry.
* **Integrations**: From the backend, users can initiate uploads/anchoring of IoT data to **IOTA** and **Signum**.
* **User**: Interacts via a web browser over HTTPS to view dashboards and manage data.

### Key Protocols

* Device → Broker: **MQTT**
* Browser ↔ Backend: **HTTPS** (REST + server‑rendered EJS views)
* Backend ↔ Broker: **MQTT** (subscribe/consume)
* Backend ↔ Database: **MongoDB driver/Mongoose**
* Backend → IOTA/Signum: **SDK/API calls**

> Optional additions you can layer on the diagram if you want to expand it:
>
> * Add topics (e.g., `sensors/temperature/<deviceId>`), QoS levels, and retained messages.
> * Separate **public** vs **protected** API routes.
> * Show JWT issuance/verification and cookie handling.
> * Indicate DigitalOcean droplets/functions used to host the backend (if applicable).
