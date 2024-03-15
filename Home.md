# General Info
The language is similar to assembly, but is specialized for working with the breadboard computer. The program includes a compiler and simulator.

# Using the Program
- To create a new project, run ``BreadLang new`` inside of an empty folder. **This will not create a new folder!**
- To build the program, run ``BreadLang build``. This will generate ``bin/program.crumbs``
- To run the program in the simulator, run ``BreadLang run``. 
  - There is also a debug mode that slows down the computer and outputs every instruction. Enable it by adding the ``--debug`` flag.

# The Computer
The computer is 8 bit and contains four general purpose registers: ``A``, ``B``, ``H``, and ``L``. The computer has 16 bit addresses for the memory and rom. There is also an 8 bit stack pointer. Some instructions use `H` and `L` as the high and low byte for dynamically selecting addresses.
