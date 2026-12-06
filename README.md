# KOL_Current_Sensor_PCB
Sensor accompanying the Key Off Logger 

## Planned Features

### Current Measurement
- 32-bit precision current measurement using the ADS1262 ADC
- External 0.2 mΩ four-terminal Kelvin shunt
- Current measurement range of 0–50 A with a target resolution of 5 mA or better
- Ability to withstand engine cranking currents > 250 A for short durations
- Bidirectional current measurement
- Programmable gain and sampling rate

### Temperature Compensation and Calibration
- External shunt temperature sensor for resistance compensation
- Onboard temperature sensor for monitoring ADC temperature drift
- Multipoint current and temperature calibration
- Calibration parameters stored in non-volatile memory

### Power Supply and Protection
- Low-noise bipolar analogue power supply
- Analogue input filtering and overvoltage protection
- Automotive transient, reverse polarity and overcurrent protection

### Microcontroller and Communication
- STM32 based processing
- Galvanically isolated CAN communication

### PCB Design
- Four-layer PCB with a dedicated ground plane
- Separated analogue and digital component placement
