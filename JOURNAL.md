---
title: "SH-ARM LAPTOP"
github: "https://github.com/HANZSEIO/SH-ARM-LAPTOP"
description: "ARM LAPTOP WITH RK3588 CHIP (on v1 we are not using bare RK3588 but we use SoM like CM3588 from friendlyelec for MVP and signal integration) but we provide a lot of features like 4g modem and 2x PCIE 1x 2.o 1x 3.0 x4 \nand this project will provide 4 PCB which 1x main carrier board, 1x flexible board, 1x daughter board, 1x 3s 1p battery management board with 10000Mah/cell around 111Wh when 3s 1p.\n\nand this project use some OEM component from realme book prime like a keyboard, touchpad and display cable :)."
created_at: "2026-12-01"
total_time: "55h 24m"
---

# SH-ARM-LAPTOP — Project Journal

> **Date:** 22/9/2026  
> **Project:** SH-ARM-LAPTOP  

---

## Resources

| File | Description |
|------|-------------|
| [`RESOURCE/PCB_PCB1_2026-09-21.png`](./RESOURCE/PCB_PCB1_2026-09-21.png) | PCB Layout |
| [`RESOURCE/3D_PCB1_2026-09-22.png`](./RESOURCE/3D_PCB1_2026-09-22.png) | 3D PCB Render |
| [`RESOURCE/Screenshot 2026-09-22 052102.png`](./RESOURCE/Screenshot 2026-09-22 052102.png) | Validation Screenshot |

---

*Journal generated 22/9/2026.*

# December 1, 2026: September 21, 2026: FOOTPRINT AND LIBRARY BUILD FOR CM3588
<!-- fabricate:entry 4297 -->

HELLO everyone i'm hanzs and at this time i build or make foot print for CM3588 BOARD with 4 BTB conn and a bit of BTB connector schematic for MAIN VDD and usbc 3.0:).

NOTE:
in this first entry i just build the library by my self and i will explain in another entry.

CM3588 BTB foot print build:
![](https://fabricate.hackclub-assets.com/6484e7a4e4b0a4fec63860e27cb5b02dc4738fb59ba343ab23efc30a1ec9c796/image-webp/Screenshot%202026-10-31%20174033.webp)

![](https://fabricate.hackclub-assets.com/33766e6cf3f6aaa7597f528dcb1e4742c50a6a868dac0002a96bd5f2cc2309a5/image-webp/Screenshot%202026-10-31%20173946.webp)


OH BTW i use a lot design reference already upload on github.

UH if you ask me question about: why you upload the entry in 1 dec instead the actual time you work? because this project first registered in Fallen hackclub but after i meet with my friend we decided to move fabricate hackclub :).

Timelapse: https://lapse.hackclub.com/timelapse/_QDJkmdAI9mg

**Total time spent: 3h 30m**

# December 1, 2026 (entry 2): September 23, 2026: POWER RAIL AND BTB SCHEMATIC
<!-- fabricate:entry 4298 -->

at this timelaps i build chematics for BTB connector Pin naming and power section in the power section i use 3 TPS564257 for VDD_3.3V, VDD_5V and VDD_3V3_PCIE. and LDO RT9193-18GB to convert VDD_3.3V to +1V8 for flash memory ic.

btw i upload this entry in 1 dec so there's not actual day i work on it.

uh i struggle when viewing a lot of schematic reference but for now nothing big problem so yeah thx god :).

BTB pin naming (i use actual CM3588 nas kit for pin naming reference!).

