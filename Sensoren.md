#Sensoren
<blink>At the bottom are important reminders.</blink>

|ID      |Name     |Addr|    Type    |Test| Ref |
|--------|---------|----|------------|---|---|
|Sound   |Sound Det|0x08| Sound      |   |   |
|MOVE.1  |VCNL4010 |0x13| Brigthness | + |   |
|        |I²C-IO   |0x20| IO/Relais  |   |   |
|        |AD7999   |0x29?| ADC?      |   |   |
|        |SOIL     |0x30|Bodenfeuchte|   | default I²C 0x20 [web](https://www.tindie.com/products/miceuz/i2c-soil-moisture-sensor/)|
|TEMP.2  |HTU20D   |0x40|Temp/Humidity|+ |   |
|COLOR31 |ISL29125 |0x44| Colour     | + | [datasheet](http://www.intersil.com/content/dam/Intersil/documents/isl2/isl29125.pdf) [driver](https://github.com/sparkfun/SparkFun_ISL29125_Breakout_Arduino_Library) |
|        |ADS1100  |0x48?| ADC?      |   |   |
|        |ADC121C  |0x50 - 0x60| ADC | + | [P.25](http://www.ti.com/lit/ds/symlink/adc121c021.pdf) |
|OZONE.1  |- MQ131  |0x50| Gas Ozone | + |   |
|METHANE.1|- MQ4    |0x51| Gas Methane|+ |   |
|AIR.2   |- MQ135  |0x52| Gas NH3    |   |   |
|TEMP.1  |AM2315   |0x5C| Temp/RH    | + | [Adafruit Repo](https://github.com/adafruit/Adafruit_AM2315) |
|        |         |     | Piezo | | |

! **Important Reminder:** The Sensors are connected to different reports via a Particle integration.
! **Adress conversion** You'll find the converted address for storyboard in Particle console or in Terminal by curl https://api.particle.io/v1/devices/events?access_token=040e5b693fe6803ec0e20d0e5901962a9ae1516c
