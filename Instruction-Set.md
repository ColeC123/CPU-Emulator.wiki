The Opcodes, like the registers, are 5 bits long, and they describe the operation to be performed by the CPU emulator. Refer to the table below for more specific information. The opcode is always the first 5 bits of the instruction. Memory operations follow the order destination then source, which is based on intel syntax.

**Opcodes: 5 bits**

**Registers: 5 bits**

**There are 2^32 disk addresses, since that is the maximum possible number of permutations for a 32 bit integer**

**The maximum memory location that can be accessed is 2^29 - 1 (536870911). This limit was set so that the program takes up approximately 2GB of RAM, which should allow it to feasibly run on most modern machines, while also allowing it have a large amount of memory.**

**When an instruction includes two registers, the same register can be used in both places if that is desired, such as adding a register to itself**

**Unconditional jump can be achieved by setting the rip (instruction pointer) register equal to the desired memory address**

| Opcode | Instruction Layout                                         | Meaning/Notes                                  |
| ------ | ---------------------------------------------------------- | ---------------------------------------------- |
| 00000  | opcode, remaining bits are undefined                       | Halts the execution of the program             |
| 00001  | opcode, register1, register2, remaining bits are undefined | Move value at address contained in register2 into register1 |
| 00010  | opcode, register1, register2, remaining bits are undefined | register1 = register1 + register2              |
| 00011  | opcode, register1, register2, remaining bits are undefined | Compares register1 to register2 and sets CPU flags accordingly (these flags are inaccessible to the programmer) |
| 00100  | opcode, condition (5 bits), register, remaining undefined  | jumps to the address stored in the specified register if the specified condition is met |
| 00101  | opcode, register1, register2, remaining bits are undefined | register1 = register1 - register2              |
| 00110  | opcode, push = 0 and pop = 1 (1 bit), register, remaining bits are undefined | [see how the stack works on this CPU emulator](https://github.com/ColeC123/CompilerTest/wiki/The-Stack) |
| 00111  | opcode, register1, register2, remaining bits are undefined | Memory address specified by register1 has its value set equal to value in register2 | 
| 01000  | opcode, register1, register2, remaining bits are undefined | register1 = register1 >> register2 (the value in register1 is bitshifted right by the value in register2, and the result is stored in register1. This is a logical bitshift right, meaning the left is always filled with 0s) |
| 01001  | opcode, register1, register2, remaining bits are undefined | register1 = register1 << register2 (the value in register1 is bitshifted left by the value in register2, and the result is stored in register1. The right is always filled with 0s) |
| 01010  | opcode, register1, register2, remaining bits are undefined | register1 = register1 & register2 (bitwise and with the two registers; the result is stored in register1) |
| 01011  | opcode, register1, register2, remaining bits are undefined | register1 = register1 ^ register2 (bitwise xor with the two registers; the result is stored in register1) |
| 01100  | opcode, register1, register2, remaining bits are undefined | register1 = register1 | register2 (bitwise or with the two registers; the result is stored in register1) |
| 01101  | opcode, register1, register2, remaining bits are undefined | register1 = ~ register2 (bitwise not with the two registers; the result is stored in register1) |
| 01110  | opcode, register1, register2, remaining bits are undefined | register1 = register2 (value in register1 is set equal to value in register2) |
| 10000  | opcode, register1, register2, remaining bits are undefined | register1 = register1 * register2 |
| 10001  | opcode, register1, register2, remaining bits are undefined | register1 = register1 / register2 |
| 10010  | opcode, register, remaining bits are undefined             | The value of rip (instruction pointer) is pushed onto the stack as the return address, and the program jumps to the specified address contained in the register. This instruction is used for calling functions |
| 10011  | opcode, register, (constant value known at the time of programming, 22 bits) | Sets the specified register equal to the specified constant value that is known at the time of programming |
| 10100  | opcode, register1, register2, remaining bits are undefined | load value at disk address contained in register2 into register1 |
| 10101  | opcode, register1, register2, remaining bits are undefined | store value contained in register2 at disk address contained in register1 |