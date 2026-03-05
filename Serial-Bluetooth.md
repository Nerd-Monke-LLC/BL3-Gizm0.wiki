# Understanding the Bluetooth components
Freenove's example of [Bluetooth Passthrough](https://docs.freenove.com/projects/fnk0046/en/latest/fnk0046/codes/C/27_Bluetooth.html#project-20-1-bluetooth-passthrough) is written using the Arduino 'Bluetooth Serial' library and thus, heavily abstracted. 

Under ESD-IDF, the Bluetooth options are found in the SDKconfig vs the idf components (like the I2C component).

If we look at the Bluetooth settings found in the SDKconfig, we can see there are a lot of options available:
<img width="780" alt="image" src="https://github.com/user-attachments/assets/a17df6dc-bebb-42f4-bbff-2a23228a04ad" />
<img width="480" alt="image" src="https://github.com/user-attachments/assets/816b422c-f5a6-43a2-87cc-d2e804fcf8e3" />

So, first step is getting a understanding on 

# Working Example
While looking for more information about the 

// Online example using SPP API
https://esp32tutorials.com/esp32-esp-idf-bluetooth-classic/
// Github for example
https://github.com/ESP32Tutorials/esp32-bluetooth-classic-esp-idf/blob/main/main/main.c

// Arduino Bluetooth Serial Library
https://github.com/espressif/arduino-esp32/blob/master/libraries/BluetoothSerial/src/BluetoothSerial.cpp

// IDF API reference for SPP
https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/bluetooth/esp_spp.html
// Github for example
https://github.com/espressif/esp-idf/tree/v5.5.3/examples/bluetooth/bluedroid/classic_bt/bt_spp_acceptor



# Working Branch