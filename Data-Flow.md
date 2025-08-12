## Data Flow Explained:
Sensor Data Publication: The ESP32 device reads the temperature and publishes this data (along with status or error messages) to specific topics on the MQTT Broker.

Message Ingestion: The Lily Bridge App Backend is subscribed to these MQTT topics. It receives the messages from the broker as they arrive.

Data Storage: The backend parses these messages and stores them in a central Database for temporary storage and display.

User Interaction: The Web Frontend allows the user to view the data stored in the database. When the user decides to upload a batch of data, they trigger an action via the frontend.

Blockchain Upload & Global Stats: The backend receives the upload request and sends the selected data to either the [IOTA Shimmer](https://explorer.shimmer.network/) network or the [Signum](https://signum.network/) mainnet. The performance metrics from every upload (like latency and cost) are recorded and aggregated on our global stats page, contributing to a collective research pool for all users to analyze.