| File/Folder | on MiSTer | Description |
| :--- | :--- | :--- |
| update_tty2oled.sh | /media/fat/Scripts | 💥 The Main Installer/Updater Script 💥|
| update_tty2oled_script.sh |  | Second-Phase Install/Update Script, is downloaded just in time |
| tty2oled.ini | /media/fat/Scripts | INI File with variables and options|
| S60tty2oled [1] | /etc/init.d/ | Starter Script, must be placed in folder |
| tty2oled [1] | /usr/bin/ | Communication Script, must be placed in folder |
| MiSTer_SSD1322 | | [**Deprecated**] The Standard Arduino Project containing the `.ino` and `.h` file(s) |
| MiSTer_SSD1322_SD | | The Arduino Project "SD-Version" containing the `.ino` and `.h` file(s) |
| MiSTer_SSD1322_USB | | The Arduino Project "USB-Version" containing the `.ino` and `.h` file(s) |
| Pictures | | Just Pictures :smiley: |
| Pictures/BMP | | Template-Pictures |
| Pictures/XBM | /media/fat/tty2oled |XBM Logos/Pictures (Foldername changed from XBM_SD) |  
| Pictures/XBM_Text | /media/fat/tty2oled | XBM Logos/Pictures Text-Based |  
| Pictures/XBM_US | /media/fat/tty2oled | XBM Logos/Pictures US-Versions |  
| Pictures/XBM_ZIPs | | XBM Logos/Pictures Alternative Versions/Special Editions |  
| PCBs_and_Cases | | KiCad & Gerber files for PCB's and STL/OpenSCAD files for Case(s) (see subfolders) | 
| translation_picture_core.md | | **File deleted**, but content moved to the Wiki |
  
**Notes:**  
[1] Do not forget to make the two Scripts executable after copying them to the MiSTer. Use `chmod +x [scriptname]` for this.