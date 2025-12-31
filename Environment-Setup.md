This page will cover the setup of the development environment for the ESP32 and a setup of the initial project. For now, setup will involve the ESP-IDE.
# IDE install
In this setup, we are going to make use of the manufacturer provided IDE - ESP-IDE. Instructions are found [here for the Espressif-IDE.](https://docs.espressif.com/projects/espressif-ide/en/latest/)

It is highly recommended to review the whole procedure first and specifically review the [prerequisites](https://docs.espressif.com/projects/espressif-ide/en/latest/prerequisites.html)

Download and install the ESP-IDE from here: https://dl.espressif.com/dl/idf-eclipse-plugin/ide/Espressif-IDE-win32.win32.x86_64/latest

# IDF Install
The [setup instructions for the IDE](https://docs.espressif.com/projects/espressif-ide/en/latest/installation.html), direct the user to install the ESP-IDF framework via the IDF-EIM, which is the GUI tool to install IDF.

**Note** Older instances of python and git seems to cause IDF installation to fail. Best solution is to remove all old versions and fresh install Git and Python. Remember to perform frequent PC Restarts.

# Freenove Serial Driver
Freenove's specific carrier board uses the CH340 as their USB-Serial chip and driver installation can be found [here](https://docs.freenove.com/projects/fnk0046/en/latest/fnk0046/codes/C/Preface.html#ch340-importance)


# Initial Project (Hello World)
Following initial guide listed [here](https://docs.espressif.com/projects/espressif-ide/en/latest/startproject.html)


https://docs.espressif.com/projects/espressif-ide/en/latest/startproject.html

# Debugging 
It was found that the Freenove carrier board does not have jtag connected like the standard Dev Kits Espressif supplies. However, an external JTAG debugger can be connected via [Espressif's ESP-Prog board](https://www.amazon.com/dp/B08P3NM4QS?psc=1&smid=A3A5YFXZD4V4FI&ref_=chk_typ_imgToDp). More detailed information can be found in the foot notes below [^2]

# Troubleshooting:
[^1]: Issues with debugging config:  
> Open On-Chip Debugger v0.12.0-esp32-20251215 (2025-12-15-18:17)   
> Licensed under GNU GPL v2   
> For bug reports, read  
> 	http://openocd.org/doc/doxygen/bugs.html  
> DEPRECATED! use 'gdb port', not 'gdb_port'   
> DEPRECATED! use 'telnet port', not 'telnet_port'   
> DEPRECATED! use 'tcl port' not 'tcl_port'  
> invalid command name "program_esp_bins"  

[^2]: Debugging via Jtag
* https://git-scm.com/install/windows  
* https://www.reddit.com/r/esp32/comments/1cbuugf/issue_with_esp32s3_and_jtag_debugging_in_vs_code/
* https://www.youtube.com/watch?v=uq93H7T7cOQ
* https://docs.espressif.com/projects/esp-iot-solution/en/latest/hw-reference/ESP-Prog_guide.html

* https://www.python.org/
* https://github.com/espressif/openocd-esp32/wiki/Troubleshooting-FAQ
* C:\esp\v5.5.1\esp-idf\tools\tools.json