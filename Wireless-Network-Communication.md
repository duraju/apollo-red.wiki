What is the network topology used? What network
protocols are used and how? What is sort of data rate is required? Should also include
a message protocol diagram.

# Network Topology
The network topology involves the 

# Network protocols used
Due to the required data rate and data volume (discussed below), a Bluetooth connection will be used for communication from the particle argon (the sensor unit) and the nrf dongle (the base station). A Bluetooth service will be established using the Bluetooth Generic Attribute Protocol (GAP).

# Required data rate
The FLiR sensor captures images at a resolution of 80 * 60 pixels, with each pixel being represented by a 16-bit value. The data size of a single image is therefore 80 * 60 * 16 bits. Additionally, the sensor is able to capture images at a frequency of up to 9 Hz. The required data rate is then 80 * 60 * 16 * 9 bits/second or 675 kbps.

# Message Protocol diagram
