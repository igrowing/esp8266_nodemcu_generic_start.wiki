# Hardware
(Skip this if you have decided about HW)

No matter what board of ESP8266 you choose the common connectivity is the same. It is driven by functionality. The basic functionality requires initial programming ability and hold-up resistors. The advanced wire up gives reset function, deep sleep function. One of the simplest and comprehensive schematics is:
![ESP8266 start up schematics](http://esp8266.ru/wp-content/uploads/scheme-full-autoprog1-1024x586.jpg)

Basically, the ESP8266 requires 3V DC power. The power can be supplied from batteries, or from voltage regulator, or from dedicated power supply.

To communicate with computer for initial code upload and debug, any USB-to-UART converter can be used. People use CP2102 or FT232 converters: they are very common and cheap.

For basic R&D platform ready module with power supply and USB converter can be used. (NodeMCU ESP8266 Development board)
![NodeMCU ESP8266 Development board](http://g02.a.alicdn.com/kf/HTB1nIBhIpXXXXXkaXXXq6xXFXXXT/High-Quality-NodeMCU-Devkit-1-0-WIFI-Network-Development-Board-Based-ESP8266-Random-Color.jpg)

# IDE - Toolchain
(Skip this if you have decided about IDE)

# Uploading this repository to ESP8266
(Skip this if you know to upload files to ESP8266)

# What to be compiled and why
All files except init.lua must be compiled in the current solution.

Compiled code runs faster and consumes less memory. All files are referenced with .lc.

The init.lua file must be not compiled to be called by nodeMCU loader.


# What to modify, expand, stretch, edit, fix

# Automation for massive deployment of new modules
For automated programming of ESP8266 the following circuit can be used:
![ESP8266 programmer circuit](http://cdn2.bigcommerce.com/server800/a8995/product_images/uploaded_images/esp-to-serial.png?t=1440459474)

This circuit doesn't have Reset and Prog button. They are automated with RTS and DTR signals of regular COM port.
