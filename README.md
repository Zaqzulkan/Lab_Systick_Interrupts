# SysTick Interrupt Lab

Blinking an LED with the SysTick interrupt on a TM4C1294XL.

`Systick_Init(800000)` gives an interrupt every 50 ms at 16 MHz, and the handler toggles PA4. So the LED blinks 10 times per second without any delay in the main loop.

It's a small lab, but I used the same thing after this for the [DAC piano](https://github.com/Zaqzulkan/Piano-DAC-3Bit) and the [robot](https://github.com/Zaqzulkan/Obstacle_Robot).

Project file for Keil uVision is `LabSystickInterrupt.uvprojx`, code is in `MainCode.c`.
