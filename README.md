# Running Lambda on a ZX81
This repository provides a customized version of Lambda v1 AND v2 roms that can be used on a real ZX81. The overlay roms to be used with [OpenSpand](https://codeberg.org/NollKollTroll/OpenSpand) interface to turn your ZX81 into a Lambda 8300, including sound - and white text on black backgrund if enabled on OpenSpand.

# WHAT is SUPPORTED

## Plain ZX81 only
Makes your ZX81 behaves like a Lambda 8300 - either with rom v1 or v2. Loads from real tapes as well. Sound is not supported - and the display is black text on white background.

* Lambda 8300 rom v1 customized for ZX81 hardware (starts up with blinking cursor only).
* Lambda 8300 rom v2 customized for ZX81 hardware (starts with READY).

## HOW-TO - with standard ZX81
As these ROMs are 16KB (see later why) - you need to find a way to burn and fit these into your ZX81. Be aware that on a standard ZX81 additional hardware might be needed in order to display the full Lambda 8300 character set, which includes some replacements in form of gaming characters.

On standard ZX81 you only need one of the .ROM files.
* Lambda8300-rom-v1/CUSTOM.ROM
* Lambda8300-rom-v2/CUSTOM.ROM

## With OpenSpand interface fw 0.51.4
Overlay ROMs together with latest OpenSpand firmware 0.51.4 or higher, and they provides together the following features:

* Overlay adding support for CAT, LOAD and SAVE of programs from OpenSpand SD Card storage
* Lambda 8300 beeper support
* Lambda 8300 specific characters, as some of the standard ZX81 has been changed to more gaming oriented.
* Joystick support via OpenSpand

## HOW-TO - with OpenSpand
In order to prepare your setup for running as a Lambda 8300 using OpenSpand - choose between ROM v1 or v2:

* For ROM v1 - Copy Lambda8300-rom-v1/CUSTOM.ROM & CUSTOM.OVL to your SD Card
* For ROM v2 - Copy Lambda8300-rom-v2/CUSTOM.ROM & CUSTOM.OVL to your SD Card
* Copy MENUL1.P or MENUL2.P to your SD Card. This is a cut-down Lambda version of ZXPand Commander. Rom v1 looks for MENUL1.P and v2 looks for MENUL2.P
* Eventually copy other programs (in P format) to the SD Card.

Now assemble your setup and put the SD Card into the interface and power up. When ready you need to configure OpenSpand for this setup.
* Press 'config' button to activate the CONFIG program.

<table border="0">
 <tr>
    <td valign="top" width="50%">
      <ul>
        <li>A: Audio mode: Make sure to select one with "LAMBDA"</li>
        <li>J: Joystick LAMBDA V1 - to map the joystick interface to Lambda use</li>
        <li>V: If using the OpenSpand composite out, select VIDEO INV / BLACK BORDER for full true experience</li>
        <li>R: ROM CUSTOM (to use the above CUSTOM.ROM & OVL)</li>
        <li>C: CHAR RFSH FROM CHOSEN ROM</li>
      </ul>
      <br>
      Press Q to boot your ZX81 as a Lambda 8300. If you want the setup to be permanent, remember to press 'S' to save SETTINGS.
    </td>
    <td><img width="512" alt="OpenSpand Config" src="https://github.com/user-attachments/assets/e724bc63-c951-49fd-b338-320f6548e717" /></td>
 </tr>
</table>

# My current setup - ZX81, OpenSpand running a game for Lambda 8300
<img width="960" height="1280" alt="IMG_0064 Large" src="https://github.com/user-attachments/assets/be6d4ea6-52fa-48b9-a510-a5d7b6f7470e" />

# ERROR CODES
Lambda 8300 uses two-letter error reporting, these are mapped to the OpenSpand interface to use the corresponding ZX81 one-letter codes:

| ZX81 code | Standard ZX81 report | Lambda 8300 report | OpenSpand error (shown in inverse video) |
|---|---|---|---|
| 1 | NEXT without FOR | `NF` Next without For | Fatal disk error |
| 2 | Variable not found | `UV` Unidentified Variable | Internal error |
| 3 | Subscript wrong | `BS` Bad Subscript | Not ready (no card) |
| 4 | Out of memory | `OM` Out of Memory | Not found |
| 5 | Out of screen | `SF` Screen Full | No path |
| 6 | Number too big (arithmetic overflow) | `OV` OVerflow | Invalid name |
| 7 | RETURN without GOSUB | `RG` RETURN without GOSUB | Write protect |
| 8 | INPUT as a command | `II` Illegal Input | Exists |
| 9 | STOP statement | `ST` STopped | Boot error |
| D | BREAK, CONT repeats | `BK` BreaK | No FS |
| F | No program name supplied | `NA` no program NAme | Timeout |

# TECHNICAL NOTE - Why a 16KB ROM?
As the Lambda 8300 does NOT provide character bitmaps from the ROM, but the ULA, the 512 bytes used for this in the ZX81 has been used for actual code. The 512 bytes table needs to be somewhere in the ROM, in order to display the characters correct. Also the ZX81 needs some additional code during start up to initialize this properly, which has been placed in the upper 8K of the ROM. Doing this the changes to the Lambda rom can be at a minimum, which ensures compatibility with most programs that relies on the ROM content (calling known ROM functions for example).

# REFERENCES
Main source for a lot of inspiration to this work:

* Tynemouth work on getting Lambda rom to run on his [Minstrel 3](https://blog.tynemouthsoftware.co.uk/2019/12/a-minstrel-3-based-clone-of-the-lambda-8300-ZX81-clone.html), including his disassembly of the Lambda v1 rom.
* ZX81 ROM disassembly by [ZXSpectrumVault](https://github.com/ZXSpectrumVault/rom-disassemblies)
* Kio's website with also with [Lambda 8300](https://k1.spdns.de/Vintage/Sinclair/80/Clones/Lambda%208300%2C%20Hong%20Kong/)
* No$Cash documentation, including [Lambda 8300](https://problemkaputt.de/zxdocs.htm)
