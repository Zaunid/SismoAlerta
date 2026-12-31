# SismoAlerta ESP32: Low-Cost Seismic Detection and Alert System

An embedded earthquake detector built on an **ESP32**. It reads a **BMI160** inertial sensor, uses an **STA/LTA algorithm** to tell real seismic activity from everyday knocks and vibration, and triggers an audible alarm, an LED display and a live seismogram on a TFT screen.

University project for *Microprocessors I*, CEUTEC (Tegucigalpa, Honduras), September 2026.

<img width="1100" height="828" alt="img117" src="https://github.com/user-attachments/assets/d5c89a9e-46f6-426c-9aa6-84a35b526e0b" />

## Why

Honduras is in a seismically active region, and commercial monitoring equipment is out of reach for most homes and schools. This prototype is a replicable alternative built entirely from locally available parts, for **L 1,286** in components.

## How it works

The ESP32 receives a data-ready interrupt from the sensor (100 Hz), runs the algorithm on every sample, and drives three alert outputs at the same time. The computer is only used for monitoring: the detector works on its own.

|Step|Operation|Purpose|
|-|-|-|
|1|Differential signal (each sample minus the previous one, on 3 axes)|Removes gravity and keeps only the motion|
|2|Vector magnitude √(Δx² + Δy² + Δz²)|Detects events regardless of sensor orientation|
|3|Exponential averages: STA (α = 0.05) and LTA (α = 0.005)|LTA learns the site's normal noise, STA reacts to recent vibration|
|4|Alert if STA/LTA > 2.00 and the signal is above 1.4× the noise floor, 12 times|Persistence requirement discards isolated knocks|
|5|Alarm held for 3 s, renewed while the event continues|Keeps the alert on during the whole shaking|

A fixed noise floor (180 units) prevents the ratio from blowing up when the surroundings are completely still.

## Hardware

|Component|Interface / function|
|-|-|
|ESP32 DevKit V1|Main processor|
|GY-BMI160 (6-axis IMU)|I2C (address 0x68) with INT1 hardware interrupt on GPIO19|
|ST7789 240×240 TFT|SPI (VSPI): state, STA/LTA values and live seismogram|
|74HC595 shift register|8 outputs from 3 pins (saves 5 pins): LED array and R-2R input|
|8-bit R-2R ladder (10 kΩ / 20 kΩ)|Digital-to-analog conversion, about 12.9 mV per step at 3.3 V|
|Passive buzzer|1,800 Hz tone from hardware PWM|
|Push button|Arms and disarms the system|

During an alert the firmware streams a 16-point sine table through the R-2R ladder, giving a stepped sine wave that can be seen on an oscilloscope (a 100 nF capacitor smooths it and a 10 µF capacitor removes the DC level).

<img width="1291" height="612" alt="img88" src="https://github.com/user-attachments/assets/aa9f85e0-e0ad-4921-b952-3ae2e09651d5" />

<img width="1333" height="824" alt="img96" src="https://github.com/user-attachments/assets/c69cc26c-b780-4ceb-89f1-7c7cfc467d44" />

<img width="1291" height="556" alt="img98" src="https://github.com/user-attachments/assets/6e2f45cd-e822-4e60-88b3-c7b289af8fd4" />

## Firmware

Arduino IDE, with the `DFRobot\_BMI160` and `TFT\_eSPI` libraries. The display pins are set in `User\_Setup.h` before compiling. The ESP32 also sends the computed values over serial (115,200 baud) to a small **Node.js** dashboard that plots the STA/LTA ratio and the threshold in the browser.

## Results

|Parameter|Value|
|-|-|
|Sensor sample rate|100 Hz|
|Confirmation window|12 consecutive samples (about 120 ms)|
|Reported response time|under 200 ms from the start of sustained motion|
|STA/LTA trigger threshold|2.00 above the learned noise level|
|R-2R resolution|8 bits, 256 levels|
|SPI display clock|27 MHz |
|Samples lost in sustained tests|none observed|

The confirmation counter discarded isolated knocks on the work table, and the R-2R output was checked with a multimeter against the expected voltages.


## Possible improvements

1. A custom PCB with a ground plane instead of perforated board, to reduce noise on the SPI bus
2. 1 % metal-film resistors in the R-2R ladder for a more accurate converter
3. Battery backup, since earthquakes often cut the power
4. Use the ESP32 Wi-Fi for phone notifications and for networking several units to confirm events and reduce false alarms
5. Store detected events with timestamps in non-volatile memory
6. Calibrate on a shake table to relate STA/LTA to real ground motion
7. A rigid enclosure fixed to the floor or wall, because sensitivity depends on mechanical coupling

## Cost

L 1,286 in components. All software tools are free or open source.

## Tools

Arduino IDE · TFT\_eSPI · DFRobot\_BMI160 · Node.js · Visual Studio Code

## Team


Wilmer Gabriel Rovelo Villeda · Andrés Emilio Raudales Mejía · Noel David Ayala García · Maicon Samuel Padilla Cáceres · Adriel Alejandro Fugon Martin · Otis Javier Haylock Gómez

## Reference

Trnkoczy, A. (2012). *Understanding and parameter setting of STA/LTA trigger algorithm.* In New Manual of Seismological Observatory Practice 2 (NMSOP-2), GFZ.

