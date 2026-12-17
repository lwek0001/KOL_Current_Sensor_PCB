# KOL_Current_Sensor_PCB
Sensor accompanying the Key Off Logger 

## Planned Features

### Current Measurement
- 32-bit precision current measurement using the ADS1262 ADC
- External 0.333 mΩ four-terminal Kelvin shunt (subject to change)
- Target resolution of better than 5 mA. Need to be able to identify when electrical current is below 20mA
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
- STM32 based processing (STM32L452CET6)
- Galvanically isolated CAN communication

### PCB Design
- Four layer PCB with a dedicated ground plane
- Separated analogue and digital component placement
