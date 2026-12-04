# Shenzhen Explorer Cyber-Badge

![Full 3D Assembly](assets/cyber_badge_full_3d_assembly.png)

Hi, I am Arfat Ansari and this is my Shenzhen Explorer Cyber-Badge project for Hack Club Fallen and Maker Faire Shenzhen 2026. Going to Maker Faire Shenzhen and seeing Huaqiangbei in person has always been a big dream for me because it is basically where hardware people from all over the world meet up, so I wanted to bring my own custom board to carry around on the floor.

Most conference badges I have seen before only blink two or three LEDs or show static text on a tiny screen, and then after the event ends they just sit inside a drawer forever. I wanted to build something I would actually keep using in my pocket every day, so I decided to make a small ESP32-S3 handheld that works as a mini arcade console, a 2.4GHz Wi-Fi packet radar and a badge-to-badge wireless communicator inside one 2-layer PCB and a 3D printed case.

## Full 3D Assembly and Case Design

I modeled the enclosure in Blender (`cad/cyber_badge_case.blend`) as a tight two-piece shell so the electronics do not rattle around when you put it in your pocket or wear it on a lanyard. You can see the full closed 3D assembly at the top of this page and the exploded view right below showing how all the parts sit inside.

![Exploded 3D Assembly](assets/cyber_badge_3d_exploded_stack.png)

The front shell holds the 1.69 inch IPS screen bezel cleanly and has separate cutouts for the four D-pad buttons on the left and the A and B buttons on the right. Below that sits the blue 2-layer PCB with the ESP32-S3, tactile switches, buzzer and USB-C connector. The bottom shell holds the 3.7V 500mAh LiPo battery inside the floor pocket and leaves a clean notch along the side so the USB-C port is easy to plug in for charging or flashing code, with grip ribs on the sides and four brass inserts in the corners for M3 screws.

You can check the Blender file and printable STLs in [`cad/`](cad):
- [`cad/cyber_badge_case.blend`](cad/cyber_badge_case.blend)
- [`cad/cyber_badge_upper_shell_print.stl`](cad/cyber_badge_upper_shell_print.stl)
- [`cad/cyber_badge_lower_shell_print.stl`](cad/cyber_badge_lower_shell_print.stl)

## Games and 2.4GHz RF Scanner Screenshots

When you switch it on, it boots into a launcher menu on the 240x280 ST7789 SPI display where you move up and down with the D-pad and press A to open anything. I did not want it to just have a single static demo screen, so I wrote six classic mini games along with the RF radar and a diagnostics check screen inside [`firmware/`](firmware).

![Cyber-Badge Games and RF Radar Screenshots](assets/cyber_badge_games_grid.png)

Inside [`firmware/main.cpp`](firmware/main.cpp) and [`firmware/include/`](firmware/include), here is what runs on the board:
- Shenzhen Invaders (`invaders.h`), where you move a cyan fighter left and right at the bottom and press A to shoot yellow lasers at two rows of aliens marching across the screen.
- Cyber Snake (`snake.h`), which uses the 4-way D-pad on a 12px grid, speeds up gradually as you eat yellow pellets and lets you hold A for faster movement.
- Cyber Breakout (`breakout.h`), with four colored rows of bricks, paddle bounce physics based on where the ball hits and three lives.
- Flappy Drone (`flappy.h`), where you tap A or Up to fire the thruster and fly between moving magenta pillars.
- Highway Racer (`racer.h`), a top-down car dodging game with three traffic cars, scrolling road stripes and a speed boost when holding A.
- Cyber Blocks (`tetris.h`), a 10x18 Tetris matrix with all seven pieces, A button rotation, Down for fast drop and row clears.
- 2.4GHz RF Packet Radar (`radar.h`), which draws a sweeping green radar circle while running background Wi-Fi channel scans to count nearby networks and also broadcasts my badge ID over ESP-NOW so two badges near each other can discover each other without any router.
- Badge Diagnostics (`main.cpp`), a quick screen showing ESP32-S3 clock, 8MB flash, PSRAM check, display info and button testing.

For sound, I wired a tiny SMD piezo buzzer (`audio.h`) to play square wave tones with `tone()` for laser pews, explosions, menu clicks and the boot tune, and the buttons use 25ms software debouncing (`input.h`).

## Hardware, Schematic and EasyEDA Source Files

I went with the ESP32-S3-WROOM-1-N8 module because it gives dual cores, 8MB flash, Wi-Fi and ESP-NOW out of the box, plus enough GPIO pins so the SPI screen and all six buttons get their own lines without messy multiplexing. The PCB is 98mm x 74mm on 2 layers with ground pours on both sides, short SPI lines from the ESP32-S3 to the 8-pin IPS header and a copper keepout zone under the PCB antenna so the wireless signal does not get blocked.

![PCB 3D Layout](assets/cyber_badge_pcb_3d.png)

On the power circuit, USB-C brings 5V in through a 16-pin receptacle with two 5.1k pull-down resistors on CC1 and CC2. Because if you leave those two resistors out, modern USB-C laptop chargers just stay at 0V instead of turning on 5V. From there, power goes to a TP4056 IC to charge the LiPo cell through a JST-PH connector (with red and blue LEDs for charge status) and an ME6211 3.3V 500mA LDO regulator to give a steady 3.3V supply to the microcontroller and display. Full GPIO pins are listed in [`hardware/pinout.md`](hardware/pinout.md).

![Circuit Schematic](assets/cyber_badge_schematic.png)

I added the EasyEDA Pro source project files along with the JLCPCB Gerber zip to the repo:
- EasyEDA Pro archive: [`hardware/easyeda/Shenzhen-Explorer-Badge.epro2`](hardware/easyeda/Shenzhen-Explorer-Badge.epro2)
- EasyEDA Pro database project: [`hardware/easyeda/Shenzhen-Explorer-Badge.eprj2`](hardware/easyeda/Shenzhen-Explorer-Badge.eprj2)
- Production Gerbers zip: [`Gerber_PCB1_2026-11-02.zip`](Gerber_PCB1_2026-11-02.zip)

## Parts Cost and Flashing the Code

Every part with LCSC and AliExpress links is in [`bom.csv`](bom.csv). Total project cost comes out to around $70.00 USD, which covers getting 10 PCBs fabricated at JLCPCB, the ESP32-S3, ST7789 screen, TP4056, ME6211, 0805 passives, switches, WS2812B LEDs, 500mAh LiPo battery, international shipping to India with customs buffer and a basic 60W soldering iron kit so I can actually solder and test it at home.

To build and upload the firmware, open this folder in VS Code with PlatformIO ([`platformio.ini`](platformio.ini)), plug in USB-C and run `pio run --target upload`.

## Note on Documentation and Help Used

I wrote this README and my build notes myself, and used Grammarly to fix spelling mistakes and clean up grammar where needed. While building the firmware and schematic, I also took around 5 to 10% AI help mainly for understanding concepts and debugging hardware or display issues.
