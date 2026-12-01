# 4WD DPDT Battery-Powered Robo Car

A simple four-wheel-drive robotic vehicle powered by a battery and controlled using a DPDT (Double Pole Double Throw) switch. This project demonstrates basic robotics, DC motor control, polarity reversal, and hardware integration.

## Project Overview

The 4WD DPDT Robo Car is a manually controlled robotic vehicle that uses four DC geared motors. A DPDT switch controls the direction of motor rotation by reversing the polarity of the motor supply.

The robot can move forward, backward, and stop using a suitable three-position DPDT switch.

## Features

- Four-wheel-drive mechanism
- Manual forward and reverse control
- DPDT-based motor polarity reversal
- Battery-powered operation
- Simple hardware-based control
- No microcontroller or programming required

## Hardware Components

| Component | Quantity |
|---|---:|
| DC geared motors | 4 |
| Wheels | 4 |
| DPDT switch | 1 |
| Battery | 1 |
| Robot chassis | 1 |
| Connecting wires | As required |
| Fuse | 1 |

## Working Principle

The DPDT switch changes the polarity supplied to the DC motors.

- Forward: Motors rotate in the forward direction.
- Reverse: Motor polarity is reversed.
- Stop: Center-off position disconnects the motor supply (when using an ON-OFF-ON switch).

The four motors are connected in parallel, with their wiring arranged so that all wheels rotate in the correct driving direction.

## Circuit Diagram

![Circuit Diagram](circuit/circuit-diagram.png)

<img width="1536" height="1024" alt="4WD DPDT Robo Car Wiring Diagram" src="https://github.com/user-attachments/assets/ac0102e0-bef8-4e8e-8b03-3b5d8368d3a6" />
## Project Images

Add actual photographs of your completed robot here
<img width="960" height="1280" alt="e3d12137-8181-4458-9972-d7f16e4792d3" src="https://github.com/user-attachments/assets/1d49b740-b03d-4870-b87c-ec0105ad5301" />



## Assembly Instructions

1. Assemble the four-wheel robot chassis.
2. Mount all four DC geared motors.
3. Attach the wheels.
4. Connect the motors in parallel with correct polarity.
5. Wire the DPDT switch for polarity reversal.
6. Connect the battery through an appropriately rated fuse.
7. Test forward, reverse, and stop operation.

## Safety Considerations

- Verify the motor voltage rating before connecting the battery.
- Ensure the DPDT switch can handle the combined motor current.
- Use appropriately rated wires and a fuse.
- Avoid short circuits and incorrect battery polarity.

## Technologies & Concepts

`DC Motors` `DPDT Switching` `Motor Control` `Robotics` `Battery Power` `Electronics`

## Future Improvements

- ESP32 wireless control
- Bluetooth smartphone control
- PWM speed control
- Obstacle avoidance
- Autonomous navigation

## Author

**Sarthak Kumar Behera**

GitHub: [@sarthakbehera2007](https://github.com/sarthakbehera2007)

---

*Part of my IoT & Robotics Projects Portfolio.*
