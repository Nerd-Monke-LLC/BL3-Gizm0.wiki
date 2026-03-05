# Understanding the Bluetooth example
Freenove's example of [Bluetooth Passthrough](https://docs.freenove.com/projects/fnk0046/en/latest/fnk0046/codes/C/27_Bluetooth.html#project-20-1-bluetooth-passthrough) is written using the Arduino 'Bluetooth Serial' library and thus, heavily abstracted.

Under ESD-IDF, the Bluetooth options are found in the SDKconfig vs the idf components (like the I2C component).

If we look at the Bluetooth settings found in the SDKconfig, we can see there are a lot of options available:
<img width="780" alt="image" src="https://github.com/user-attachments/assets/a17df6dc-bebb-42f4-bbff-2a23228a04ad" />
<img width="480" alt="image" src="https://github.com/user-attachments/assets/816b422c-f5a6-43a2-87cc-d2e804fcf8e3" />

To get an ideal of what Bluetooth features are being used for this library, need to explore the [Arduino Bluetooth Serial Library](https://github.com/espressif/arduino-esp32/blob/master/libraries/BluetoothSerial/src/BluetoothSerial.cpp).

While exploring the [Arduino Bluetooth Serial Library](https://github.com/espressif/arduino-esp32/blob/master/libraries/BluetoothSerial/src/BluetoothSerial.cpp), I found references to Serial Port Protocol (SPP)

# Working Example
While looking for more information about the Serial Port Protocol (SPP), I found the following resources:
* [Online example using SPP API](https://esp32tutorials.com/esp32-esp-idf-bluetooth-classic/) and the [GitHub Example](https://github.com/ESP32Tutorials/esp32-bluetooth-classic-esp-idf/blob/main/main/main.c)
* [Espressif IDF API Refrence for SPP](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/bluetooth/esp_spp.html) and [An SPP Example](https://github.com/espressif/esp-idf/tree/v5.5.3/examples/bluetooth/bluedroid/classic_bt/bt_spp_acceptor)

## SPP Example setup and walkthrough
The esp32tutorials blog post seems to take from the API example and both are setup in a similar fashion:

### ESP Serial Port Protocol Callback is created:
* Deals with SPP Event/States

### ESP General Access Profile Callback is created:
* Deals with general access and authorization

### General BT Setup:
* Initialize the Bluetooth controller with default config
* Enable the controller
* Initialize Bluedroid
* Enable Bluedroid
* Register GAP Callback
* Register SPP Callback
* Initialize SPP
* Set default parameters for secure simple paring and legacy paring.

### Runtime
When the example is run, all of the BT setup is completed prior to the main loop. Once a message has been sent from the smartphone Bluetooth terminal, The SPP callback handles the RX buffer. Specifically during the ESP_SPP_DATA_IND_EVT case. 

The code has been modified to print RX buffer to serial console and also to the LCD.

### Building
When building the example, make sure to take note of the changes in the SDKconfig that allow Bluetooth to be enabled and configured correctly. As noted above, the IDE has several options to choose from. To make sure the correct options are enabled, refer to the sdkconfig found in the [SPP example](https://github.com/espressif/esp-idf/blob/v5.5.3/examples/bluetooth/bluedroid/classic_bt/bt_spp_acceptor/sdkconfig.defaults)

### Troubleshooting
When attempting to build, you may encounter a fatal error:

>fatal error: esp_bt.h

Searching online lead to here: https://esp32.com/viewtopic.php?t=41552

* Essentially, some suggestions are:
    * Delete old sdk config
    * Clean build
    * Change item in sdk config, save, change back, save

# Working Branch
The branch containing working code for this example is found here: https://github.com/Nerd-Monke-LLC/BL3-Gizm0/tree/SerialBluetooth