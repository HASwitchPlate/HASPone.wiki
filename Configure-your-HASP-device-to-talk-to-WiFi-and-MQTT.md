Getting your HASP connected to WiFi and MQTT is easy!

First, supply power to your HASP (AC or DC or USB, depending on which device you've built or purchased).  On power-up, you should be presented with an initialization screen and then information regarding WiFi access along with a QR code for easy connection.  

![WiFi Config 0](https://github.com/HASwitchPlate/HASPone/blob/main/images/WiFi_Config_0.png?raw=true)

With a PC or mobile device, connect to the WiFi network using the details displayed on the screen, or scan the provided QR code to do that automatically.  You should be prompted to open a [configuration website](http://192.168.4.1) which will allow you to configure HASP to connect to your WiFi network.  

Select your WiFi network name and provide a password.  Then, enter the IP address of your MQTT broker (typically, this will be the IP address of your Home Assistant system).  Enter a username and password for the MQTT connection, which is usually going to be your Home Assistant username/password. Once you `save settings` the device will connect to your network.  Congratulations, you are now online!

![WiFi Config 0](https://github.com/HASwitchPlate/HASPone/blob/main/images/WiFi_Config_0.png?raw=true) ![WiFi Config 1](https://github.com/HASwitchPlate/HASPone/blob/main/images/WiFi_Config_1.png?raw=true) ![WiFi Config 2](https://github.com/HASwitchPlate/HASPone/blob/main/images/WiFi_Config_2.png?raw=true)
