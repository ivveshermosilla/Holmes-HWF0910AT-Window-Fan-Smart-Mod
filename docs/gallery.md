# Project Gallery

Only representative images are included. The source set remains private because
raw phone images contained location metadata and Live Photo companions. Public
derivatives were auto-oriented, resized, and stripped of metadata.

## Condition And Investigation

![Condition as received](../assets/photos/01-condition-as-received.jpg)

**Condition as received, before service.** The fan was operational but had
accumulated dust and lint during extended airflow duty, as window fans normally
do. The condition was documented before disassembly rather than concealed.

![Original internals](../assets/photos/02-original-internals.jpg)

Original internal layout before replacement of the non-isolated controller.

![Reverse-engineering measurement](../assets/photos/04-reverse-engineering-measurement.jpg)

Tracing and measuring the existing control paths before assigning GPIO roles.

![Indicator board](../assets/photos/05-indicator-board-layout.jpg)

The original seven-position indicator layout informed the final LOW/temperature/
HIGH order and the digital representation in the PWA.

## Smart Mod Integration

![Controller assembly](../assets/photos/06-controller-board-assembly.jpg)

Low-voltage controller assembly during integration.

![Completed ESP32-S3 controller](../assets/photos/07-esp32s3-controller-complete.jpg)

Completed ESP32-S3 controller before final installation.

![Controller installed](../assets/photos/08-controller-installed.jpg)

Controller installed in the fan enclosure.

## Final Condition After Service

![Front after service](../assets/photos/09-front-after-service.jpg)

Front view after service and integration.

![Rear after service](../assets/photos/10-rear-after-service.jpg)

Rear view after service. The before/after comparison records the improvement
without presenting normal accumulated dust as the owner's living conditions.

## Application

These screenshots show the LittleFS UI v10 in a browser with demonstration
data. The network name and example addresses are for documentation.

![Desktop Home](../assets/screenshots/desktop-home.png)

Desktop Home with direct ON HI, ON LOW, and OFF controls and LOW active.

![Desktop System](../assets/screenshots/desktop-system.png)

System diagnostics and separate firmware and LittleFS OTA controls.

![Mobile Home](../assets/screenshots/mobile-home.png)

Mobile Home with the three power controls above Sync, theme, and language.

![Mobile schedule](../assets/screenshots/mobile-schedule.png)

Daily schedule and native-style 12-hour time wheels.
