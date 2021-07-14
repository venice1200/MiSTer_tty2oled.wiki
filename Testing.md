### Using the tty2oled script with Command Line Parameter   
* Parameter 1: **/dev/ttyUSBx** Device 
* Parameter 2: **Baudrate** (Standard 115200)  
* Parameter 3: **SD** or **USB** Mode 

    
Examples: 
* /usr/bin/tty2oled /dev/ttyUSB1 
* /usr/bin/tty2oled /dev/ttyUSB0 921600  
* /usr/bin/tty2oled /dev/ttyUSB2 921600 SD  
  
  
### Test Display with Arduino' Serial Console
You can easily test your Display by sending text from the Arduino's Serial console to the connected Display.  
Set the Console to ~~9600~~ ~~57600~~ 115200 baud with LineFeed (Newline) `\n` activated.  
  
Just type in the Core's name like llander, C64 or SNES or one of the specials below and send it.  
  
The following Text-Commands have special functions:  
| Text | Function |
| :--- | :--- |
| <Corename> | Show Corename or Picture (**Standard & SD Version only**) |
| cls | Clear Display |
| sorg | Show Display's Power-On Text |
| bye | Show Sorgelig's Icon :smiley: |
| MENU | Show MiSTer Logo (with randomly picked Effect, **SD Version only**)  |
| MENU0..MENU11 | Show the MiSTer Logo with some Effect, **SD Version only** |  
  
![Open Serial Monitor](https://github.com/venice1200/MiSTer_tty2oled/blob/main/Pictures/SerialMonitor_Open.png)  
![Use Serial Monitor](https://github.com/venice1200/MiSTer_tty2oled/blob/main/Pictures/SerialMonitor_1.png)  
