# PCB Design

PCB Design was done in Eagle. 
- Version 1 (Engineering Model): Used for a proof of concept, worked exactly as expected
  * [PCB Files](https://github.com/USSTR-Avionics/MiniRockets/tree/master/Hardware/Mini_Rocket_V1)
  * BOM
- Version 2: (Flight Model): Added a couple of more breakout boards (thermocouple, FRAM), improved power trace reliability, added a gap in the middle to meet aerostructure's design requirements
  * [PCB Files](https://github.com/USSTR-Avionics/MiniRockets/tree/master/Hardware/Mini_Rocket_V1)
  * BOM

![Version 1](https://i.ibb.co/DV2kSxf/minipcbv1.png) ![Version 2](https://i.ibb.co/3p0Xb8Z/minipcbv2.png)

# Sensors

A variety of commercial off the shelf breakout sensors were utilized in order to develop and test a feasible design as fast as possible. The design tested the following breakout boards:
- [Teensy 4.1 Development Board (PJRC)](https://www.pjrc.com/store/teensy41.html)
- [KX134 Breakout (SparkFun)](https://www.sparkfun.com/products/17589)
- \* [BNO055 IMU Breakout (Adafruit)](https://www.adafruit.com/product/2472)
- \* [BMI088 IMU Breakout (Mouser)](https://www.mouser.ca/ProductDetail/Bosch-Sensortec/BMI088-Shuttle-Board-3.0?qs=Wj%2FVkw3K%252BMBozz8qiLXb4A%3D%3D)
- \* [MS5611 Breakout (Smart Prototyping)](https://www.smart-prototyping.com/MS5611-Air-Pressure-Sensor-Breakout-Board-SPI-or-I2C)
- [BMP280 Barometer (Adafruit)](https://www.adafruit.com/product/2651)
- [32kByte FRAM Breakout (Adafruit)](https://www.adafruit.com/product/1895)
- [MAX31855 Thermocouple Breakout (Adafruit)](https://www.adafruit.com/product/269)
- [RFM95W LoRa Radio Transceiver Breakout (Adafruit)](https://www.adafruit.com/product/3072)
- \* [DMC809 Servo Motors (RobotShop)](https://ca.robotshop.com/products/kpower-digital-metal-gear-9g-coreless-rc-servo-dmc809)

\* : Not used in final design

# Software
