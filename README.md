# Noise Pollution and Traffic Monitoring System

I worked on this project during my summer internship at Cochin University of Science and Technology (CUSAT) from July to September 2025. The internship was sponsored by IIT Palakkad Technology IHub Foundation (IPTIF).

## System design

The proposed system continuously monitors ambient noise and uses a threshold to decide when to collect traffic data with radar. The goal is to reduce how often the radar runs.

| Component | Role |
| --- | --- |
| ESP32 | Reads the microphone and applies the noise threshold |
| INMP441 MEMS microphone | Sends digital audio samples to the ESP32 over I²S |
| TI IWR6843AOPEVM mmWave radar | Collects traffic detections when triggered. The interface design uses UART and GPIO. |
| RFM95W LoRa module | Provides the wireless link in the system design and connects to the ESP32 over SPI |

## Documented behavior

The internship presentation shows two example outputs. In the above-threshold case, the system triggers traffic collection. In the below-threshold case, it skips collection. The input source for those examples is unconfirmed. Field performance and energy savings remain unverified.

## Repository contents

- [System design](docs/system-design.md) — block diagram, signal paths, and circuit interfaces.
- [Noise threshold examples](docs/example-outputs.md) — console captures of the above-threshold and below-threshold cases.
