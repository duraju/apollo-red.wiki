# Network Topology
The network topology is a Bluetooth (BLE) connection between the particle argon (with the FLiR sensor) and the nrf dongle (the base station, connected to the PC for processing). The base station acts as the central device for the Bluetooth connection and scans for the sensor unit. Once a connection is established, communication between the devices is based on GATT updates.

# Network protocols used
Due to the required data rate and data volume (discussed below), a Bluetooth connection will be used for communication from the particle argon (the sensor unit) and the nrf dongle (the base station). A Bluetooth service will be established using the Bluetooth Generic Attribute Protocol (GAP).

# Required data rate
The FLiR sensor captures images at a resolution of 80 * 60 pixels, with each pixel being represented by a 16-bit value. The data size of a single image is therefore 80 * 60 * 16 bits. Additionally, the sensor is able to capture images at a frequency of up to 9 Hz. The required data rate is then 80 * 60 * 16 * 9 bits/second or 675 kbps.

# Message Protocol diagram
| 1              | 2               | 3                   | 4                   | ... | 4802                   |
|----------------|-----------------|---------------------|---------------------|-----|------------------------|
| Sensor Node ID | Image Timestamp | FLiR image cell 0,0 | FLiR image cell 0,1 | ... | FLiR image cell 79, 59 |