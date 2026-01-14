# References

The LCD provided in the Freenove kit is a 2-row character display which has been a "tried and true" display in the industry and hobby space. 
<img width="384" height="171" alt="image" src="https://github.com/user-attachments/assets/84ed7532-dad4-4a91-9fcb-23c027819e69" />

This display is normally via a parallel interface. However, it has been included with a PCF8474, which is an 8-bit I/O expander for I2C. This means that we can interface to the LCD and send it messages via I2C and only need to use the 2 pins required for I2c.  
<img width="440" height="345" alt="image" src="https://github.com/user-attachments/assets/b5b70a33-4e0d-4dfe-8c58-42c4042c5259" />

Following Freenove's tutorial, they provide a LCD1602 library. However, this driver is written in C++ for the Arduino IDE. This means that the driver uses Arduino specific i2C functions. 

So, it was opted instead to go with a driver found produced by [Controllerstech](https://controllerstech.com/i2c-in-esp32-esp-idf-lcd-1602/), which provides a very simple low-level driver written for the ESP32 with ESP-IDF function calls. 

# Understanding the LCD1609

A lot of background has already been written by ControllersTech in the [LCD tutorial](https://controllerstech.com/i2c-in-esp32-esp-idf-lcd-1602/), so it is recommended to review it to get a basic understanding of how to interface it.

# Hardware Setup


# 




