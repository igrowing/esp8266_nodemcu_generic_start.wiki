# Hardware
(Skip this if you have decided about HW)

No matter what board of ESP8266 you choose the common connectivity is the same. It is driven by functionality. The basic functionality requires initial programming ability and hold-up resistors. The advanced wire up gives reset function, deep sleep function. One of the simplest and comprehensive schematics is:
![ESP8266 start up schematics](http://esp8266.ru/wp-content/uploads/scheme-full.jpg)

Basically, the ESP8266 requires 3V DC power. The power can be supplied from batteries, or from voltage regulator, or from dedicated power supply.

To communicate with computer for initial code upload and debug, any USB-to-UART converter can be used. People use CP2102 or FT232 converters: they are very common and cheap.

For basic R&D platform ready module with power supply and USB converter can be used. (NodeMCU ESP8266 Development board)
![NodeMCU ESP8266 Development board](http://g02.a.alicdn.com/kf/HTB1nIBhIpXXXXXkaXXXq6xXFXXXT/High-Quality-NodeMCU-Devkit-1-0-WIFI-Network-Development-Board-Based-ESP8266-Random-Color.jpg)

WeMos mini is nice platform for development: 
![You get the miniature shield with all the jazz ready to work for $4.](http://g02.a.alicdn.com/kf/HTB1gkBSLpXXXXbnXVXXq6xXFXXXg/202831103/HTB1gkBSLpXXXXbnXVXXq6xXFXXXg.jpg)
And they have [some shield extensions](http://www.wemos.cc/Products/mini_shields.html).

Most GPIOs are not connected in the circuit above. You can connect them as you wish. Useful tip is a button that multiplexed with an LED. The connection can be seen here: [Button + LED multiplexer](http://www.digikey.com/schemeit/#2cr9)

### Important understanding about GPIO:
When GPIO is set as input, it can be Pull-up or Float. Pull-up means it will show 1 on the reading when there is no digital signal. To "generate" signal connect the pulled-up GPIO to ground. This is called "active low signal".

Float GPIO means that there is not guarantee on the signal reading when GPIO is not connected (floating). So when it is connected to VCC it is 1, when it is connected to ground it is 0.

ESP8266 does not provide pulled down GPIO feature.

When GPIO is set as output, it can draw about 20 mA of current. Write 1 to the GPIO to get +3V output. Write 0 to GPIO to connect it to ground. Avoid to create short circuit ;-)

# IDE - Toolchain
(Skip this if you have decided about IDE)

[NodeMCU flasher guide](http://www.whatimade.today/loading-the-nodemcu-firmware-on-the-esp8266-windows-guide/) allows to burn the Node MCU to the standard ESP8266 module.
![ESP8266 flasher](http://www.whatimade.today/content/images/2015/01/step_4_flash_nodemcu.png)

[ESPlorer IDE](http://www.esp8266.com/viewtopic.php?f=22&t=882) provides easy connectivity and debug features. Of course, this is not IDE in all meanings of this abbreviations. But this is pretty handy and still developing.
![ESPlorer IDE](http://www.progneer.com/user/images/iron/333804.png)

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

This circuit doesn't have Reset and Prog button. They are automated with RTS and DTR signals of regular UART port.

### Step 1
Connect new ESP8266 module to the burning device above.

### Step 2
Burn the NodeMCU firmware.
[esptool](https://github.com/themadinventor/esptool) is used for automated firmware upload. Prerequisite for the esptool is pyserial: [how to install pyserial](https://pyserial.readthedocs.org/en/latest/pyserial.html#installation).

Run under Windows example:
`esptool.py -p COM17 write_flash 0x00000 nodemcu_image.bin`

Run under Linux example:
`esptool.py -p /dev/ttyS0 write_flash 0x00000 nodemcu_image.bin`

### Step 3
Write all generic basic files.
[Simple file-writing tool](https://github.com/igrowing/esp2866_tools/blob/master/nodemcu/upload_file.py) to be used in a batch mode. All lua files will be compiled into .lc files and removed except init.lua.

`upload_file.py COM17 init.lua`

That's it. The new module is ready for initialization and work.