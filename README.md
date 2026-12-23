# SysTick Interrupt Lab

A blinking LED. Yes, really. But there is no `delay()` in it, and that is the point.

SysTick is the small timer inside every Cortex-M4. This lab for the TM4C1294XL sets it up by hand and lets it toggle PA4 every 50 ms, while the processor sleeps.

## How it works

- `Systick_Init(800000)` loads 800,000 ticks. At 16 MHz that is 50 ms.
- `SysTick_Handler()` toggles the LED with one XOR.
- `main()` runs `WFI` in a loop and has a very easy job.

50 ms on and 50 ms off make 10 blinks per second. It looks nervous, and that is correct.

## Build it

Open `LabSystickInterrupt.uvprojx` in Keil uVision, build and flash. The code is in `MainCode.c`.

This little timer later made [music](https://github.com/Zaqzulkan/Piano-DAC-3Bit) and drove a [robot](https://github.com/Zaqzulkan/Obstacle_Robot). Not bad for a blinking LED.
