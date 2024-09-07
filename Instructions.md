Registers have an associated binary number with them, and they are 5 bits long. Their associated numbers are used as an index in an array in the actual code implementation of the CPU emulator. This enables efficient modification of the registers. Below are the available registers to be accessed.

| register | binary value | Typical Use or Purpose                                                                                                     |
| -------  | ------------ | -------------------------------------------------------------------------------------------------------------------------- |
| rax      | 00000        | accumulator register: used for storing intermediate results of arithmetic and logical operations                           |
| rbx      | 00001        | base register: stores base location of the stack in memory. Data pushed on stack can be accessed relative to this position |
| rcx      | 00010        |
| rdx      | 00011        |
| rsi      | 00100        |
| rdi      | 00101        |
| rbp      | 00110        |
| rsp      | 00111        |
| r1       | 01000        |
| r2       | 01001        |
| r3       | 01010        |
| r4       | 01011        |
| r5       | 01100        |
| r6       | 01101        |
| r7       | 01110        |
| r8       | 01111        |
| rip      | 10000        |

*Note: The following register purposes are conventions based on real computers. They have predefined
purposes, but can in general be used with any of the operations pertaining to the registers.

rax = accumulator register (used for storing intermediate results of arithmetic and logical operations) = 00000

rbx = base register (used for storing memory address of first location of data in program. You can then access data relative to the base register) = 00001

rcx = program counter register (can be used a counter or to hold intermediate value during calculation) = 00010

rdx = data register (store and manipulate data with this register) = 00011

rsi = source index register (useful for storing memory address of source array) = 00100

rdi = destination index register (useful for storing memory adddress of desitnation or target array) = 00101

rbp = base pointer register (points to the base of the stack (memory)) = 00110

rsp = stack pointer register (points to memory address of last item pushed onto stack) = 00111

The Next 8 registers are general purpose. Use them any way you'd like. (This is subject to change possibly)

r1 = 01000

r2 = 01001

r3 = 01010

r4 = 01011

r5 = 01100

r6 = 01101

r7 = 01110

r8 = 01111

rip = 10000 = instruction pointer (stores the next instruction to be executed. Can also be used for relative addressing. Should not be modified directly)
