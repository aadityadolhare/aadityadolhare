<img src="assets/header.svg" width="100%" alt="Aaditya Dolhare · Digital design, embedded systems and IoT · Pune, India · B.E. 2028">

I’m **Aadi**, an Electronics & Telecommunication student at **JSPM’s BSIOTR, Pune**. I started with Arduino simulations and now I’m learning Verilog. I like testing the cases that are easy to overlook, like a missing echo or two requests arriving on the same clock edge.

## Selected projects

<a href="https://github.com/aadityadolhare/synchronous-fifo"><img align="right" width="25%" src="assets/timing.svg" alt="FIFO trace showing the full flag clearing at 205 ns"></a>

### [Synchronous FIFO](https://github.com/aadityadolhare/synchronous-fifo)

At **205 ns**, all 16 slots are full. A read and a write arrive together. My design returns `0x11` and blocks the write. I checked [2,158 cycles](https://github.com/aadityadolhare/synchronous-fifo/blob/main/results/simulation.txt) against a queue model across two configurations.

[Verilog RTL](https://github.com/aadityadolhare/synchronous-fifo/blob/main/rtl/sync_fifo.v) · [Testbench](https://github.com/aadityadolhare/synchronous-fifo/blob/main/tb/tb_fifo.sv) · [Read the waveform](https://github.com/aadityadolhare/synchronous-fifo/blob/main/docs/verification.md)

<br clear="right">

<a href="https://github.com/aadityadolhare/autonomous-obstacle-avoidance-robot"><img align="right" width="25%" src="assets/scan.svg" alt="Servo scan from 90 degrees to 160 degrees left and 20 degrees right"></a>

### [Obstacle avoidance robot](https://github.com/aadityadolhare/autonomous-obstacle-avoidance-robot)

Within **25 cm** of an obstacle, my simulated Arduino robot reverses and scans both sides. If the ultrasonic sensor gets no valid echo, the robot stops. I tested both cases in Tinkercad.

[Arduino sketch](https://github.com/aadityadolhare/autonomous-obstacle-avoidance-robot/blob/main/final.ino) · [Test results](https://github.com/aadityadolhare/autonomous-obstacle-avoidance-robot/blob/main/TEST_RESULTS.md)

<br clear="right">

<a href="https://github.com/aadityadolhare/smart-street-light"><img align="right" width="25%" src="assets/street.svg" alt="Illustration of four street lights brightening as an object approaches at night"></a>

### [Smart street lights](https://github.com/aadityadolhare/smart-street-light)

I paired an HC-SR04 with a photoresistor to control four LEDs in Tinkercad. At night, an object within **50 cm** changes the PWM value from `45` to `255`. In daylight the LEDs stay off.

[Arduino sketch](https://github.com/aadityadolhare/smart-street-light/blob/main/final.ino) · [See all three states](https://github.com/aadityadolhare/smart-street-light#simulation-testing)

<br clear="right">

## Beyond the repositories

During two internships at **Emertxe**, I connected simulated STM32 sensor readings to the team’s Python dashboard. I also programmed an ESP32 in Wokwi to send EV charging data to ThingsBoard over MQTT.

I’m exploring **VLSI and PCB design**. I use Claude and Codex to help debug embedded code, then check the behaviour in simulation.

[Connect on LinkedIn ↗](https://www.linkedin.com/in/aadityadolhare939ab3337)
