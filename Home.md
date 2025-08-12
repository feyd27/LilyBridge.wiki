![](https://github.com/feyd27/LilyBridge/blob/main/frontend/images/app-header.png)


# Lily-Bridge.online 

Lily Bridge is a research application designed to explore a simple but powerful question: Are blockchains ready for the Internet of Things (IoT)?

At the heart of our system is an ESP32 device, diligently measuring temperature data every minute. This data stream is the foundation of our experiment.

What Can You Do Here?

Observe Data: Watch the real-time feed of temperature readings as they arrive from our IoT device.
Become a Researcher: You have the power to select batches of this sensor data and permanently anchor them on one of two different distributed ledgers: IOTA Shimmer or Signum.
Analyze the Results: Once uploaded, you can dive into our global statistics page. There, we track key performance metrics like upload latency, data size, and transaction costs.

## System Architecture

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

## Data Flow
Sensor Data Publication: The ESP32 device reads the temperature and publishes this data (along with status or error messages) to specific topics on the MQTT Broker.

Message Ingestion: The Lily Bridge App Backend is subscribed to these MQTT topics. It receives the messages from the broker as they arrive.

Data Storage: The backend parses these messages and stores them in a central Database for temporary storage and display.

User Interaction: The Web Frontend allows the user to view the data stored in the database. When the user decides to upload a batch of data, they trigger an action via the frontend.

Blockchain Upload & Global Stats: The backend receives the upload request and sends the selected data to either the [IOTA Shimmer](https://explorer.shimmer.network/) network or the [Signum](https://signum.network/) mainnet. The performance metrics from every upload (like latency and cost) are recorded and aggregated on our global stats page, contributing to a collective research pool for all users to analyze.th:2px
    style G fill:#ed8936,stroke:#333,stroke-width:2px

