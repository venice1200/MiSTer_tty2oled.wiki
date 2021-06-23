| File/Folder | Description |
| :--- | :--- |
| update_tty2oled.sh | 💥 The Main Installer/Updater Script 💥, must be placed in folder `/media/fat/Scripts` on the **MiSTer** |
| update_tty2oled_script.sh | Second-Phase Install/Update Script which does the Update Magic, is downloaded just in time |
| tty2oled.ini | INI File with variables and options, **must** be placed in folder `/media/fat/Scripts` on the **MiSTer** |
| S60tty2oled [1] | Starter Script, must be placed in folder `/etc/init.d/` on the **MiSTer** |
| tty2oled [1] | Communication Script, must be placed in folder `/usr/bin/` on the **MiSTer** |
| MiSTer_SSD1322 | [**Deprecated**] The Standard Arduino Project containing the `.ino` and `.h` file(s) |
| MiSTer_SSD1322_SD | The Arduino Project "SD-Version" containing the `.ino` and `.h` file(s) |
| MiSTer_SSD1322_USB | The Arduino Project "USB-Version" containing the `.ino` and `.h` file(s) |
| Pictures | Just Pictures :smiley: |
| Pictures/BMP | Template-Pictures |
| Pictures/XBM | XBM Logos/Pictures (Foldername changed from XBM_SD) |  
| Pictures/XBM_Alternative | Some Alternative XBM Logos/Pictures |  
| Pictures/XBM_Text | XBM Logos/Pictures Text-Based |  
| Pictures/XBM_US | XBM Logos/Pictures US-Versions |  
| Pictures/XBM_ZIPs | XBM Logos/Pictures Alternative Versions/Special Editions |  
| PCBs_and_Cases | KiCad & Gerber files for PCB's and STL/OpenSCAD files for Case(s) (see subfolders) | 
| translation_picture_core.md | **File deleted**, but content moved to the Wiki |
  
**Notes:**  
[1]  
Do not forget to make the two Scripts executable after copying them to the MiSTer.  
Use `chmod +x [scriptname]` for this.