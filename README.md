# 5-in-1-medical-device
Designed a low-power, solar-assisted wearable medical device integrating ECG, SpO₂, temperature, motion, and air-quality sensing with BLE connectivity, achieving ~130 hours of runtime through aggressive energy-mode optimization.

Project Summary

All-in-One Low-Power Medical Monitoring Device

This project presents the design and implementation of a portable, low-power, multi-sensor medical monitoring device developed as part of ECEN 5833 – Low Power Embedded Design Techniques. The system integrates multiple physiological and environmental sensors into a single wearable platform, enabling continuous and on-demand health monitoring while prioritizing energy efficiency and long battery life 


.

The device monitors ECG, heart rate, blood oxygen saturation (SpO₂), body temperature, hydration/air quality, and sleep/movement activity. Data is processed locally by an ultra-low-power Silicon Labs EFR32BG22 (Blue Gecko) microcontroller and transmitted to a smartphone application using Bluetooth Low Energy (BLE 5.x). A local OLED display and LED indicators provide real-time user feedback and system status 


.

To support extended operation, the system employs an energy-harvesting power architecture, including a solar charging subsystem with MPPT, a buck-boost converter (TPS63000) for stable voltage regulation, and a 1300 mAh Li-ion battery, achieving up to ~130 hours of runtime on a full charge under typical operating conditions 

.

The firmware is designed around multiple energy modes (EM0–EM4), allowing dynamic power scaling based on system activity such as sensor sampling, BLE communication, and idle states. Ultra-low-power sensors such as the BMA400 accelerometer and MAX30205 temperature sensor are leveraged to minimize average current consumption while maintaining clinical-grade measurement accuracy 


This project demonstrates a complete end-to-end embedded system, covering hardware design, power management, sensor integration, wireless communication, and energy profiling. Key lessons learned include the importance of schematic verification, correct PMIC and LDO selection, accurate component libraries, and early simulation using tools such as LTspice to avoid costly hardware rework 
