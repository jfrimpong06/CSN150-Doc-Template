# Cybersecurity : CSN150
Project: ESP32Cam Email Send

## Purpose
Using an esp32cam to take a photo and email it via SMTP Server.

## Links to documentation and tools

##### Video 1: 

##### Other Links: https://randomnerdtutorials.com/esp32-cam-send-photos-email/

##### AI GPTs used: Claude AI

## Steps I followed
1. In the Arduino IDE, go to Sketch > Include Library > Manage Libraries, search for ESP Mail Client and install the one by Mobizt.
2. Create a new Gmail account. In your Google Account, open Security and turn on 2-Step Verification.
3. Search for App Passwords, create one (for example, named ESP) and save the 16-character password.
4. Downloaded the sketch from https://randomnerdtutorials.com/esp32-cam-send-photos-email/.
5. Add your settings
6. Upload code. 


## Problems 

E (41113) esp_littlefs: ./managed_components/joltwallet__littlefs/src/littlefs/lfs.c:1383:error: Corrupted dir pair at {0x0, 0x1}
E (41115) esp_littlefs: mount failed,  (-84)
E (41119) esp_littlefs: Failed to initialize LittleFS
E (67030) esp_littlefs: mount failed,  (-84)
E (67034) esp_littlefs: Failed to initialize LittleFS
 Error, authentication failed
! E: authentication failed


## How i solved it
I pasted the error messages into claude AI, and it gave me the following corrections in the code,

LittleFS failed to mount(`Corrupted dir pair at {0x0, 0x1}`)
The storage partition could not be read as LittleFS. The fix was to include
`LittleFS.h` and call `LittleFS.begin(true)`, which formats the partition
if mounting fails.

  Authentication failed 
The sketch needed an App Password, not the normal account password. The fix
was to turn on 2-Step Verification for the sender account, then create the
password at https://myaccount.google.com/apppasswords.



## Final Report
This project was aimed at making an esp32cam take a photo and email it to a given email address through SMTP Server and after fix error in the original code, the project was successful.
