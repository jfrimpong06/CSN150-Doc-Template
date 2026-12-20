# Cybersecurity : CSN150
Project: ESP32 CAMERA SETUP

## Purpose
Set up ESP32 camera. 

## Equipment
* [ESP32Cam](https://www.amazon.com/Aideepen-ESP32-CAM-Bluetooth-ESP32-CAM-MB-Arduino/dp/B08P2578LV/ref=sr_1_3?crid=4FY0ECFW0ZX7&keywords=ESP32+Cam&qid=1678902050&sprefix=esp32+cam%2Caps%2C240&sr=8-3)

* [USB Micro Data Cable](https://www.amazon.com/AmazonBasics-Male-Micro-Cable-Black/dp/B0711PVX6Z/ref=sr_1_1_sspa?keywords=micro+usb+data+cable&qid=1678902214&sprefix=Micro+USB+data+%2Caps%2C89&sr=8-1-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUFaU0NaUVZHU1RFUlAmZW5jcnlwdGVkSWQ9QTA3NTA4MDVFVERCS01HVlgxM1YmZW5jcnlwdGVkQWRJZD1BMDE4NTE1NTIwWUdONkdWSzU1M1Amd2lkZ2V0TmFtZT1zcF9hdGYmYWN0aW9uPWNsaWNrUmVkaXJlY3QmZG9Ob3RMb2dDbGljaz10cnVl)

## Links to documentation and tools

##### Video 1: https://www.youtube.com/watch?v=4inE-n6kXSE&t=284s

##### Other Links: 

##### AI GPTs used

## Steps I followed
1. Downloaded arduino IDE.
2. Downloaded usb driver for the ESP32 (CH341).
3. Configured board, selected  Ai thinker and chose port(USB).
4. Clicked on "Files", expanded on "Example" list.
   Selected "ESP32", expanded "Camera" option and selected " CameraWebServer".
5. Commented out " #define CAMERA_MODEL_ESP_EYE  // Has PSRAM"
6. Uncommented " #define CAMERA_MODEL_AI_THINKER // Has PSRAM"
7. Input my router SSID and password into code.
8. Uploaded code.


## Problems and solution
E (54) sccb-ng: SCCB_Read addr phase failed addr:0x30, reg:0x0a, ret:259
E (56) camera: Detected camera not supported.
E (56) camera: Camera probe failed with error 0x106(ESP_ERR_NOT_SUPPORTED)
Camera init failed with error 0x106


## How i solved it
1. I pasted the error message into claude ai and it suggested multiple solutions.
2. I changed the usb port and it worked. 





## Final Report
