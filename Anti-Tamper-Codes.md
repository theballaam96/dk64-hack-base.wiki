Inside the vanilla code, the game has various sections which test whether the vanilla code has been tampered with for whatever reason. The way the game normally does this is total up the values of the hex conversion of the ASM code between two addresses. If the sum doesn't match a specific value (The vanilla intended value), then it'll usually overwrite some code which will cause problems later on down the line.

This page serves as documentation for this:

***

| Check bounds | Check Code | Effect if triggered |
| ------------ | ---------- | ------------------- |
| 0x8060AC7C - 0x8060B110 | 0x80027678 (Menu Overlay) | `JR $ra` written to the start of `ExecuteScriptInstructions`<br />[Candy's Shop Glitch](https://www.youtube.com/watch?v=UVPX69b1Bc0&ab_channel=TJBlakely) | 
| 0xB0000454 | 0x8002999C (Menu Overlay) | `JR $ra` written to 0x80671880 <br /> Crash upon loading DK. Would remove collision<  <br /> Crash upon cutscene play |
| 0x80661054 - 0x80661260 | 0x800256D8 (Boss Overlay) | `ADDIU sp, sp, 0x38` written to 0x80627F04 | 
| 0x80611730 - 0x80611844 | 0x8060AECC | Forces Obj Timer to be 0, Prevents Mobility |
| 0xA00002E8 | 0x80611788 | ? |
| 0xB000045C | 0x600009E4 | ? |
