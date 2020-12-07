# Welcome to the ESP8266  HomeKit Weather Station wiki!

[![Donate](https://img.shields.io/badge/Donate-PayPal-green.svg)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=CEYEK69ZYG69S&source=url)<br/>

[![Instagram URL](https://img.shields.io/twitter/url/https/www.instagram.com/homekidd?label=Follow&logo=instagram&style=social)](https://www.instagram.com/homekidd) [![FaceBook URL](https://img.shields.io/twitter/url/https/www.facebook.com/HomeKiid?label=Like&logo=facebook&style=social)](https://www.facebook.com/HomeKiid) [![YouTube URL](https://img.shields.io/twitter/url/https/www.youtube.com/channel/UCkqC_6j1uyYVv7SO3jPe7KA?label=Follow&logo=youtube&style=social)](https://www.youtube.com/channel/UCkqC_6j1uyYVv7SO3jPe7KA)

------

## Basic information
**The sensor works the same as  [Elgato EVE Degree](https://www.evehome.com/en/eve-degree)!**
</br>

**Features:**

* Temperature Measuring
* Humidity Measuring
* Barometric Pressure Measuring _(only in 3rd party HomeKit apps!)_
* Custom characteristic for detecting your altitude _(used for proper barometric calculation)_
* Support for SSD1306 OLED screen
* Switching Temperature Display Units between Celsius and Fahrenheit _(also Barometric Pressure between hPa/inHg)_
* Reset button 
* ~~Data history~~ (not reliable enough, so its beta)

This project is based on ESP8266 modul, a cheap [Bosch BME280](http://s.click.aliexpress.com/e/uTY0Z6C) sensor  that can be found on AliExpress! </br></br>

<a href="http://s.click.aliexpress.com/e/uTY0Z6C">
<img border="0" alt="" src="https://github.com/HomeKidd/ESP8266-HomeKit-Weather-Station-BME280/raw/master/images/BME280" width="350">
</a> </br>

### Please take attention when buying the sensor because BMP280 looks nearly the same as BME280 but it doesn't feature humidity readings!
<a href="http://s.click.aliexpress.com/e/uTY0Z6C">
<img border="0" alt="" src="https://github.com/HomeKidd/ESP8266-HomeKit-Weather-Station-BME280-Elgato-Eve/raw/master/images/bme_vs_bmp.jpg" width="450">
</a> </br></br>



**New Features in v2.x.x:**
* Added support for SSD1306 Oled display _(only i2c bus version, 128x64px)_ <br/>
   OLED screen using `GPIO13 - SDA` (Wemos D7) and `GPIO14 - SCL` (Wemos D5) pins <br/>
  _**Please keep in mind this feature is still in development!**_ </br>
  
<img src="https://github.com/HomeKidd/ESP8266-HomeKit-Weather-Station-BME280/raw/master/images/oled_gif.gif" class="center" width="250"/></br></br>

**If you don't want to use OLED screen, please install the [latest 1.x.x release](https://github.com/HomeKidd/ESP8266-HomeKit-Weather-Station-BME280/releases)!** </br></br>


<img src="https://github.com/HomeKidd/ESP8266-HomeKit-Weather-Station-BME280/raw/master/images/Image.PNG" width="750"/> </br></br>

<img border="0" alt="" src="https://github.com/HomeKidd/ESP8266-HomeKit-Weather-Station-BME280/raw/master/images/schematic.png" width="450">

------
[![paypal](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=CEYEK69ZYG69S&source=url)<br/>