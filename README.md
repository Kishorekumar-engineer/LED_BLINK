**LED Blinking Using PIC16F877A**

**Project Overview**

This project demonstrates LED blinking using the PIC16F877A microcontroller. The LED is controlled through GPIO pin RB0 using Embedded C programming.

**Components Required**

- PIC16F877A Microcontroller
- LED
- 220–330 Ω resistor
- 20 MHz crystal oscillator
- 5V DC power supply
- Breadboard and connecting wires

**Software Requirements**

- MPLAB X IDE
- MPLAB XC8 Compiler

**Working Principle**

1. Configure RB0 as an output pin.
2. Set RB0 HIGH to turn ON the LED.
3. Provide a delay of 1 second.
4. Set RB0 LOW to turn OFF the LED.
5. Repeat the process continuously.

**Expected Output**

  The LED turns ON for one second and OFF for one second continuously.

**Project Files**

- "Source_Code/led_blink.c" – Embedded C source code
- "Circuit_Diagram/Led_Blink.png" – Circuit schematic
- "Images/hardware.jpg" – Project hardware photograph

**Applications**

1. Learning GPIO configuration
2. Understanding digital output operations
3. Beginner-level PIC microcontroller programming

## Circuit Diagram

![PIC16F877A LED Blinking Circuit](Circuit_Diagram/Led_Blink.png)


