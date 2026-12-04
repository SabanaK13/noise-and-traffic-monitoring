# System Design

The proposed monitoring node uses ambient noise to decide when to collect traffic data. The ESP32 continuously reads the INMP441 microphone and compares the estimated noise level with a configured threshold. When that threshold is exceeded, the node requests traffic sensing from the radar and prepares the corresponding output for transmission.

```mermaid
flowchart LR
    Mic["INMP441 microphone"] -->|"I2S audio"| ESP["ESP32"]
    ESP -->|"Trigger when noise exceeds threshold"| Radar["TI IWR6843AOPEVM radar"]
    Radar -->|"UART detection data"| ESP
    ESP -->|"SPI"| LoRa["RFM95W LoRa transceiver"]
```

## Circuit interfaces

| Link | How it works |
| --- | --- |
| INMP441 to ESP32 over I²S | The ESP32 supplies the word-select and bit-clock signals. The microphone sends digital audio samples back on its serial data line. |
| ESP32 to radar over UART and GPIO | The design crosses each module's UART transmit line to the other's receive line. A separate GPIO signal is proposed for triggering radar sensing. |
| ESP32 to RFM95W over SPI | The ESP32 uses MOSI to send data to the transceiver, MISO to read data, SCK to clock transfers, and NSS to select the radio. The design also specifies a reset line. |

The report lists ESP32 GPIO 14 for both the microphone's I²S clock and the radio reset. The final pin map needs to resolve that conflict before the circuit can be wired from the report. The original source files would also be needed to confirm the radar trigger configuration.

## Source

Internship report, Sections 4–6, including Figure 6 (block diagram), Figure 7 (circuit), and Figure 8 (flowchart). See [example outputs](example-outputs.md) for both threshold cases shown in the presentation.
