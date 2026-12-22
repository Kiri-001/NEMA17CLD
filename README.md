# NEMA17CLD (WIP)

<p>
<img src="images/NEMA CLD TRB.png" width="400" />
<img src="images/NEMA CLD TRB TSP.png" width="400" />
</p>

A "backpack" board for directly controlling a stepper motor.

- Communicates through CANFD, with closed loop control via a dedicated MCU (STM32C091) for each board.
- Supports up to 48V, 3A 
- Includes a ring of aRGB LEDs for state indication.
- Includes an 4-pin header for connecting external sensors or for debugging.
