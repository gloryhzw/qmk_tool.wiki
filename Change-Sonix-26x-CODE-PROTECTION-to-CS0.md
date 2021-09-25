1. Change 0x1FFF2000 to 0 (flash write). **All 32 KB flash will be zeroed. YOU HEARD MY WORDS. **
2. Connect SWD and openocd "reset halt"
3. Follow https://github.com/gloryhzw/qmk_tool sonix_swd_flash.py to restore jumploader and 0x7800 bootloader
the 26x 0x7800 bootloader is the same (the one on the github), but remember to use your own jumploader.

