## Introduction
GMMK Full/TKL VIA + OpenRGB all in one solution. Now we have full keyboard config functionality: config keymap/macro by VIA and RGB effects by OpenRGB.

![](https://media.discordapp.net/attachments/817767064311431189/903604312482144256/unknown.png)

## Benefits compared to stock FW
1. VIA: fully customizable keymap
2. OpenRGB: fully customizable RGB effects
3. QMK: Better performance and input latency (if u can feel it)

## Prepare
**1. Install VIA https://github.com/the-via/releases/releases/tag/v1.3.1**
* File -> Import keymap to let the keyboard detected
* VIA Keymaps (kudos to Dorek)
    * FULL  [ANSI](https://cdn.discordapp.com/attachments/817767064311431189/912654578623848448/VIA_gmmk_full_ansi.json)
[ISO](https://cdn.discordapp.com/attachments/817767064311431189/912654578820984832/VIA_gmmk_full_iso.json)
    * TKL   [ANSI](https://cdn.discordapp.com/attachments/817767064311431189/912654533669302342/VIA_gmmk_tkl_ansi.json)
[ISO](https://cdn.discordapp.com/attachments/817767064311431189/912654533962907648/VIA_gmmk_tkl_iso.json)
    * Compact

**2. Install OpenRGB**
* Download Pipeline Version [click me](https://openrgb.org/index.html#pipeline)
* [MUST] Setup OpenRGB as follows [click me](https://media.discordapp.net/attachments/817767064311431189/915942015093575700/unknown.png)

**3. Install QMK FW https://github.com/gloryhzw/qmk_tool/wiki/Flash-26X-QMK-firmware**
* Use the QMK FW here
* FULL
    * REV2 [ISO](https://cdn.discordapp.com/attachments/817767064311431189/916684746375983104/gmmk_full_rev2_via.bin)
     [ANSI](https://cdn.discordapp.com/attachments/817767064311431189/913928975833767988/gmmk_full_rev2_via.bin)
    * REV3 [gmmk_full_rev3_via.bin](https://cdn.discordapp.com/attachments/817767064311431189/905055602349322291/gmmk_full_rev3_via.bin)
* TKL
    * REV2 [ANSI](https://cdn.discordapp.com/attachments/817767064311431189/924519319788994580/gmmk_tkl_rev2_via_ansi.bin) 
[ISO](https://cdn.discordapp.com/attachments/817767064311431189/1006565572508659712/gmmk_tkl_rev2_via.bin)
    * REV3 [ANSI](https://cdn.discordapp.com/attachments/817767064311431189/912375793127157860/gmmk_tkl_rev3_via_ansi.bin)
[ISO](https://cdn.discordapp.com/attachments/817767064311431189/912376425129074688/gmmk_tkl_rev3_via_iso.bin)

    If there are double key issues, try these
    * [REV2 TKL ANSI (debounce 5)](https://discord.com/channels/805578807477534750/811894380600229958/1008338592734646303)

* Compact
    * REV2 [ISO](https://cdn.discordapp.com/attachments/817767064311431189/923924452209750086/gmmk_compact_rev2_via.bin)
    * REV3 [ISO](https://cdn.discordapp.com/attachments/817767064311431189/923924452444635146/gmmk_compact_rev3_via.bin)

## Description
**The keyboard defaults in OpenRGB mode. **To connect it to VIA, you have to switch to VIA mode by FN+Q combo key.****
**FN+Q is a toggle to switch between OpenRGB mode and VIA mode. Remember, do not run VIA and OpenRGB programs at the same time, only one at a time.**

Note: 
1. If anything goes wrong, hold ESC before plug in the keyboard and wait for 3 seconds and then release ESC to reset VIA settings.
2. V/I/A keys go white in VIA mode for indication.
3. Try to connect the keyboard directly to PC USB ports if can't connect to VIA.

## Source code
https://github.com/gloryhzw/qmk_tool/wiki/Changes-for-VIA-OpenRGB-Hybrid

## Reference
* Join the discord https://discord.com/channels/805578807477534750/817767064311431189
* How to use VIA https://www.keychron.com/blogs/archived/how-to-use-via-to-program-your-keyboard
* Create VIA json keymap https://get.vial.today/docs/porting-to-via.html