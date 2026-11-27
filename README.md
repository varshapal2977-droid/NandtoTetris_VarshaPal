# Nand2Tetris Capstone Project – Make the Computer Draw a Box

## Project Overview

This project is part of the **Nand2Tetris – I** course. The objective is to understand how a computer works internally by building its hardware components, developing an assembler, and writing an assembly program that interacts with the computer screen and keyboard.

The project is divided into three major parts:

1. **Part A – Hardware Implementation:** Connecting and implementing the Hack CPU, Memory, and Computer using HDL.
2. **Part B – Python Assembler:** Developing a two-pass assembler that converts Hack assembly language (`.asm`) into machine code (`.hack`).
3. **Part C – Box Drawing Program:** Writing an assembly program that draws and erases a rectangular box based on keyboard input.

---

## Personal Configuration

The project uses the last two digits of the student's roll number as the personal number `K`.

| Parameter | Value |
|---|---:|
| Personal Number (K) | 23 |
| K mod 3 | 2 |
| K mod 4 | 3 |
| Starting Screen Row | 23 |
| Box Height | 20 rows |
| Box Width | 64 pixels |

### Calculation of Box Dimensions

**Width Formula:**

`Width = 16 × ((K mod 4) + 1)`

For K = 23:

`Width = 16 × ((23 mod 4) + 1)`

`Width = 16 × (3 + 1)`

`Width = 64 pixels`

Therefore, the box starts at screen row 23, has a height of 20 rows, and a width of 64 pixels.

### Special Assembler Requirement

Since:

`23 mod 3 = 2`

The assembler must generate a warning when the same label is defined more than once.

---

## Part A – Hardware Implementation (HDL)

The first part involves connecting the major components of the Hack computer.

### Main HDL Files

| File | Description |
|---|---|
| `CPU.hdl` | Implements the central processing unit, including instruction decoding, registers, ALU operations, and jump control. |
| `Memory.hdl` | Connects RAM and memory-mapped I/O components. |
| `Computer.hdl` | Connects the CPU, ROM, and Memory to form the complete Hack computer. |

### Hardware Architecture

The Hack computer consists of three major components:

- **ROM32K:** Stores the program instructions.
- **CPU:** Fetches and executes instructions.
- **Memory:** Handles data storage, screen output, and keyboard input.

### Testing

The hardware implementation is verified using the Nand2Tetris Hardware Simulator.

Test scripts include:

- `CPU.tst`
- `Memory.tst`
- `ComputerAdd.tst`
- `ComputerMax.tst`
- `ComputerRect.tst`

The expected output files are used to verify the correctness of each implementation.

---

## Part B – Python Assembler

The second part involves developing a custom assembler using Python.

### Objective

The assembler converts Hack assembly instructions into 16-bit binary machine instructions that can be executed by the Hack computer.

### Two-Pass Assembler Approach

**Pass 1 – Symbol Collection**

- Reads the assembly source file.
- Removes comments and blank lines.
- Identifies labels.
- Records label names and their corresponding instruction addresses.

**Pass 2 – Instruction Translation**

- Converts A-instructions into binary.
- Converts C-instructions into binary.
- Resolves predefined symbols and labels.
- Assigns RAM addresses to variables, starting from address 16.
- Generates the final `.hack` machine-code file.

### Special Feature: Duplicate Label Warning

Based on K = 23, the assembler must detect duplicate label declarations.

For example:

```asm
(LOOP)
@LOOP
0;JMP

(LOOP)
@LOOP
0;JMP
```

The assembler should display a warning when the label `LOOP` is declared again.

### Assembler Testing

The assembler is tested using the following standard Hack assembly programs:

| Program | Purpose |
|---|---|
| `Add.asm` | Performs addition. |
| `Max.asm` | Finds the maximum of two values. |
| `Rect.asm` | Draws a rectangle. |
| `Pong.asm` | Runs the Pong program. |

The generated machine-code files are compared with the output of the official Nand2Tetris assembler.

---

## Part C – Box Drawing Program

The final part involves creating `Box.asm`, an assembly program that uses keyboard input to control a rectangular box on the Hack computer screen.

### Functional Requirements

