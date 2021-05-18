# Sensor Integration
* The only sensor being used is the FLiR sensor, found here: https://www.sparkfun.com/products/15948
* The data being transmitted from the FLiR module is 80 * 60 array of 16-bit values representing the thermal reading. 
* The data is read from the Particle Argon via the SPI interface and forwarded to the base station and PC for processing via Bluetooth LE.