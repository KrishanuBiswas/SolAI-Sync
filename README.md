# ☀️ SolAI-Sync: Rural Solar Optimization

**SolAI-Sync** is an AI-driven autonomous solar tracking and self-cleaning system designed to empower rural India by maximizing solar efficiency.

## 🚀 Key Features
* **AI-Vision Cleaning:** Uses Amazon Rekognition to detect dust/soiling.
* **Smart Tracking:** Dual-axis tracking for 25%+ energy gain.
* **Hinglish Assistant:** An Amazon Bedrock-powered voice bot for local farmers.

## 🛠️ Project Structure
* `requirements.md`: Detailed functional and technical needs.
* `design.md`: System architecture and AWS integration workflow.

*Developed for the AI for Bharat Hackathon 2026.*
### 📊 System Flow
```mermaid
graph TD
    A[Solar Panel + LDR Sensors] --> B[ESP32 Microcontroller]
    B --> C{Power Drop?}
    C -- Yes --> D[AWS Rekognition: Check for Dust]
    D -- Dust Found --> E[Trigger Cleaning Pump]
    C -- No --> F[Continue Tracking Sun]
    B --> G[AWS Bedrock: Hinglish Health Report]
## ☁️ AWS Services Used
* **AWS IoT Core:** For secure, real-time data ingestion from the ESP32.
* **Amazon Rekognition:** For AI-powered visual inspection of solar panel soiling.
* **Amazon Bedrock:** To power the "Hinglish" voice assistant for rural accessibility.
* **Amazon S3:** For archiving daily panel health images.
