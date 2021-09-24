Welcome to the qmk_tool wiki!

26x boot flow
[original FW]
1. 0x04 reset vector = 0xd9
2. [0xd8] jump to 0x7801 flash boot loader
3. check boot pin, if low go 0x1FFF0009 for BL mode
4. jump to bootloader 0x1FFF0101, which jumps back to 0xDD for the normal boot