![](https://fabricate.hackclub-assets.com/65ea1445fb28ae21aa54fcf67a871b269d22ec47094a049f46e4ab7f772ec10b/image-webp/Screenshot%202026-10-31%20175018.webp)


POWER rail schematic TPS564257 (i use actual TPS564257 schematic and already uploaded in my github repo!)
![](https://fabricate.hackclub-assets.com/d9078cb6d619ed7ca0e7111ba8371d85d18aef73aa12b875bbc1d8bfee1ab6d9/image-webp/Screenshot%202026-10-31%20175039.webp)

if you want ask some question you can mail me at: hanzse02@gmail.com

Timelapse: https://lapse.hackclub.com/timelapse/3LC9-sZ0yjj_

**Total time spent: 3h 36m**

# December 2, 2026: October 4, 2026: IO schematic
<!-- fabricate:entry 4360 -->

Hello everyone on this slack journal i build or started again to edit SH-ARM LAPTOP MOTHERBOARD schematic and i think at this time i edit lot than before like a 2x usbc 3.0 (they can DP ALT mode), 1x HDMI OUT can support up to 8k60p, 1x HDMI MINI IN up to 4k60p, 1x sd card slot can use as a main internal storage after emmc, 1x PCIE e key support PCIE 2.0 and 1x PCIE m key support PCIE 3.0 4x
i think just that for this time thx everyone for read TS :).

SCHEMATIC: 

1. PCIE 2.0 (Wifi Card slots)
![](https://fabricate.hackclub-assets.com/96b29c972e182c2fea56b96336d4224f2d23ff6bc0c274eeb830cdca3df6759b/image-webp/Screenshot%202026-10-31%20182710.webp)

2. PCIE 3.0 (m.2 ssd slots)
![](https://fabricate.hackclub-assets.com/262ab9b9b90321949588edb367f5af114a506497cd022514d88283eb8b06d666/image-webp/Screenshot%202026-10-31%20182801.webp)

3. HDMI OUT1 (upto 8k60p)
![](https://fabricate.hackclub-assets.com/5dc7725979153258b0ef8cd7bbc5dd5227020bf3fad796d7e95f9e97c9c8b0d7/image-webp/Screenshot%202026-10-31%20183007.webp)

4. USB C (USB c1 and 2 use same schematic but different pin naming and both of them can use as charging port with FUSB for cc1 and cc2 controller).
![](https://fabricate.hackclub-assets.com/e591a59fae5e89e044df290625d8b2d93f187d4e8dc4f4c36bee0b8a19aa758c/image-webp/Screenshot%202026-10-31%20183247.webp)

DISCLAIMER: i wrote this devlog in dec1 bu i record this lapse in october 4.

Timelapse: https://lapse.hackclub.com/timelapse/nYxs0tsOvE9S

**Total time spent: 3h 30m**

# December 2, 2026 (entry 2): November 1, 2026: add component for HDMI RX, TX and SD card
<!-- fabricate:entry 4361 -->

added component for SD card and HDMI like a esd diode, transistor and other component like Resistor and capacitor for support component which I hadn't added before :).

maybe i spent to much time on this session just for 3 schematic edited because i need to check and re check with the reference schematic from FriendlyELEC NAS Kit.

and i think just that for these session, BTW i also forgot to record for the PCB Layout and positioning so maybe i'll explain in the next dev log with more detailed :).

WHAT I CHANGED:
1. SD card schematic:
![](https://fabricate.hackclub-assets.com/f4496124ec6fc1b70ce1bb827218949787d2bd78387f482aa90cae08c1dae2fd/image-webp/Screenshot%202026-11-01%20233029.webp)
2. HDMI RX1 schematic:
![](https://fabricate.hackclub-assets.com/8236fcbfe69c5620e30ca75e08598f4c911866c6b60133f0b1e92a4a4d97310e/image-webp/Screenshot%202026-11-01%20232355.webp)
3. HDMI TX schematic:
![](https://fabricate.hackclub-assets.com/9a13646713cb91e34e691bf1e7f2e8ff9404df3260271508d6581046bd52d360/image-webp/Screenshot%202026-11-01%20232342.webp)
DISCLAIMER: i wrote this devlog in dec1 bu i record this lapse in november 1.

Timelapse: https://lapse.hackclub.com/timelapse/FzrXsPnotN8v

**Total time spent: 1h 36m**

# December 2, 2026 (entry 3): November 2, 2026: schematic for CHARGER section use BQ25713B
<!-- fabricate:entry 4362 -->

Hello! on this session i built schematic for CHARGER section use BQ25713B ic, why? because i use 3s which is 12.6V on full charge and BQ25713B CC/CV can support 2~4s battery and they can support VBUS up to PD3.0/2.0.

maybe the schematic not finished yet but i still learn how this BQ25713B work perfectly :).

There's Actual screen shoot i work:

1. BQ25713B schematic:
![](https://fabricate.hackclub-assets.com/e62a0edf3ca3dcead9305ff2436ea5e29b3a5931ed974678095cc95abef81ca3/image-webp/Screenshot%202026-11-03%20235446.webp)
2. 10pin JST connector for Battery con:
![](https://fabricate.hackclub-assets.com/bc90e0e6b7847151e612b550cd9ebb2f6dd2851483158a943ab5bd58395fd8cd/image-webp/Screenshot%202026-11-03%20235454.webp)
and maybe i struggle with BQ25713B schematic and i need learn more how this thing work perfectly so i need more time haha.

Timelapse: https://lapse.hackclub.com/timelapse/erGV1hgws4aA

**Total time spent: 1h 6m**

# December 2, 2026 (entry 4): November 12, I2C mapping
<!-- fabricate:entry 4369 -->

Hello long time no see yea hehe. in this session i just build a I2C mapping after updating design of system architecture of EC and now i use PIO (Programmable Input Output) for get 3 more i2c. but why i need 3 more i2c? because i need 2 i2c bus for 2 usb c pd controller fusb302Bmpx and this usb c pd controller can't use same i2c bus so i built more i2c bus with PIO than TI TCA9548ARGER for more better costs.

and on this session i add 256Mbit/32MB NOR flash for save the DTB and my custom UEFI.

and i think just for that on this session and maybe i a bit struggle with my intern project so yeah i need more time for this project and maybe this project will be finished on 28 Nov.

There's the actual photo when i work.
1. EC:
![](https://fabricate.hackclub-assets.com/85c02283ea70c52df0ba50a57f136f42a79f4a77c595834507b2d69eb0d2b7e9/image-webp/image.webp)
2. NOR FLASH:
![](https://fabricate.hackclub-assets.com/96a8c22d0b9d3e69f77f17f250b647e811d3ee17d564c37101291b3793502e71/image-webp/w.webp)

Timelapse: https://lapse.hackclub.com/timelapse/hEdJmUo5XDyZ
Timelapse: https://lapse.hackclub.com/timelapse/O6YbkiLaBfEX
Timelapse: https://lapse.hackclub.com/timelapse/uiPHHFwN_N2e

**Total time spent: 5h**

# December 2, 2026 (entry 5): November 17 2026: component replacement and power rail audit
<!-- fabricate:entry 4375 -->

Hello longtime no see yea, because i have a lot of homework hehe.

BTW on this session i started with remove the ch334 to ch335 and after that i started to layout the EC, KBC and the CH335 and yea just that. simple right?

But why i remove the CH335? because ch335 have more documentation and open source project so i can see the other project i can copy hehe.

and maybe you see the TPS564257DRLR ic next session i will remove that and move to a 2 buck converter with internal LDO so they can make my board more simple and i can add more feature with more space.

oh yea if you want to see the system architecture you can see in the actual github repository so you can find resource of reference and etc.

GALERY:
![](https://fabricate.hackclub-assets.com/efd24c75ae044c0ebacc0ecf1b229f8ebf75c7679dd59ba45f5b05ebe41558f9/image-webp/Screenshot%202026-11-17%20at%2012.38.44.webp)
![](https://fabricate.hackclub-assets.com/75f419ab7d2b39ea8c6cfc8b1f70024098109df1fb4d99fab93a90cefeb09c80/image-webp/Screenshot%202026-11-17%20at%2012.38.16.webp)
![](https://fabricate.hackclub-assets.com/68427308a048741db74ccbf040c4b7cfd5d31a9f2063a64a46d5b9489dd1c9ef/image-webp/Screenshot%202026-11-17%20at%2012.37.44.webp)
![](https://fabricate.hackclub-assets.com/864e9a4879b62155394008f2c59040d685aa64bd45d4d20d2db9996555d1fd82/image-webp/Screenshot%202026-11-17%20at%2011.10.29.webp)

and maybe just that for today yea hehe.THX.....

Timelapse: https://lapse.hackclub.com/timelapse/7ZCM6krSBUeE

**Total time spent: 3h 30m**

# December 2, 2026 (entry 6): November 23, 2026: POWER SECTION REV2
<!-- fabricate:entry 4378 -->

HELLO! on this journal 23 NOV, i make a new rev for a power section schematic and layout. and what's inside the rev2? the rev2 provide a more proper power rail ic using TPS51396ARJER, but why using TPS51396ARJER? because they can provide wide range input voltage and support up to 8A and there's more than enough for turning on the SH-ARM laptop normally and when full load.

maybe before i using TPS51396ARJER i struggle to fill the power rail correctly so yeah after all of that i use TPS51396ARJER because a simple implementation and wide voltage support 5-25V.

GALERY:
![](https://fabricate.hackclub-assets.com/381d12b133d82972dd10affeb22a64d18257920322704350b44f5924d40203e7/image-png/Screenshot%202026-11-23%20at%2003.22.25.png)
![](https://fabricate.hackclub-assets.com/fbaf1b61f8feccd05445d7a780ef467e399090f5f10a3c6e05358b26c719523f/image-png/Screenshot%202026-11-17%20at%2011.10.29.png)
if you ask me why just 2 photo? because i forgot to make a dev log at that time. so hopefully you guys know the problem.

i have intern project soo yeah i need more time to build this thing.!

Timelapse: https://lapse.hackclub.com/timelapse/eaM6i9bTM0cO
Timelapse: https://lapse.hackclub.com/timelapse/JUSI7q4K_j1b

**Total time spent: 6h 30m**

# December 3, 2026: November 23, 2026: RefCLK PCIE, USB MUX, and FSPI LAYOUT
<!-- fabricate:entry 4527 -->

Hello. on this devlog i build a layout for PCIE REFCLK PI6C557-05BLE, PCIE 3V3 VDD, USB MUX CH335F, and FSPI 32/64MB.

i use FriendlyELEC schematic for REFCLCK PI6C557-05BLE but maybe i'll remove and put a better one for more quality. and i use TPS51396ARJER for main power rail SSD and Wifi Pcie, but why i use TPS51396ARJER? because this ic its same as main power rail so we can minimize extra component variable in boom.

but maybe i struggle when placing the PCIE power rail for better EMC and better power quality for PCIE device.

and here's the actual screenshot i work at.

PCIE REF CLOCK:
![](https://fabricate.hackclub-assets.com/48db181e1cafc3ae162150f8d05675fec9afbb16b87331af215554555654de63/image-png/Screenshot%202026-12-03%20at%2006.40.25.png)
![](https://fabricate.hackclub-assets.com/815f801c4780f8c806049c2d502e8303e33f80758574cc905e3de8cc8a9805a4/image-png/Screenshot%202026-12-03%20at%2006.42.45.png)


and i'm really sorry when my devlog just like this because i need to manage my other intern project so. yeah i'll make a better one devlog ASAP. :)

Timelapse: https://lapse.hackclub.com/timelapse/GZmev9PfqoDp

**Total time spent: 2h 24m**

# December 5, 2026: November 28, 2026: SCHEMATIC AND POWER ROUTING SECTION
<!-- fabricate:entry 4695 -->

Hello. in this devlog i build scheatic and routing for power section and i'm not just updating the schematic but i update the usbc pd controller to fully usbc pd sink controller TPS25751SRSMR, but why i need to migrate fusb302bmpx to TPS25751SRSMR? because i need independent BTB (back to back) mosfet for blocking VBUS usbc 1 to VBUS usbc 2 controller and the other usefull feature its.. automaticly turned on when no battery so we can use the SH-ARM LAPTOP when the battery its die soo this thing is use full because when we use fusb302bmpx we need to manual negotiate first with mcu but when the battery is die they can't negotiate soo there's TPS25751SRSMR is usefull.

and i'm update charger controller schematic BQ25713 i added the mosfet AON7544 for CHG ACN and VOUT to VSYS AND AON7409-MS for battery boost charger. i use BQ25713 schematic reference and i'll check again with multiple time because i need to find the crucial bug or bad schematic before i subbmit the design to fabricate QC team :).

thre's the actual screen shoot when i work! BTW i write this devlog in dec 5 soo maybe late for devlog because i have alot task in hihscool.

BQ25713 schematic:
![](https://fabricate.hackclub-assets.com/5a6693fc4d2219fcc00320628479f5efe9d57a8e1eb7ad8f37255f101c87f4cf/image-png/image.png)
TPS25751 schematic:
![](https://fabricate.hackclub-assets.com/f87021a8b56355f61c8c36dd3af6c9f9dada7ab3fdee9d620304273bb54714f6/image-png/image.png)
TPS25751 layout:
![](https://fabricate.hackclub-assets.com/c43498353e76a7d7b7cffb24238dd220b7b07530faf2cb7a9a6f895c5c6da9a8/image-png/image.png)
TPS25751 BOARD 3D:
![](https://fabricate.hackclub-assets.com/cbac5f28b2279d91a9ac27169e256bc17f1128a0ac3a56ca1b29cee9f7a9f1e5/image-png/TOP.png)
![](https://fabricate.hackclub-assets.com/b08ff3dc8fe32919a9bf0441c59b1208b7e0e823052f88e49d40d71f052467c3/image-png/SIDE.png)

and just that maybe for this devlog! bye....

Timelapse: https://lapse.hackclub.com/timelapse/bI6pNvI26p4K

**Total time spent: 11h 18m**

# December 7, 2026: December 1-3, 2026: EC & KBC MIGRATION RP2040 TO STM32F407
<!-- fabricate:entry 4932 -->

after i evaluate schematic and motherboard layout, i have a problem about space like yea i know the board size is 200x100 for 6 layer thats big right, but after i build a layout for Embedded controller and Keyboard Controller i see the major problem its a space we using 2 ic rp2040 for seperate function and different communication the ec using SPI and Keyboard use usb 2.0 that's a problem we need more resource for that so after i evaluate the schematic and layout i decide to use a single ic for both of them and.. yea after i seing alot of MCU and EC chip i decided to use STM32F407VET, but why i use  STM32F407VET? because they have a lot of GPIO we can use for 2 SPI, 3 I2c with SMBus support and more useable GPIO for Keyboard matrix.

and maybe just that for this devlog.

![](https://fabricate.hackclub-assets.com/7d0bfead58f3dfcc0666c7ab086708dccdf916934b675fdb8725331ec12186b7/image-png/SCH_Motherboard_3-EC_2026-12-07.png)

Timelapse: https://lapse.hackclub.com/timelapse/E6dCrOztDCVN
Timelapse: https://lapse.hackclub.com/timelapse/Pmic3wJgz8Mw
Timelapse: https://lapse.hackclub.com/timelapse/PRN97i_5TrpK

**Total time spent: 8h 18m**

# December 12, 2026: DECEMBER 4-7, 2026: EC Virtual BTN and KB MUX pin mapping
<!-- fabricate:entry 6022 -->

hello, today just simple work and light:
1. pin mapping for keyboard MUX (30 pin mux).
2. Virtual button using 2n7002 fet.
3. positioning and layouting ec component vcap and decoupling capacitor.

just that! yeah hehe, i have exam at dec 9 so i need to prepare for exam :)

here's actual screenshot:
![](https://fabricate.hackclub-assets.com/bde3e3681659916b7dadd4fda22f6a85bb7d5732e377cc00dd36e959bb1600a4/image-png/SCH_Motherboard_4-EC_2026-12-12.png)
![](https://fabricate.hackclub-assets.com/26c6d69e4863fa20aac68c8390d4b4d1916f9e38ccafd9d7e1e4321efc0d413c/image-png/image.png)

okay just that!

Timelapse: https://lapse.hackclub.com/timelapse/RWR29Cg7VBbs
Timelapse: https://lapse.hackclub.com/timelapse/W5Kf3dltDkui

**Total time spent: 3h 18m**

# December 12, 2026 (entry 2): DECEMBER 9-11, 2026: 40p I-PEX eDP schematic
<!-- fabricate:entry 6024 -->

eDP I-PEX 40P schematic (fully DP lane) i'm not using touch screen so i use 4 lane eDP for more display resolution up to 4K 60Hz, you can use BOE NV140DRM-N61 2240×1400 native use I-PEX 40PIN 4 lane or BOE NV140WUM-N42 1080x1200 using 40PIN to 30PIN eDP I-PEX converter.

i'm still struggle with the pin mapping so maybe when i found some problem or incompatible panel i'll make a revision for eDP schematic :).

here's the actual screenshot:
![](https://fabricate.hackclub-assets.com/6a0084b0a2478d3322e41afbbd2d38b4b02c8a164996d7b60211fb99ae3d0c1b/image-png/SCH_Motherboard_6-DISPLAY_2026-12-12.png)

mail me for more information: hanzse02@gmail.com

Timelapse: https://lapse.hackclub.com/timelapse/hVvHN7y0Dch0
Timelapse: https://lapse.hackclub.com/timelapse/JAwc-xzJF86s

**Total time spent: 1h 48m**
