Lily-Bridge.online 2025

```mermaid
graph TD
    subgraph "IoT Device"
        A[<i class="fa fa-thermometer-half"></i> ESP32 w/ Temp Sensor]
    end
    
    subgraph "Cloud Infrastructure"
        B[<i class="fa fa-server"></i> MQTT Broker]
    end

    subgraph "Lily Bridge Application"
        C[<i class="fa fa-cogs"></i> App Backend]
        D[<i class="fa fa-database"></i> Database]
        E[<i class="fa fa-desktop"></i> Web Frontend]

        C -- Stores Data --> D
        E -- Reads Data / Initiates Upload --> C
    end

    subgraph "Distributed Ledgers"
        F[<i class="fa fa-link"></i> IOTA Shimmer]
        G[<i class="fa fa-cube"></i> Signum]
    end

    A -- "Publishes Temp, Status, Errors" --> B
    B -- "Pushes Messages" --> C
    C -- "Uploads Data" --> F
    C -- "Uploads Data" --> G

    style A fill:#9f7aea,stroke:#333,stroke-width:2px
    style B fill:#4299e1,stroke:#333,stroke-width:2px
    style C fill:#48bb78,stroke:#333,stroke-width:2px
    style D fill:#48bb78,stroke:#333,stroke-width:2px
    style E fill:#48bb78,stroke:#333,stroke-width:2px
    style F fill:#ed8936,stroke:#333,stroke-width:2px
    style G fill:#ed8936,stroke:#333,stroke-width:2px