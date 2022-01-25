26x boot flow

[original FW]
1. 0x04 reset vector = 0xd9
2. [0xd8] jump to 0x7801 flash boot loader
3. check boot pin, if low go 0x1FFF0009 for BL mode
4. jump to bootloader 0x1FFF0101, which jumps back to 0xDD for the normal boot

***

[QMK jumploader]
1. 0x4 reset vector = 0xcd = _start
2. 
```
`void _start(void) {`
    `if (!firmware_valid() || bootloader_requested() || boot0_low() || key_held()) {`
        `/* Jump to the embedded bootloader */`
        `void (*recovery)() = (void*)SN32_BOOTLOADER_ADDRESS;`
        `recovery();`
    `} else {`
        `/* Jump to the firmware */`
        `jump_vector(SECOND_STAGE_VECTOR);  // jump 0x200 for normal boot`
    `}`
`}`
```
* Vector table
https://developer.arm.com/documentation/dui0497/a/the-cortex-m0-processor/exception-model/vector-table
* Instruction cycles
https://developer.arm.com/documentation/ddi0432/c/programmers-model/instruction-set-summary?lang=en
