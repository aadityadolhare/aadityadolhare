<img src="assets/studio/cover.webp" width="100%" alt="Aaditya Dolhare · E&amp;TC · Pune, India · 2028 · Embedded systems, robotics, IoT and digital design">

I’m **Aadi**, a third-year Electronics & Telecommunication student at **JSPM’s BSIOTR, Pune**. I’m exploring embedded systems, robotics, IoT and digital design. I like testing the easy-to-miss cases, like a sensor that goes quiet or two requests that arrive on the same clock edge.

<p align="center"><a href="https://github.com/aadityadolhare/aadityadolhare/blob/main/assets/rover.stl"><strong>Spin the 3D rover ↗</strong></a> &nbsp; · &nbsp; <a href="https://www.linkedin.com/in/aadityadolhare939ab3337">LinkedIn ↗</a></p>

## Projects

### <a name="obstacle-avoidance-robot"></a><a href="https://github.com/aadityadolhare/autonomous-obstacle-avoidance-robot"><picture><source media="(max-width: 640px)" srcset="https://raw.githubusercontent.com/aadityadolhare/aadityadolhare/main/assets/studio/p1-mobile.svg" /><img src="assets/studio/p1.svg" width="100%" alt="Obstacle avoidance robot"></picture></a>

What happens if the sensor gets **no echo**? My Arduino robot stops when all three front readings fail. If the average distance is **25 cm or less**, it reverses and scans both sides. I tested the logic in Tinkercad.

[Arduino sketch](https://github.com/aadityadolhare/autonomous-obstacle-avoidance-robot/blob/main/final.ino) · [Test results](https://github.com/aadityadolhare/autonomous-obstacle-avoidance-robot/blob/main/TEST_RESULTS.md) · [Pinout](https://github.com/aadityadolhare/autonomous-obstacle-avoidance-robot/blob/main/CIRCUIT_AND_PINOUT.md)

### <a name="synchronous-fifo"></a><a href="https://github.com/aadityadolhare/synchronous-fifo"><picture><source media="(max-width: 640px)" srcset="https://raw.githubusercontent.com/aadityadolhare/aadityadolhare/main/assets/studio/p2-mobile.svg" /><img src="assets/studio/p2.svg" width="100%" alt="Synchronous FIFO"></picture></a>

At **205 ns**, a read and a write arrive together at a full FIFO. My Verilog design returns the oldest byte, `0x11`, and blocks the write. I checked [2,158 cycles](https://github.com/aadityadolhare/synchronous-fifo/blob/main/results/simulation.txt) against a queue model across two configurations.

[Verilog RTL](https://github.com/aadityadolhare/synchronous-fifo/blob/main/rtl/sync_fifo.v) · [Testbench](https://github.com/aadityadolhare/synchronous-fifo/blob/main/tb/tb_fifo.sv) · [Read the waveform](https://github.com/aadityadolhare/synchronous-fifo/blob/main/docs/verification.md)

### <a name="smart-street-lights"></a><a href="https://github.com/aadityadolhare/smart-street-light"><picture><source media="(max-width: 640px)" srcset="https://raw.githubusercontent.com/aadityadolhare/aadityadolhare/main/assets/studio/p3-mobile.svg" /><img src="assets/studio/p3.svg" width="100%" alt="Smart street lights"></picture></a>

I paired a light sensor with an ultrasonic sensor in Tinkercad. The four LEDs stay off in daylight. At night, an object within **50 cm** changes the Arduino’s PWM output from `45` to `255`.

[Arduino sketch](https://github.com/aadityadolhare/smart-street-light/blob/main/final.ino) · [See all three states](https://github.com/aadityadolhare/smart-street-light#simulation-testing)

### <a name="ev-systems-at-emertxe"></a><picture><source media="(max-width: 640px)" srcset="https://raw.githubusercontent.com/aadityadolhare/aadityadolhare/main/assets/studio/p4-mobile.svg" /><img src="assets/studio/p4.svg" width="100%" alt="EV systems at Emertxe"></picture>

**Charging station** · I programmed an ESP32 in PlatformIO and simulated it in Wokwi. It detects when the EV is plugged in, controls a relay and sends voltage, current and temperature readings to ThingsBoard over MQTT.

**Driver assistance dashboard** · I led the student team and connected simulated STM32 sensor readings from PICSimLab to Emertxe’s Python dashboard.

I’m also exploring PCB design and AI-assisted debugging. I use Claude and Codex to investigate issues, then check the fixes in simulation.

<details>
<summary><strong>Open the 3D gallery</strong></summary>

<p align="center">
<a href="https://github.com/aadityadolhare/autonomous-obstacle-avoidance-robot"><img width="31%" src="assets/robot.webp" alt="3D concept of the rover scanning left and right"></a>
<a href="https://github.com/aadityadolhare/synchronous-fifo"><img width="31%" src="assets/fifo.webp" alt="Concept animation of 16 FIFO slots filling and emptying in order"></a>
<a href="https://github.com/aadityadolhare/smart-street-light"><img width="31%" src="assets/street.webp" alt="Concept animation of four street lights brightening as a car approaches"></a>
</p>

_The 3D models illustrate the projects. Each repository shows the actual simulation results._

<p align="center"><a href="https://github.com/aadityadolhare/aadityadolhare/blob/main/assets/rover.stl"><strong>Spin the 3D rover ↗</strong></a></p>

</details>
