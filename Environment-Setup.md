This page will cover the setup of the development environment for the ESP32 and a setup of the initial project. For now, setup will involve the ESP-IDE.
# IDE install
Downloaded and installed the ESP-IDE from here: https://dl.espressif.com/dl/idf-eclipse-plugin/ide/Espressif-IDE-win32.win32.x86_64/latest


# IDF Install
Using the install directions from [here](https://docs.espressif.com/projects/espressif-ide/en/latest/installation.html), wants the user to use the IDF-EIM, which is the GUI tool to install IDF.
Ran into a variety of issues that had to dig into log files to determine what was wrong. Ultimately, I had to completely remove old instances of python and reinstall the newest version. Additionally, had to update git and restart PC a few times. 

https://git-scm.com/install/windows 

https://www.python.org/


Issues with debugging config:
Open On-Chip Debugger v0.12.0-esp32-20251215 (2025-12-15-18:17)
Licensed under GNU GPL v2
For bug reports, read
	http://openocd.org/doc/doxygen/bugs.html
DEPRECATED! use 'gdb port', not 'gdb_port'
DEPRECATED! use 'telnet port', not 'telnet_port'
DEPRECATED! use 'tcl port' not 'tcl_port'
invalid command name "program_esp_bins"

For some reason my v5.5.1 idf was pointing to v0.12.0-esp32-20250707 but my environment variable was pointed at v0.12.0-esp32-20251215

C:\esp\v5.5.1\esp-idf\tools\tools.json

# Initial Project (Hello World)
Following initial guide listed [here](https://docs.espressif.com/projects/espressif-ide/en/latest/startproject.html)


https://docs.espressif.com/projects/espressif-ide/en/latest/startproject.html