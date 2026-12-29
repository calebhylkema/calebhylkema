# Caleb Hylkema

Electrical engineering student at Cal Poly Pomona, graduating May 2027. I build hardware that has to
work outside a lab: flight controllers, drive-by-wire vehicles, RF receivers, and the firmware and
test rigs that go with them. U.S. citizen.

Most of what I do sits between the board and the system, schematic and PCB design in Altium, power
and signal integrity, CAN/SPI/I²C/UART bring-up, sensor integration, and the bench work to prove a
design does what the requirements said it would.

**calebhylkema6@gmail.com** · [calebhylkema.github.io](https://calebhylkema.github.io) · [LinkedIn](https://www.linkedin.com/in/calebhylkema/)

---

### Start here

**[stm32h7-flight-controller](https://github.com/calebhylkema/stm32h7-flight-controller)**, a
6-layer STM32H743 autopilot, 168 components, three dissimilar IMUs on independent SPI buses, 2S-6S
ideal-diode front end into a two-stage buck chain with a separate low-noise analog rail. Designed end
to end in Altium and closed to 0 DRC violations with a full manufacturing release. *Designed and
released; not yet fabricated.*

**[fusion-tracker](https://github.com/calebhylkema/fusion-tracker)**, a hand-written EKF/IMM on a
bare-metal STM32 fusing 24 GHz radar, camera detections (YOLOv8) and IMU into one track, with CAN
2.0B output and a live dashboard. 35 % more accurate than radar alone, validated with NEES/NIS
consistency checks.

**[car2_ws](https://github.com/calebhylkema/car2_ws)**, a full-size vehicle converted to
drive-by-wire on four Teensy 4.1 nodes over CAN. Sequence number and CRC on every command, per-node
watchdogs from 100 ms to 500 ms, interlocks that keep it from moving until steering is referenced.
40 host tests and 14 firmware tests pass.

**[AVL_CARL](https://github.com/calebhylkema/AVL_CARL)**, distributed drive-by-wire electric
go-kart, STM32 master with Teensy nodes over CAN bridged to ROS 2 on a Jetson. I led the build.

**[ai_grand_prix_2026](https://github.com/calebhylkema/ai_grand_prix_2026)**, autonomous drone
racing for the Anduril AI Grand Prix: CV gate detection into an error-state Kalman filter into an
MPPI planner, monocular camera and IMU only.

---

### Also

A solo senior design project, a switched-beam 2.4 GHz direction-finding receiver for counter-UAS.
Six air-gap patch antennas multiplexed through an SP6T and LNA front end into a single SDR port, with
an STM32 sweeping all six beams in about 80 µs. Antenna simulated to 9.1 dBi across the full ISM
band; boards designed, DRC-clean and fabricated.

For a Lockheed Martin sponsored eVTOL project I wrote the D* Lite replanner and MPC tracker nodes,
and designed the SLAM test cart: a ZED X depth camera and a Velodyne VLP lidar fused together and
processed on a Jetson, so the mapping stack could be developed on the ground.

A two-stage arc-flash study on a looped 33 kV circuit during an internship at Southern California
Edison, CYME model, relay coordination across three manufacturers, incident energy by the Lee
method, presented at the company intern expo.

---

### Tools

Altium Designer · STM32 / STM32CubeMX · C, C++, Python, MATLAB · CAN, SPI, I²C, UART, Ethernet, USB ·
bare-metal and interrupt/DMA-driven firmware · ROS 2 / Nav2 · LTspice · oscilloscopes, logic
analyzers, VNA
