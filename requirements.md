# Project Requirements: SolAI-Sync

## 1. Functional Requirements
* **Solar Tracking:** System must track the sun's position using LDR sensors and adjust the panel angle via a Servo/Stepper motor to maintain >95% light incidence.
* **Autonomous Cleaning:** System must trigger a water-pump and wiper mechanism when AI detects a performance drop due to dust/soiling.
* **Cloud Connectivity:** Real-time transmission of voltage, current, and light intensity data to AWS IoT Core.
* **AI Dust Detection:** Integration with Amazon Rekognition to analyze panel images for dust or bird droppings.
* **Status Updates:** A "Hinglish" voice/text interface using Amazon Bedrock for local farmers to check system health.

## 2. Technical Requirements
* **Hardware:** ESP32 Microcontroller, Dual-axis Solar Tracker Kit, 12V Water Pump, Wiper Motor.
* **Cloud Platform:** AWS (IoT Core, S3, Bedrock, Rekognition).
* **Communication:** MQTT protocol for low-bandwidth rural connectivity.
* **Power Management:** Battery-backed system to ensure the tracker works even during low sunlight.
