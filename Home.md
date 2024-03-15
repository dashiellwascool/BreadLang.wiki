# General Info
The language is similar to assembly, but is specialized for working with the breadboard computer. The program includes a compiler and simulator.

# Using the Program
- To create a new project, run ``BreadLang new`` inside of an empty folder. **This will not create a new folder!**
- To build the program, run ``BreadLang build``. This will generate ``bin/program.crumbs``
- To run the program in the simulator, run ``BreadLang run``. 
  - There is also a debug mode that slows down the computer and outputs every instruction. Enable it by adding the ``--debug`` flag.

# The Computer
The computer is 8 bit and contains four general purpose registers: ``A``, ``B``, ``H``, and ``L``. The computer has 16 bit addresses for the memory and rom. There is also an 8 bit stack pointer. Some instructions use `H` and `L` as the high and low byte for dynamically selecting addresses.

# The Language
The language is similar to assembly with subroutines and macros. A ``main.bread`` file with a ``main`` subroutine is required to compile. This is the entry point of the program. Indents and new lines are important to the syntax of the language. Writing instructions outside of subroutines and macros is not allowed.

Comments are made with the `;` character. All of the text on the line following the `;` will be ignored.

## Subroutines
Subroutines are defined by an identifier followed by a colon. Subroutines contain instructions and macro calls. Subroutine definitions cannot be indented.
```
main:  ; Subroutine definition.
  HLT  ; Indent followed by instructions.
```

## Data types
### Reg
Reg stands for register. This is an 8 bit word.
### Imm
An immediate is a number stored in the rom. There are two types of immediates, ``Imm8`` and ``Imm16``. An ``Imm8`` is an 8-bit number. An ``Imm16`` is a 16-bit number.

## Instructions
| Instruction | Arguments | Description |
|-------------|-----------|-------------|
| NOP         |           | No Operation |
| LW          | reg [imm16] | Loads word stored in reg into memory |
| SW          | reg [imm16] | Stores a word in memory
| MW          | reg imm8/reg | Moves word from imm8/reg to reg |
| PUSH        | imm8/reg | Pushes word to stack
| POP         | reg | Pops word from stack to reg |
| LDA         | imm16 | Loads address into H and L |
| JMP         | [imm16] | Jumps unconditionally |
| JZ          | reg [imm16] | Jumps if reg is 0 |
| JO          | [imm16] | Jumps if the last mathematical operation overflowed |
| ADD         | reg imm8/reg | reg = reg + imm8/reg |
| SUB         | reg imm8/reg | reg = reg - imm8/reg |
| TEL         | imm8/reg | Outputs imm8/reg to a generic output register |
| OUT         | imm8/reg | Outputs imm8/reg to seven segment displays |
| HLT         |          | Halts the program |