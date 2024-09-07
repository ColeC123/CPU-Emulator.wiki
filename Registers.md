Registers have an associated binary number with them, and they are 5 bits long. Their associated numbers are used as an index in an array in the actual code implementation of the CPU emulator. This enables efficient modification of the registers. Below are the available registers to be accessed.

| register | binary value | Typical Usage or Purpose                                                                                                   |
| -------  | ------------ | -------------------------------------------------------------------------------------------------------------------------- |
| rax      | 00000        | accumulator register: used for storing intermediate results of arithmetic and logical operations                           |
| rbx      | 00001        | base register: stores the location of a position in memory. Can also be used more generally                                |
| rcx      | 00010        | program counter register: it can be used a counter or to hold intermediate value during calculation                        |
| rdx      | 00011        | data register: store and manipulate data with this register                                                                |
| rsi      | 00100        | source index register: it useful for storing memory address of source array                                                |
| rdi      | 00101        | destination index register: useful for storing memory address of destination or target array                               |
| rbp      | 00110        | base pointer register: points to the base of the stack, and memory values on the stack can then be accessed relative to it |
| rsp      | 00111        | stack pointer register: always points to memory address of last item pushed onto stack                                     |
| r1       | 01000        | General Purpose Register (use it as you'd like)                                                                            |
| r2       | 01001        | General Purpose Register (use it as you'd like)                                                                            |
| r3       | 01010        | General Purpose Register (use it as you'd like)                                                                            |
| r4       | 01011        | General Purpose Register (use it as you'd like)                                                                            |
| r5       | 01100        | General Purpose Register (use it as you'd like)                                                                            |
| r6       | 01101        | General Purpose Register (use it as you'd like)                                                                            |
| r7       | 01110        | General Purpose Register (use it as you'd like)                                                                            |
| r8       | 01111        | General Purpose Register (use it as you'd like)                                                                            |
| rip      | 10000        | instruction pointer register: it stores the address of the next instruction to be executed, and can be used for rip (instruction pointer) relative addressing                                                                                                              |
