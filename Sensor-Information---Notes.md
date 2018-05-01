# Sensor Details
## Waterproof DS18B20 Digital temperature sensor 
* Black - GND Pin 14
* Red - 3v3 & resistor, PIN 1 3v3
* Yellow - #4 & resistor, PIN 7, GPIO 4
* https://learn.adafruit.com/adafruits-raspberry-pi-lesson-11-ds18b20-temperature-sensing/hardware


## BMP183 - barometric pressure and temperature
* https://www.adafruit.com/product/1900
* 3/4" x 3/4"
* 1 = 5V, PIN 2, 5V
* 2 = none
* 3 = GND, PIN 6
* 4 = SCK, PIN 11, GPIO17 
* 5 = SDO, PIN 15, GPIO 22
* 6 = SDI to pi PIN 16, GPIO 23
* 7 = CS to pi pin 13, GPIO 27


## DHT11 Temperature & Humidity
* 1/2" x 1/4"x 5/8" tall
* https://www.adafruit.com/product/386


## Soil Moisture Sensor
* https://www.sparkfun.com/products/13322
* https://learn.sparkfun.com/tutorials/soil-moisture-sensor-hookup-guide - Use the conformal coating to cover the SMD parts on the PCB as well as your solder connections.

## SainSmart TGS2600 Air Contaminants
* 11/16" x 1 5/8"
* Hole is 5/16" from edge.
* V to Pi 5V, 
* G to a Pi ground.
* A0 will be an analogue voltage output. Use an ADC to make use of the raw reading.


## Sunfounder MQ-2 Gas Sensor Module
* The Analog Smoke/LPG/CO Gas Sensor (MQ - 2) module utilizes an MQ-2 as the sensitive component and has a protection resistor and a potentiometer on board.
* The MQ-2 gas sensor is sensitive to LPG, i-butane, propane, methane, alcohol, Hydrogen and smoke.
* V to Pi 5V, 
vG to a Pi ground.
* A0 will be an analogue voltage output. Use an ADC to make use of the raw reading.
* 15/16" x 1 5/8"

## Wind and Rain Sensors
* https://www.sparkfun.com/products/8942
* https://learn.sparkfun.com/tutorials/weather-meter-hookup-guide
* 0.011" of rain that are collected. 
* The anemometer (wind speed meter) encodes the wind speed by simply closing a switch which each rotation. A wind speed of 1.492 MPH produces a switch closure once per second.

### Rain Gauge: 
* 4 (pin or gnd) & 5 (opposite gnd or pin) on one cable.
* Green (pin 3) (pos) & Orange White (pin 6) (neg) = Dir
* Speed: 4 (pin or gnd) & 5 (opposite gnd or pin)

Calculating the Voltage is easy. It's a Voltage Divider setup, like the other sensors.

* Vout=Vin⋅R2R1+R2
* Reverse engineering what the measurement would be coming out of the MCP3008:

* n/1023⋅3.3V=Vout
* n=Vout⋅1023/3.3V
* We know what we should have for V_out based off the spec, so solve for what the measurement should be, compare to actual.

### Wind Speed (from other weather station project).
```
radius_cm = 9.0
circumference_cm = (2 * math.pi) * radius_cm
self.circumference = circumference_cm / 100000.0 #circumference in km
self.calibration = 2.36 # used number, not calibrated.
```
``` 
rotations = interrupt_count / 2.0
distance_per_second = (self.circumference * rotations) / interval_seconds
speed_per_hour = distance_per_second * 3600
return speed_per_hour * self.calibration
```