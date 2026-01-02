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
It was found that the Freenove carrier board does not have jtag connected like the standard Dev Kits Espressif supplies. However, an external JTAG debugger can be connected via [Espressif's ESP-Prog board](https://www.amazon.com/dp/B08P3NM4QS?psc=1&smid=A3A5YFXZD4V4FI&ref_=chk_typ_imgToDp). More detailed information can be found in the below links:

* [Relevant Reddit comments](https://www.reddit.com/r/esp32/comments/1cbuugf/issue_with_esp32s3_and_jtag_debugging_in_vs_code/)
* [Yuri R ESP32 Debugging Video](https://www.youtube.com/watch?v=uq93H7T7cOQ)
* [Espressif's ESP-Prog Board Guide](https://docs.espressif.com/projects/esp-iot-solution/en/latest/hw-reference/ESP-Prog_guide.html)
* [Espressif's JTAG API Guide](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/jtag-debugging/index.html)
* [Open OpenOCD troubleshooting page](https://github.com/espressif/openocd-esp32/wiki/Troubleshooting-FAQ)

For this setup, we will continue with the Espressif's ESP-PROG external debugger. The following is a block diagram of the ESP-PROG board.
![](https://docs.espressif.com/projects/esp-iot-solution/en/latest/_images/block.png)

The pins must be wired as so:

| ESP-PROG JTAG Header| FREENOVE Carrier|
| ----------- | ----------- |
| 1 (3v3)| N/C|
| 2 (TMS)| GPIO 14|
| 3 (GND)| GND|
| 4 (TCK)| GPIO 13|
| 5 (N/C)| N/C|
| 6 (TDO)| GPIO 15|
| 7 (N/C)| N/C
| 8 (TDI)| GPIO 12|

*Note*: 
> We are leaving 3.3v on the ESP-PROG board disconnected due to the FREENOVE carrier board already supplying power via it's own USB port

Wire diagram taken from Yuri R's video:
<img width="1301" height="627" alt="image" src="https://github.com/user-attachments/assets/515e8265-120e-4998-8d9d-546a6c92de6f" />

Once connected, the drivers must be setup. As stated in Yuri's Video, we must replace the driver via the program [Zadig](https://zadig.akeo.ie/). Using Zadig, search for "Dual RS232-HS (Interface 0)' and replace with WinUSB. 

<img width="782" height="375" alt="image" src="https://github.com/user-attachments/assets/c2e998de-55f7-43c3-a490-e5760f19f604" />

Now inside Espressif-IDE, goto Run->Debug Configurations. Select the 'ESP-iDF GDB Open OCD Debugging -> hello_world debug. Then select close.

Open the Launch target selection menu:

<img width="746" height="38" alt="image" src="https://github.com/user-attachments/assets/f2f5686f-3f4a-47cf-88be-4fbeca67a2d3" />

And Select the ESP32 chip via ESP-PROG

<img width="511" height="459" alt="image" src="https://github.com/user-attachments/assets/b61f2da0-b66f-461f-a01c-17f50af581ca" />

Then Press the debug button and debug session will start. If this is the first time launched, it will ask the user about switching to the debug content, allow it. Once finished, it will halt on the first line, press the play button to start the program.

The Hello World example also has serial debugging via the USB-Serial connection on the FreeNOVE carrier board. If a terminal session is not already open, goto the tool bar and open a terminal:  
<img width="635" height="59" alt="image" src="https://github.com/user-attachments/assets/2cc7650c-6638-44d4-843a-6b2995efdcae" />  
<img width="309" height="308" alt="image" src="https://github.com/user-attachments/assets/9ee836ef-68f6-402f-a223-7bb055520e78" />  
<img width="586" height="375" alt="image" src="https://github.com/user-attachments/assets/2ebead43-7cbb-48b0-9857-090524229a5a" />  





#Other links:
* https://www.python.org/
* https://git-scm.com/install/windows  
* C:\esp\v5.5.1\esp-idf\tools\tools.json