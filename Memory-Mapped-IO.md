## Why use Memory Mapped IO?

In order to handle input/output with the console, this CPU emulator has specific sections of the address space reserved for input and output respectively. This allows the same instructions for accessing memory to be used with input and output, greatly simplifying the process dealing with IO. 

## The Output Address Space

The output address space starts at 536869411 (00011111111111111111101000100011 in binary) and ends at 536870911 (00011111111111111111111111111111 in binary), which occupies the last 1500 addresses of program memory. Since this memory is for output, the emulator will perform bit shifting operators to split the 32 bits up into four eight byte chunks in order to get the correct character to display. This quadruples the amount of output text that is possible in the output buffer at any given time, allowing for a maximum of 6000 characters at any given moment. 

## The Input Address Space

The input address space starts at 536867910 (00011111111111111111010001000110 in binary) and ends at 536869410 (00011111111111111111101000100010 in binary), which also occupies 1500 addresses of program memory. Once again, this allows for 6000 characters of input to be stored at any given moment because the emulator will divide the 32 bits up into four 8 bits segments, with each byte representing a character. The CPU will place the most recent input character (this is evaluated at the beginning of each program iteration so it is synced with each cycle of the program) to the leftmost available position. This means the 8 most significant bits in address 00011111111111111111010001000110 will be filled with the latest input character, and everything else will be shifted 8 bits to the right. 