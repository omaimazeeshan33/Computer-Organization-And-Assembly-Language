# COAL

Computer Organization and Assembly Language lab tasks (8086 Assembly, emu8086).

## Contents

| Lab | Topic |
|---|---|
| Lab 2 (Registers & Flags) | Accumulator, base, count and data registers, index registers, flags |
| Lab 3 (ASCII & Addressing Modes) | Print numbers and characters, name and SAP ID, addressing modes |
| Lab 4 (Directives) | .model, .stack, .data, .code, syntax rules |
| Lab 5 (Arithmetic) | Add, subtract and reverse digits |
| Lab 6 (Strings & Characters) | Biodata, character input, lowercase to uppercase |
| Lab 7 (Multiplication & Division) | Multiply, square, cube, quotient and remainder |
| Lab 8 (Loops) | Letters a to z, reverse digits, odd and even numbers, repeat a character |
| Lab 9 (Comparison & Jumps) | Greater than, equal, positive or zero, JMP vs conditional jump |
| Lab 10 (Arrays) | Character array, DUP, user input array, array vs variable |
| Lab 11 (Stack) | Reverse name and SAP ID, reverse an array using PUSH and POP |
| Lab 12 (Nested Loops) | Star triangle, number triangle, star block |

## What We Did

Over the semester, the labs moved step by step from the basics to more advanced programs:

- **Basics:** learned the registers, flags, addressing modes and assembler directives, and how a program is structured (`.model`, `.stack`, `.data`, `.code`).
- **Input and output:** printed characters, numbers and strings, and took keyboard input using DOS interrupts (`INT 21h`).
- **Arithmetic:** performed addition, subtraction, multiplication and division, and converted between ASCII characters and numbers to display results.
- **Decisions:** used `CMP` with conditional jumps (`JE`, `JG`) and unconditional jumps (`JMP`) to compare values and make decisions.
- **Loops:** used `LOOP` with the `CX` register to repeat tasks such as printing letters, digits, and odd and even numbers.
- **Arrays:** defined arrays, used `DUP`, and accessed elements with the `SI` register.
- **Stack:** used `PUSH` and `POP` to reverse a string and an array.
- **Nested loops:** combined an outer and an inner loop to print star and number patterns.

## Tools Used

- **emu8086** (assembler and microprocessor emulator, version 4.08) to write, compile and run the programs
- **8086 Assembly Language** (small memory model)
