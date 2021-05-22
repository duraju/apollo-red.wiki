### Key Performance Indicators
The success of the project will be measured by

1. Ability to communicate with FLiR sensor module  
-- Retrieve image data over SPI interface  
-- Show real time image/video data on GUI interface  **DONE**  
-- Configure sensor over I2C interface
2. Ability to transfer data for processing over a network  
-- Configuring the Bluetooth LE connection/network  
-- Transfer FLiR image data
3. Ability to accurately track and identify test subject  
-- Develop a machine learning model capable of identifying the target
-- Accurately reading temperature values from image data
4. Ability to measure heart rate, breath rate and temperature of individual from sensor data  
-- Develop a model capable of measuring the heart rate within ~5 bpm, breath rate within ~3 bpm and temperature within ~3 C  
-- Temperature can be verified by using thermometers  
-- Heart rate can be verified using a fitbit/other devices with heart rate reading technologies  
-- Breath rate can be verified by noticeably changing ones breathing pattern and seeing the rates reflect the change.  
E.g. A moment where the test subject is breathing faster would clearly show a higher rate than when they would begin to breathe slower  
5. Ability to send test subject measurements to dashboard for online viewing  
-- Transmission of data from base station to dashboard  
-- Ability to view heart rate, breath rate and temperature in near real time, with an ideal delay of < 10 seconds