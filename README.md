# ESP32-CAM Surveillance Car

Arduino sketch for an ESP32-CAM (AI Thinker) Wi-Fi surveillance car with L298N / HW-130 motor driver control and live grayscale MJPEG video streaming.

## Webserver Links

- **Control Webserver**: [http://192.168.4.1](http://192.168.4.1)
- **Video Stream**: [http://192.168.4.1:81/stream](http://192.168.4.1:81/stream)

## Wi-Fi Hotspot Credentials

- **SSID**: `ESP32-CAM-Car`
- **Password**: `12345678`

## Pin Configuration

- **Motor Driver (L298N / HW-130)**: `IN1=12`, `IN2=13`, `IN3=14`, `IN4=15`
- **Camera**: ESP32-CAM AI Thinker pinout (`PIXFORMAT_GRAYSCALE`, `FRAMESIZE_CIF` 352x288)

## Files

- `esp32_cam_car.ino` — Main ESP32-CAM firmware
