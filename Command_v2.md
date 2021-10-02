## New Command Mode (Adafruit GFX Library)  
If normally a value is sent from the MiSTer to the Display it's the **Corename**.  
To be able to send "other Data" to the Display we added the "Command Mode".  
The "Command Mode" Command's can be used outside the tty2oled script as well (ssh,cli).  
  
The new Command Mode **don't need an leading "att"** to be sent. Every needed Parameter is included with the command.  
The only Command which needs additional Data sent after the Command is the Command for **Corechange**.  
  
❗ The Serial Interface on the Host must be correctly configured before you can use the "Command-Mode". ❗  
  
For the examples it's assumed that the MiSTer's Interface for tty2oled is **/dev/ttyUSB0**.
  