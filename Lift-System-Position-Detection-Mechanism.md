The team wants the robot to have the ability to have four distinct preset levels on the lift mechanism.

1. Ground level for picking up cargo
2. Level 1 of the rocket, the cargo ship, and the loading station (specifically for cargo)
3. Level 1 of the rocket, the cargo ship, and the loading station (specifically for hatch panels)
4. Level 2 of the rocket (specifically for cargo)

The desired goal is to have the claw move to each of these 4 positions with the push of the A,B,X, and Y buttons on the controller. If necessary, the driver will be able to use the joystick y-axis to fine tune the positioning. Currently, we are using encoders to sense rotations in the motors used on the lift. To solve this problem, we need to figure out how to do a few things:
 - How to be able to tell the current position of the lift
 - How many rotations are needed to reach each level
 - How to figure out which direction to move
 - How to get to different levels from different positions
 - Take fine tuning into account (If used, it may affect the positioning).

Current possible solutions:
Using the encoders, we will be able to tell how many rotations the motor has made, and hopefully make code that makes use of that. We will run tests to find the number of rotations made to reach each level. Please edit this when the solution is found.