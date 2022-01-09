### General
I tested an USB (-Serial) connection between an Arduino and the MiSTer (not MiSTer's [User Port (Serial IO)](https://github.com/MiSTer-devel/Main_MiSTer/wiki/User-Port-(Serial-IO)))  
as this is an standard communication feature on Arduino's and easy to use.  
And USB Ports are available for most of the MiSTer users is some way.  
My ATMega 1284 with an FTDI Serial Adapter was sucessfully detected as `/dev/ttyUSB0` by the MiSTer.  
Later I used an ESP32 with an CP21xx Chip because of storage and speed.  
My actual Display is an 2.8" SSD1322-OLED with 256x64 Pixel  
connected via SPI to the TTGO-T8 v1.7.1 ESP32 MCU.  
  
![tty2oled connection](https://github.com/venice1200/MiSTer_tty2oled/blob/main/Pictures/OLED_Connection.jpg?raw=true)  
  
### Arduino 
For the Arduino Code you need to add this Library https://github.com/olikraus/u8g2 to your Arduino System.  
This Library needs the pictures in [XBM](https://en.wikipedia.org/wiki/X_BitMap) Format.  
I use [Krita](https://krita.org/), [Gimp](https://www.gimp.org/) or [ImageMagick](https://imagemagick.org/index.php) `magick convert <source.ext> <target.xbm>` for converting.  
Just open your **B/W Picture** file and save it as XBM. See the Arduino Code [`logo.h`](https://github.com/venice1200/MiSTer_tty2oled/blob/main/MiSTer_SSD1322/logo.h) file for details.  
The included XBM Pictures are converted to the size of 256x64 Pixel.  
The Arduino Code can be easily adapted to other Displays, Display-Libraries or Arduino's.  

### MiSTer  
On the MiSTer you need two scripts and the INI Files `tty2oled-user.ini` and `tty2oled-system.ini`.  
The first script `S60tty2oled` (in /media/fat/tty2oled/) is an starter script  
for the Daemon script `tty2oled.sh` (in /media/fat/tty2oled/) which handles  
the communication to the Arduino via the USB-Serial **tty** device.  
After copying the two scripts to the MiSTer make them executable using **chmod +x [scriptname]**.  
The ini files must be copied to `/media/fat/tty2oled/`.  
  
Bute the very easiest way to do the tty2oled setup on the MiSTer is to use the **"Updater"**.  
Go to [[MiSTer Installation & Update|Installation]].  
