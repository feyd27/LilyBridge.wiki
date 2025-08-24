flowchart LR

  %% Groups
  subgraph Edge_Device[Edge / Device]
    ESP["ESP32 + DS18B20\nPrilagođeni firmver"]
  end

  subgraph DO[DigitalOcean Cloud]
    MOSQ["Mosquitto MQTT broker"]
    MDB[("(MongoDB)")]
  end

  subgraph App[Lily Bridge Application]
    BE["Backend (Node.js / Express.js)\n• MQTT klijent\n• REST API (Swagger)\n• Auth (JWT)"]
    FE["Frontend (EJS + JS/HTML)\n• Server-renderovani prikazi\n• Grafici / dashboardi"]
  end

  subgraph Chains[Integrations]
    IOTA["IOTA Tangle"]
    SIGNUM["Signum blockchain"]
  end

  USER["End User (Browser)"]

  %% Flows
  ESP -->|"MQTT publish (temperature)"| MOSQ
  BE -->|"MQTT subscribe / ingest"| MOSQ
  BE -->|"Persist telemetry"| MDB

  USER -->|"HTTPS (GET/POST)"| BE
  BE -->|"EJS views / JSON"| USER

  BE -->|"Upload / anchor data"| IOTA
  BE -->|"Upload data"| SIGNUM

  %% “Note” as a regular node (flowcharts don’t support 'note right of')
  N1["Validation, auth middleware,\nmessage purge routes,\nprotected APIs"]
  BE --- N1
