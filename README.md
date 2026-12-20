# Cybersecurity : CSN150
Project: ESP32 Access Point

## Purpose
Creating an ESP32 WiFi Access Point

## Equipment
* [ESP32Cam](https://www.amazon.com/Aideepen-ESP32-CAM-Bluetooth-ESP32-CAM-MB-Arduino/dp/B08P2578LV/ref=sr_1_3?crid=4FY0ECFW0ZX7&keywords=ESP32+Cam&qid=1678902050&sprefix=esp32+cam%2Caps%2C240&sr=8-3)

* [USB Micro Data Cable](https://www.amazon.com/AmazonBasics-Male-Micro-Cable-Black/dp/B0711PVX6Z/ref=sr_1_1_sspa?keywords=micro+usb+data+cable&qid=1678902214&sprefix=Micro+USB+data+%2Caps%2C89&sr=8-1-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUFaU0NaUVZHU1RFUlAmZW5jcnlwdGVkSWQ9QTA3NTA4MDVFVERCS01HVlgxM1YmZW5jcnlwdGVkQWRJZD1BMDE4NTE1NTIwWUdONkdWSzU1M1Amd2lkZ2V0TmFtZT1zcF9hdGYmYWN0aW9uPWNsaWNrUmVkaXJlY3QmZG9Ob3RMb2dDbGljaz10cnVl)

## Links to documentation and tools

##### Video 1: 

##### Other Links: https://randomnerdtutorials.com/esp32-cam-access-point-ap-web-server/

##### AI GPTs used

## Steps I followed
1. In my Arduino IDE, I went to  File > Examples > ESP32 > Camera > CameraWebServer.
2. Customized the SSID and paswword.
3. In "setup()", delete these lines:
WiFi.begin(ssid, password);
while (WiFi.status() != WL_CONNECTED) {
  delay(500);
  Serial.print(".");
}
Serial.println("");
Serial.println("WiFi connected");
4. In their place, add:
WiFi.softAP(ssid, password);
5. Upload the code


## Problems and solution

No problems were encountered 

## How i solved it




## Final Report
The ESP32-CAM successfully created its own Wi-Fi network, which appeared in the list of available networks. After connecting, the camera web interface loaded at the default AP address (192.168.4.1) and displayed the live video stream. Resolution and image settings could be adjusted from the web page.
