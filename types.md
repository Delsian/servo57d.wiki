## Closed-loop types

There are generally three types of closed-loop control for stepper motors, each offering a different level of positioning control and complexity.

# Step-loss compensation: Reactive position correction at the end of the move

The most common type of closed-loop stepper system is based on step-loss compensation, also referred to as step-loss control or stepper position maintenance. In this setup, the drive operates in microstepping mode, and an encoder tracks the shaft (or load) position. If lost steps are detected, based on the commanded position (number of steps multiplied by step angle) versus the actual position read by the encoder, the controller commands additional steps so the motor (or load) reaches the desired position.

Step-loss compensation is the simplest closed-loop scheme for stepper motors, and as mentioned-above, is the most widely adopted, but its primary drawback is that it only compensates for missed steps at the end of a move, not continuously throughout the move profile.

# Load position control: Continuous, real-time position correction without complex controls

Load position control, also referred to as closed-loop microstepping, continuously monitors the shaft (or load) position and generates an error signal. The controller uses this error signal to adjust the commands in real-time, during the entire move profile.

With load position control, the system still operates as a stepper system in microstepping mode, but the move profile is more precisely followed, rather than allowing the motor to deviate during the move and issuing a single position compensation command at the end of the move.

# Servo control: Complete control of torque and position

The most advanced closed-loop stepper control method is to operate the motor as a two-phase brushless (BLDC) motor. (Note that many stepper motors have two phases offset by 90° whereas brushless dc motors have three phases offset by 120°.) This method is referred to as servo stepper or closed-loop stepper control.

With servo control for stepper motors, instead of the drive providing full current to the motor to produce movement, feedback from an encoder detects the shaft position, and a control loop (typically a PID loop) determines the exact torque needed for the shaft to follow the move profile. In other words, the motor is driven by a torque command rather than by pulses of current.

![closed-loop stepper](images/cl_schematic.png)


Because it delivers only the current required to achieve the move profile, the servo control method yields greater efficiency than other stepper control methods. And greater efficiency means less heat and longer motor life. Servo control also eliminates resonance issues that plague other control methods, provides high torque at low speeds, and allows the motor to use its full rated torque without the limitations of pullout torque. And although more complex than an open-loop system, implementing servo control for a stepper motor is still less demanding than implementing a full servo system.

