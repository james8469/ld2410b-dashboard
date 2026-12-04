# LD2410B Bluetooth Dashboard

A single web page that connects straight to an HLK LD2410B mmWave presence sensor over Bluetooth
(Web Bluetooth): no HLKRadarTool app, no Arduino.

- Live presence, moving/still target distance and energy
- Distance over the last 60 seconds
- Per-gate energy with thresholds (engineering mode)
- Change max range, "no one" delay and per-gate sensitivity
- Record every report and download it as CSV

## Use
1. Open the page in **Chrome or Edge** (Windows, Android, macOS). iPhone: use the Bluefy browser.
2. Power the sensor and close the HLKRadarTool app (only one Bluetooth connection at a time).
3. Press **Connect sensor** and pick `HLK-LD2410…`.

The default Bluetooth password is `HiLink`. Press **Demo data** to try the page without a sensor.
