OTA = Over the Air = Programming your ESP32 via Wireless.  
  
If you like to use OTA you need to add valid Wireless Credentials to your Arduino File `cred.h`before  
you upload the OTA enabled Program to your tty2oled's ESP32.  
See: https://github.com/venice1200/MiSTer_tty2oled/blob/main/MiSTer_SSD1322_USB_Testing/cred.h#L6  
    
Once you programmed the tty2oled's ESP32 with OTA enabled Code you can program your ESP Over the Air.  
  
To enable the OTA Mode you need to send the Command `"CMDENOTA"` to the ESP32.  
Run `echo "CMDENOTA" > /dev/ttyUSB0` via SSH or CLI for this.  
❗ If you like to stop OTA, Reset your ESP or run `echo "CMDRESET" > /dev/ttyUSB0` ❗  
  
After you sent the `"CMDENOTA"` command you should see...  
![OTA02](https://github.com/venice1200/MiSTer_tty2oled/blob/main/Pictures/HowTo/tty2oled_arduino_14_BasicOTA_02.jpg)  
  
...and after your ESP ist connected to your Wireless Network, the Display should show the connection.  
![OTA03](https://github.com/venice1200/MiSTer_tty2oled/blob/main/Pictures/HowTo/tty2oled_arduino_14_BasicOTA_03.jpg)  
  
If the ESP is in OTA Mode you should see an new connection Port within the Arduino IDE.  
Choose this Port and start the transfer.  
![OTA01](https://github.com/venice1200/MiSTer_tty2oled/blob/main/Pictures/HowTo/tty2oled_arduino_14_BasicOTA_01.jpg)  
  
If you transfer the program you should see a lot of red "Uploading" dots...  
![OTA06](https://github.com/venice1200/MiSTer_tty2oled/blob/main/Pictures/HowTo/tty2oled_arduino_14_BasicOTA_06.jpg)  
  
The tty2oled Display should show the Progress...  
![OTA04](https://github.com/venice1200/MiSTer_tty2oled/blob/main/Pictures/HowTo/tty2oled_arduino_14_BasicOTA_04.jpg)  
  
...and the ESP reboots after the transfer is finished.  
![OTA05](https://github.com/venice1200/MiSTer_tty2oled/blob/main/Pictures/HowTo/tty2oled_arduino_14_BasicOTA_05.jpg)  
  
Done 😃  

