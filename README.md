# Digital-Hourglass-Based-on-the-ATmega328P-Microcontroller
This project presents the design and implementation of a digital hourglass based on the ATmega328P microcontroller. The device simulates the behavior of a traditional hourglass using LED matrices and an accelerometer to detect orientation.

## Key Features & Hardware Overview

* **Microcontroller:** Built around the **ATmega328P** for processing sensor data and controlling the display logic.
* **Display System:** Custom PCB integrating two **8×8 LED matrix displays** to visually represent the hourglass chambers, driven by two **MAX7219** LED display drivers.
* **Orientation Sensing:** Uses an **ADXL335** analog accelerometer to detect tilt, dynamically reversing the sand flow when flipped.
* **Programming Interface:** Equipped with dedicated headers on the PCB for burning the bootloader onto the ATmega328P and uploading firmware.
* **Power Supply:** Powered by two lithium batteries connected in series, with stable voltage regulation provided by two **LDO voltage regulators**.

## Tech Stack & Components

* **MCU:** ATmega328P
* **Display Drivers:** 2× MAX7219
* **Displays:** 2× 8×8 LED Matrix
* **Sensor:** ADXL335 (3-axis accelerometer)
* **Power:** 2× Series Lithium Batteries + 2× LDO Regulators
* **PCB Design:** Custom Printed Circuit Board

## Programming & Setup

1. **Bootloader:** Connect an ISP programmer to the dedicated ICSP header on the PCB to burn the bootloader onto the ATmega328P.
2. **Firmware:** Upload the source code via the programming header using Arduino IDE.
3. **Power On:** Insert the two lithium batteries and turn switch to on.

SCHEMATIC
<img width="1190" height="845" alt="SCH_Schematic1_1-P1_2025-02-14" src="https://github.com/user-attachments/assets/3a67d655-120e-452d-aa60-d5838711d9a3" />

TOP LAYER

<img width="376" height="524" alt="image" src="https://github.com/user-attachments/assets/cb606a15-21cc-43d1-9654-51764bfb542a" />




BOTTOM LAYER

<img width="373" height="514" alt="image" src="https://github.com/user-attachments/assets/15f94484-5afd-49f9-ba28-f975ba2a6e94" />



BARE PCB
<p align="center">
   <img width="45%" alt="WhatsApp Slika 2025-02-14 u 20 22 38_b2eafdec" src="https://github.com/user-attachments/assets/dd891021-8299-4919-93ea-6f1a385c74ea" />
  <img width="45%" alt="WhatsApp Slika 2025-02-14 u 20 22 39_862d7349" src="https://github.com/user-attachments/assets/a66ed9d6-0efe-42e7-936e-b642d73f6e6a" />
</p>


FINISHED PRODUCT
<p align="center">
  <img width="45%"  alt="WhatsApp Slika 2025-02-14 u 20 22 39_88bee758" src="https://github.com/user-attachments/assets/234207bc-77c7-4d0a-b8e2-f4f177b9e7f2" />
  <img width="45%"  alt="WhatsApp Slika 2025-02-14 u 20 22 39_945a6a17" src="https://github.com/user-attachments/assets/98eb15b1-28b0-467a-af3d-5fa20ae1a353" />
</p>








