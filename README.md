# DSM Mini Calculator

An 8-bit calculator built only from NAND gates in [Digital Logic Sim](https://sebastian.itch.io/digital-logic-sim). It adds, subtracts, multiplies and divides two numbers from 0 to 255 and shows the answer in decimal after a single clock press.

My project for the Digital Systems and Microcontrollers (DSM) course at IIIT Hyderabad, Monsoon 2026.

![The calculator circuit in Digital Logic Sim](images/circuit.jpg)

| NAND gates | Clock presses per answer | Longest NAND chain | Input cases checked |
|---|---|---|---|
| 1,840 | 1 | 68 | 262,144 |

## How it works

- **Add:** a ripple-carry adder (8 full adders).
- **Subtract:** two's complement on the same adder. A Sign light shows a negative answer.
- **Multiply:** a Dadda-tree multiplier, finished by one 14-bit ripple-carry adder.
- **Divide:** radix-4 restoring division in 4 stages. Dividing by 0 lights ERROR.
- **Decimal display:** double dabble (shift and add 3).

All four operations run at the same time on A and B; the select bits only choose which answer reaches the display. Version 18 uses 513 fewer gates than version 17.

## Open it

1. Install Digital Logic Sim (version 2.0 or later; the project was saved with 2.1.6).
2. Copy the `DSM-Calc-v18(2)` folder into its Projects folder. On Windows that's `%USERPROFILE%\AppData\LocalLow\SebastianLague\Digital-Logic-Sim\Projects`.
3. Open the project, then the `FINAL` chip.

## Use it

1. Press RESET.
2. Set A and B, then pick the operation with S1 S0: 00 add, 01 subtract, 10 multiply, 11 divide.
3. Press CLK once. DONE lights and the answer appears.

If you change A, B or S afterwards, the answer clears until the next CLK press.

## More

- [features.txt](features.txt): gate counts and longest chain for each operation.
- [How I built it](https://ayushraj31.vercel.app/writing/dsm-calculator): the design, step by step.
- [Try the front panel in your browser](https://ayushraj31.vercel.app/#project-calc).
