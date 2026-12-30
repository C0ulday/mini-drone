# Micro Drone & Custom Remote

A small quadcopter whose PCB is also its frame. I want to see the whole life of an embedded product. Basically, from the bench prototype to the  wireless link to the schematic , PCB and flight.

---

## ✦ Hardware

| Model | Specs | Quantity |
|---|---|---|
| ESP32-C3 Super Mini | MCU for the drone (and for the remote) | 2 |
| Coreless brushed DC motors | 8 × 16 mm, ~5200 RPM, with propellers | 4 |
| AO3400 | N-channel MOSFET, SOT-23, one per motor, low-side PWM switching. On SOT-23-to-DIP breakout boards for prototyping | 4 |
| SS14 | Schottky flyback diode, one per motor | 4 |
| MPU6050 (GY-521) | 6-axis IMU (gyroscope + accelerometer), I2C | 1 |
| Joystick modules | Analog inputs for the remote | 2 |
| LiPo battery | 1S, 3.7 V, 200 mAh | 1 |
| ISDT PD60 | LiPo charger, 1–4S | 1 |
| Micro SD card | 64 GB (logging / config) | 1 |
| Brass standoffs | M2.5 | — |
| DC adapter | 12 V / 3 A, bench testing | 1 |

---

## ✦ How it works

- **Brain:** the ESP32-C3 on the drone runs the flight firmware and the wireless link.
- **Motors:** four PWM channels drive the AO3400 MOSFETs (low-side). Each MOSFET sets the speed of one coreless motor, and a flyback diode protects each channel.
- **Remote:** a second ESP32-C3 reads the joysticks and sends commands over ESP-NOW. I am now moving the control to a web page on my phone, served by the drone itself.
- **Power:** the 1S LiPo powers the motors directly; the ESP32 runs from its onboard regulator.
- **Stabilisation:** the MPU6050 measures tilt and rotation for the PID loop that keeps the drone level.
- **Planned feature:** an electromagnet, switched by a MOSFET, for a payload pick-and-release experiment (separate power domain).

---

## ✦ Steps

1. **Bench:** wire everything by hand and test each block on its own (motors, MPU etc.).
2. **PCB design in KiCad**, once every block works.
3. **Final product** and adjustments.

---

## ✦ Step 1 : Bench prototype

### Wireless link (ESP-NOW)

The first block I made work was the radio link between the two ESP32-C3.

- Broadcast mode, with a packed message struct: magic byte, sequence counter, arm flag, XOR checksum.
- **Lesson learned:** the failsafe must live in `loop()`, not in the receive callback. The callback only runs when a packet arrives, so if the remote goes silent, only `loop()` can cut the motors. The callback just stores the packet and the time it arrived.

### Controlling the motors and their drivers

The plan: control 1 motor, then 2, then all 4 at the same time. Once that works, add the MPU and check the whole circuit.

- One motor channel validated on the bench: AO3400 + SS14 + motor, PWM through the ESP32's LEDC.
- **Problem:** my SS14 diodes were mounted backwards. That made a dead short and melted the wires. **Rule now:** the cathode (the band) always faces VBAT.
- **Problem:** with all four channels on a dense breadboard, nothing worked, and my multimeter readings didn't make sense. **Lesson:** rebuild one channel at a time and validate it before adding the next. Measurements taken with other components still connected (motor, capacitor) are not reliable.
- **Problem:** the pins in my schematic and in my code didn't match. **Lesson:** keep one pin table and use it everywhere.

![1 motor test](Images/1motor.png)

### Tips I keep

- Avoid the ESP32-C3 strapping pins: GPIO2 read 4095 on the ADC all the time.
- Joysticks gave erratic readings through the breadboard. Wired directly to the ESP32, they work.
- For the throttle: calibrate the neutral position at boot and add a deadband.

![Complete Circuit](Images/KiCAD_sketch.png)

---

## ✦ Drone's frame

![Drone frame](Images/frame.png)

---

## ✦ Step 2 : PCB design (in progress)

- **Schematic in KiCad:** the power block (bulk + decoupling capacitors, power flags) and the ESP32-C3 are done. Next: the four motor channels, the IMU and the battery measurement.
- **Lesson:** use the ESP32-C3 Super Mini **module** symbol and footprint, not the bare ESP32-C3 chip. I can't hand-solder.