- When a key is pressed, the program displays a black box.
- When the key is released, the program erases the box.
- The program continuously checks keyboard input.

### Box Specifications

| Specification | Value |
|---|---:|
| Starting Row | 23 |
| Height | 20 rows |
| Width | 64 pixels |
| Memory Words Per Row | 4 |
| Total Memory Words | 80 |

### Screen Memory Calculation

The Hack screen starts at memory address:

`SCREEN = 16384`

Each screen row contains 32 memory words, and each memory word controls 16 pixels.

The starting address of the box is calculated as:

`Starting Address = SCREEN + (32 × Starting Row)`

`= 16384 + (32 × 23)`

`= 17120`

Since the box is 64 pixels wide:

`64 / 16 = 4 memory words per row`

For 20 rows:

`20 × 4 = 80 memory words`

### Keyboard Input

The keyboard is accessed through the memory-mapped address:

`KBD = 24576`

- A non-zero keyboard value indicates that a key is pressed.
- A zero value indicates that no key is pressed.

The assembly program continuously checks the keyboard and updates the corresponding screen memory locations.

### Machine Code Generation

The completed `Box.asm` program is assembled using the custom Python assembler to generate:

`Box.hack`

The generated machine code is then loaded into the Hack computer environment for execution.

---

## Technologies and Tools Used

- **HDL:** Hardware Description Language
- **Python:** Custom assembler development
- **Hack Assembly Language:** Low-level programming
- **Nand2Tetris Hardware Simulator:** Hardware testing
- **Nand2Tetris CPU Emulator:** Assembly program execution
- **VS Code:** Code editing and project development
- **GitHub:** Source-code management and submission

---

## Project Structure

```text
capstone/
│
├── CPU.hdl
├── Memory.hdl
├── Computer.hdl
│
├── assembler.py
│
├── Box.asm
├── Box.hack
│
└── README.md
```

Additional test files and screenshots may be maintained separately.

---

## How to Run the Project

### 1. Clone the Repository

```bash
git clone <your-github-repository-url>
```

### 2. Open the Project

```bash
cd capstone
```

### 3. Run the Python Assembler

```bash
python assembler.py Box.asm
```

The assembler should generate the corresponding `Box.hack` file.

*Note: The command may need to be adjusted according to the command-line interface implemented in `assembler.py`.*

### 4. Execute the Program

1. Open the Nand2Tetris CPU Emulator.
2. Load the Hack computer program or the appropriate hardware setup.
3. Load the generated `Box.hack` file into the ROM.
4. Start execution by setting reset to 1 and then back to 0.
5. Press and release a key to observe the box being drawn and erased.

---

## Mistake Encountered and Fixed

**Incorrect A-Register Input Selection in CPU.hdl**

While implementing the Hack CPU, I identified an issue in the A-register input connection. Initially, the A-register was receiving the instruction directly, even when the CPU was executing a C-instruction. However, the A-register must receive the instruction during an A-instruction and the ALU output when a C-instruction writes to the A-register.

I addressed this by introducing a 16-bit multiplexer (`Mux16`) before the A-register. It selects the instruction or ALU output based on the instruction type. After correcting the connection, I tested the CPU again to verify its behaviour.

This helped me understand how instruction decoding, multiplexers, and register control signals work together inside a CPU.

*This explanation should be retained as the actual project mistake only after the correction has been implemented and verified.*

---

## Learning Outcomes

Through this project, I aim to gain practical understanding of:

- Computer architecture and hardware organization.
- CPU design and instruction execution.
- Registers, ALU operations, and memory management.
- Binary instruction encoding and decoding.
- Symbol tables and two-pass assembler design.
- Python programming for system-level tools.
- Memory-mapped screen and keyboard interaction.
- Low-level assembly programming.

---

## Conclusion

This capstone project demonstrates the connection between hardware design, assembly language, and software development. By implementing the Hack computer components, creating a custom Python assembler, and developing a keyboard-controlled box drawing program, the project provides practical experience in understanding how software instructions are translated and executed at the hardware level.

**Project:** Make the Computer Draw a Box  
**Course:** Nand2Tetris – I  
**Personal Number:** K = 23
