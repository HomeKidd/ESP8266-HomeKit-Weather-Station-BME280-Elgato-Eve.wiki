# Hardware setup

### List of parts

[Hot Air Soldering Gun](https://s.click.aliexpress.com/e/_dSfhnwg)<br/>

[USB TTL adapter](http://s.click.aliexpress.com/e/D43l1Z3w)<br/>
[NodeMCU](http://s.click.aliexpress.com/e/bnbID3I0) or [Wemos D1 Mini](http://s.click.aliexpress.com/e/cNs6B9UU)<br/>
[Bosch BME280 I2C bus sensor](http://s.click.aliexpress.com/e/uTY0Z6C)<br/>
[0.96” OLED display](http://s.click.aliexpress.com/e/MDtCJShi)<br/>
[1.3” SSD1306 OLED display](http://s.click.aliexpress.com/e/_sq6JHh)<br/>
[Temperature Sensor Housing](http://s.click.aliexpress.com/e/C7rV52RQ)<br/>
[Tactile button](http://s.click.aliexpress.com/e/DnJQfIaG)<br/>
[Jumper cables](http://s.click.aliexpress.com/e/bL5BmYl2)<br/><br/>



### Connections 

* I2C bus pins on ESP12E/F boards are `GPIO5 - SCL` and `GPIO4 - SDA`. If you are using Wemos D1 mini, I2C pins are `SCL - D1` and `SDA - D2`! See schematic below!

* This sensor also has an option for resetting to factory default. Long pressing for 10 seconds a button connected to `GPIO0 and GND` will reset the sensor!

* OLED screen using `GPIO13 - SDA` _(Wemos D7)_ and `GPIO14 - SCL` _(Wemos D5)_ pins

<a href="http://s.click.aliexpress.com/e/uTY0Z6C">
<img border="0" alt="" src="https://github.com/HomeKidd/ESP8266-HomeKit-Weather-Station-BME280/raw/master/images/BME280" width="250"> </br>

<a href="http://s.click.aliexpress.com/e/MDtCJShi">
<img border="0" alt="" src="https://github.com/HomeKidd/ESP8266-HomeKit-Weather-Station-BME280/raw/master/images/oled.jpg" width="250">
</a> </br></br>

### Schematic

**Using without screen:**

<img border="0" alt="" src="https://github.com/HomeKidd/ESP8266-HomeKit-Weather-Station-BME280/raw/master/images/schematic.png" width="650"> </br></br>

**With OLED screen:**

<img border="0" alt="" src="https://github.com/HomeKidd/ESP8266-HomeKit-Weather-Station-BME280/raw/master/images/Screen_schematic.png" width="650"> </br></br>
------

[![paypal](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=CEYEK69ZYG69S&source=url)