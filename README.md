# Micro Drone & Custom Remote

A small quadcopter in the form of a PCB, allowing me to fully observe the life of an embedded product.

## Hardware

| Category               | Details |
|------------------------|---------|
| **MCU (drone & remote)** | ESP32-C3 Super Mini |
| **Motors**             | 4x coreless brushed DC motors (8 × 16 mm), ~5200 RPM, with propellers |
| **Motor drivers**      | 4x AO3400 N‑channel MOSFETs (SOT‑23) : one per motor, low‑side PWM switching, mounted on SOT23‑to‑DIP breakout boards for prototyping |
| **Flight battery**     | 1S LiPo 200 mAh , 3.7 V |
| **Charger**            | ISDT PD60 (1‑4S LiPo compatible) |
| **Storage**            | 64 GB micro SD card (logging / config) |
| **Mechanics**          | M2.5 brass standoffs; prototype frame from wooden sticks (3D‑printed frame designed, print pending) |
| **Bench power supply** | 12 V - 3 A DC adapter (for bench testing) |


## How it works

- The ESP32-C3 on the drone runs the flight firmware and hosts the wireless link
  (WiFi / BLE) to the remote.
- Four PWM channels drive the AO3400 MOSFETs (low-side), setting the speed of each
  coreless motor; a flyback diode protects each channel.
- A second ESP32-C3 is the remote: it reads the control inputs and sends commands
  over the link.
- The 1S LiPo powers the motors; the ESP32 runs from its onboard regulator. A 12 V
  bench adapter is used while testing on the desk.
- (feature i want to add): an electromagnet, switched by a MOSFET, for a payload pick-and-release
  experiment (separate power domain).

## Steps
1. Wire by hand and test everything: motors, MPU etc.
2. If it's working then, PCB conception on KiCAD
3. Final product and adjusments
   
## Circuit : First test

![Complete Circuit](Electronics/Images/KiCAD_sketch.png)

## Drone's frame
![Complete Circuit](Electronics/Images/frame.png)

## Controlling the moter and his driver 

So the first step, is to control 1 motor, then 2, and then the 4 at the same time.
If this step is working, adding the MPU and see if the circuit works fine.

## PCB conception
