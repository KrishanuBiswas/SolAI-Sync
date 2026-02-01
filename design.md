# Design Document: SolAI-Sync

## 1. System Architecture
The system follows an "Edge-to-Cloud" architecture:
* **The Edge (Hardware):** An ESP32 reads LDR sensor values and manages the motors. It uses an INA219 sensor to monitor power output.
* **The Cloud (Processing):** Data is sent via MQTT to **AWS IoT Core**. 
* **The Brain (AI):** If power output drops below a calculated threshold (based on current time and weather), a panel image is sent to **Amazon Rekognition** to confirm dust.
* **User Interface:** A web dashboard and a Hinglish-speaking AI bot powered by **Amazon Bedrock (Claude 3.5 Sonnet)**.

## 2. Workflow Logic
1. **Sleep Mode:** System starts at sunrise.
2. **Active Tracking:** Sensors find the brightest point; servos move the panel.
3. **Data Logging:** Power stats are sent to the cloud every 15 minutes.
4. **AI Check:** If (Current_Power < Theoretical_Power), the cleaning sequence is triggered.
5. **Manual Override:** Users can trigger cleaning via the app.

## 3. Tech Stack
* **Firmware:** C++/Arduino Framework.
* **Cloud Services:** AWS IoT, AWS Lambda (for logic), Amazon S3 (for images).
* **AI:** Amazon Bedrock, Amazon Rekognition.
