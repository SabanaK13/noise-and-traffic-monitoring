# Noise Threshold Examples

The two console captures below are from slide 24 of my internship presentation. They show the behavior of the noise-triggered decision logic in two example scenarios. The source of the example inputs is unconfirmed.

## Vyttila Junction — Above threshold

![Console output showing 97 dB, an alert, and 29 vehicles at Vyttila Junction](https://github.com/SabanaK13/noise-and-traffic-monitoring/blob/main/docs/Above_threshold.png)

The console displays **97 dB**, flags the noise level as above threshold, and prints a traffic payload with **29 vehicles**. The example breaks the total down into 8 small, 5 medium, and 16 large vehicles. The console reports the noise and traffic payloads as sent via LoRa.

## Marine Drive — Below threshold

![Console output showing 73 dB and skipped traffic collection at Marine Drive](https://github.com/SabanaK13/noise-and-traffic-monitoring/blob/main/docs/Below_thresold.png)

The console displays **73 dB** and reports that traffic data collection was skipped.

These captures document the two output paths. Microphone calibration, radar detection accuracy, over-the-air LoRa delivery, and energy savings remain unverified.
