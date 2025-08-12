The Lily Bridge IoT Device
The data at the heart of this project originates from a custom-built IoT device designed for reliability and precision.

The Core Components: The device is powered by an ESP32, a powerful and versatile microcontroller. It gathers temperature data using a DS18B20 digital sensor, which is known for its accuracy. The sensor communicates with the ESP32 over a 1-Wire bus and provides readings in Celsius.

<img width="1004" height="803" alt="image" src="https://github.com/user-attachments/assets/86844581-ec42-4bf1-b04d-2069a542e9f9" />


Data and Precision: Every minute, the device takes a new temperature reading. The DS18B20 sensor offers a high resolution of between 9 and 12 bits, ensuring that the data captured is precise and suitable for detailed analysis.

Accurate Timestamping: To ensure every reading is accurately timed, the device synchronizes with a Network Time Protocol (NTP) server to get the precise Coordinated Universal Time (UTC). In the rare event that the NTP server is unreachable, the device prioritizes data integrity; it will send a specific error message to the broker and skip the temperature reading for that minute to avoid publishing data with an incorrect timestamp.

System Status & Connectivity: To provide real-time feedback on the device's operational state, the system sends a status message every minute. This message contains crucial information about its WiFi connection and its connectivity to the MQTT broker. The Lily Bridge user interface displays this latest status, giving users a clear and immediate indication of whether the IoT device is online and actively communicating.

Error Handling: In addition to status updates, the device is also designed to report failures gracefully. If an issue prevents the creation of a valid sensor message—most commonly an inability to connect to the NTP server—the device will not send incomplete data. Instead, it sends a specific error message to the broker. The Lily Bridge application logs these errors, timestamping them upon arrival, which helps in diagnosing connectivity issues or other potential problems with the IoT device.

Data Management & Cleanup: To help maintain a clean dataset, the Lily Bridge application allows users to manually select and delete individual messages—whether they are sensor readings, status updates, or error logs. This feature is useful for removing duplicate entries or clearing out old, irrelevant data like outdated status messages. In addition to manual controls, the application's administrators perform periodic cleanups of the database to ensure optimal performance for all users.