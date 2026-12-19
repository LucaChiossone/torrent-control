# Torrent Control

[Open the control app](https://lucachiossone.github.io/torrent-control/)

A standalone Web Bluetooth app for the Torrent ESP32-C3 prototype. Open the live HTTPS address in **Bluefy on iPhone**, tap **Connect device**, and choose **Torrent-C3**. The matching ESP32 firmware must already be flashed.

## Controls

- Fan PWM percentage, independently of the LEDs.
- Individual RGB color for each of four NeoPixels, or all four together.
- Global LED brightness capped at 25% for the current 3.3V wiring.
- Combined presets that change fan and LED settings in one BLE command.
- Demo mode with no hardware writes.

GPIO3 drives fan PWM through the 2N3904 circuit; GPIO0 drives the NeoPixel data chain. Tach is disconnected. The percentage is a PWM command, not measured RPM or airflow. A zero-percent command may leave the fan spinning.

After a Bluetooth disconnect, the matching firmware holds the last applied outputs. Reconnecting reads the actual device settings before enabling controls. Power cycling resets the fan command to 50% and turns the LEDs off. The fan can briefly run at full speed during boot.

## Hosting

`index.html` contains the entire app: HTML, CSS and JavaScript, without external runtime dependencies. GitHub Pages publishes the **main** branch from **/ (root)**. `.nojekyll` keeps it a plain static site. Keep HTTPS enabled.

Update `index.html` on main to update the deployed app. GitHub Pages hosts the interface; the browser sends commands directly to a nearby ESP32 over BLE. There is no cloud device-control server.

## Prototype status

The web app passed 13 protocol/transport tests and 13 browser workflow checks with simulated BLE in its source project. Physical Bluefy/ESP32 tests are still required. The firmware build in the original workspace was blocked by a Windows compiler launch error, so no compiled firmware validation is claimed here.

This controller has no measured airflow, low-flow alarm, battery telemetry, authentication PIN or verified respiratory protection. Nearby compatible BLE clients can connect. Use one controlling browser at a time.
