The Opcodes, like the registers, are 5 bits long, and they describe the operation to be performed by the CPU emulator. Refer to the table below for more specific information. The opcode is always the first 5 bits of the instruction. Addresses are 22 bits long. 

**Opcodes: 5 bits**

**Registers: 5 bits**

**Memory Address: 22 bits**

| Opcode | Instruction Layout                                         | Meaning/Notes                                  |
| ------ | ---------------------------------------------------------- | ---------------------------------------------- |
| 00000  | opcode, remaining bits undefined                           | Halts the execution of the program             |
| 00001  | opcode, register, address                                  | Move value at predefined register into address |
| 00010  | opcode, register1, register2, remaining bits are undefined | register1 = register1 + register2              |
| 00011  | opcode, register1, register2, remaining bits are undefined | Compares register1 to register2 and sets CPU flags accordingly (these flags are inaccessible to the programmer |