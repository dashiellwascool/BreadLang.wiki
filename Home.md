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

## Data types
### Reg
Reg stands for register. This is an 8 bit word.

### Imm
An immediate is a number stored in the rom. There are two types of immediates, ``Imm8`` and ``Imm16``. An ``Imm8`` is an 8-bit number. An ``Imm16`` is a 16-bit number.

#### Special Number formats
The language supports decimal, hexadecimal, and binary numbers.

- Decimal numbers can be: ``0-9`` and can include ``_``. For example ``0123_456789`` is a valid decimal number.
- Hexadecimal numbers start with ``0x`` or ``0X`` and contain ``0-F`` and ``_``. For example: ``0xfa23`` is a valid hexadecimal number.
- Binary numbers start with ``0b`` or ``0B`` and contain ``0``, ``1`` and ``_``. For example: ``0b1010_1010_1010_1010`` is a valid binary number.

**Negative numbers are not supported!**

### Identifier
An identifier, in short, is the name of something. For subroutines and ``DEF`` instructions, the identifier names the specific address in rom they are located at. A macro's identifier points to the information required to compile the macro. 

They are strings which must start with a valid letter or special character and can contain letters, special characters, and digits.

#### Valid Letters and Special Characters
- A-Z
- a-z
- _
- @
- .
- \
- /

## Subroutines
Subroutines are defined by an identifier followed by a colon. Subroutines contain instructions and macro calls. Subroutine definitions cannot be indented.
```
main:  ; Subroutine definition.
  HLT  ; Indent followed by instructions.
```

## Macros
Macros are a series of instructions that are propagated at compile time. Macros are defined by ``@macro`` followed by a new line, an identifier, and arguments.

For example:
```
@macro
call(sub):
  LDA _ret
  PUSH H
  PUSH L
  JMP sub
  DEF _ret
```

Calling a macro is the same as calling a normal instruction:
```
main:
  call other ; calls the macro "call" and supplies the argument "other"
  HLT

other:
  HLT
```

Macros are propagated at compile time, meaning that this would compile to:
```
main:
  LDA _ret
  PUSH H
  PUSH L
  JMP other ; <- the argument defined in the macro was replaced by the argument we provided
  DEF _ret
  HLT

other:
  HLT
```

**Macros cannot call other macros!**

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
| JMP         | [Identifier]| Jumps unconditionally |
| JZ          | reg [Identifier] | Jumps if reg is 0 |
| JO          | [Identifier] | Jumps if the last mathematical operation overflowed |
| ADD         | reg imm8/reg | reg = reg + imm8/reg |
| SUB         | reg imm8/reg | reg = reg - imm8/reg |
| TEL         | imm8/reg | Outputs imm8/reg to a generic output register |
| OUT         | imm8/reg | Outputs imm8/reg to seven segment displays |
| HLT         |          | Halts the program |

### BreadLang Instructions
These instructions are evaluated at compile time rather than by the computer
| Instruction | Arguments | Description |
|-------------|-----------|-------------|
| DEF         | Identifier | Defines a point in the program that can be jumped to within a subroutine | 

#### Using ``DEF``
``DEF`` can be used to define a point the program can jump to within a subroutine. ``DEF`` hides any subroutines of the same name. You cannot jump to a ``DEF`` in another subroutine.

For example:
```
main:
  JMP _here ; the program will jump to the HLT
  OUT 10 ; this will be skipped by the JMP
  DEF _here ; defines an address called _here
  HLT ; this is where the program will start when jumping to _here
```

``DEF`` inside of macros will hide other subroutines and ``DEF``s of the same name. For example:
```
@macro
test():
  JMP _here
  OUT 10
  DEF _here
  OUT 20

main:
  test ; This will jump to the _here defined in test rater than the _here defined in main
  DEF _here
  HLT
```

## Including other files
You can include other files by using ``@include <path>``. The path must be absolute from the ``src`` folder. For example, including a file ``src/fib.bread``, regardless of from where you include it from, would be ``@include fib.bread``. ``src/foo/bar.bread`` would be ``@include foo/bar.bread``.

There is no concept of namespaces. Any conflicting subroutines or macro names will throw an error.