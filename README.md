# Shenzhen Explorer (Cyber-Badge)

![Full 3D Assembly](assets/cyber_badge_full_3d_assembly.png)

Hey, I'm Arfat Ansari. This is my Shenzhen Explorer badge for Hack Club Fallen and Maker Faire Shenzhen 2026.

Most conference badges just blink a few LEDs and get left in a bag after the event ends. I wanted something pocket sized that I would actually keep carrying around, so I designed an ESP32-S3 handheld with a 1.69 inch IPS screen, tactile D-pad and A/B buttons, a piezo buzzer, USB-C LiPo charging, 6 built-in games, and a 2.4GHz Wi-Fi / ESP-NOW radar.

## Full 3D Assembly

Here is the closed handheld assembly and the exploded internal stack (top shell, 1.69 inch ST7789 IPS display, button caps, 2-layer blue PCB with ESP32-S3, LiPo battery, and lower shell with brass inserts):

![Exploded 3D Assembly Stack](assets/cyber_badge_3d_exploded_stack.png)

Printable enclosure files and the Blender assembly file are in [`cad/`](cad):
- [`cad/cyber_badge_case.blend`](cad/cyber_badge_case.blend) (Blender source assembly)
- [`cad/cyber_badge_upper_shell_print.stl`](cad/cyber_badge_upper_shell_print.stl) (top shell)
- [`cad/cyber_badge_lower_shell_print.stl`](cad/cyber_badge_lower_shell_print.stl) (bottom shell)

## Games and RF Radar Screenshots

All apps run natively on the ESP32-S3 driving the 240x280 ST7789 SPI display via `TFT_eSPI`:

![Cyber-Badge Games and RF Radar Screenshots](assets/cyber_badge_games_grid.png)

What is included in [`firmware/`](firmware):
- Main launcher and hardware diagnostics screen ([`firmware/main.cpp`](firmware/main.cpp))
- Cyber Invaders ([`firmware/include/invaders.h`](firmware/include/invaders.h))
- Cyber Snake with A-button boost ([`firmware/include/snake.h`](firmware/include/snake.h))
- Cyber Breakout ([`firmware/include/breakout.h`](firmware/include/breakout.h))
- Flappy Drone ([`firmware/include/flappy.h`](firmware/include/flappy.h))
- Highway Racer ([`firmware/include/racer.h`](firmware/include/racer.h))
- Cyber Blocks / Tetris ([`firmware/include/tetris.h`](firmware/include/tetris.h))
- 2.4GHz RF Packet Radar and ESP-NOW badge beacon ([`firmware/include/radar.h`](firmware/include/radar.h))

You can also see individual screen captures (`game_menu.png`, `game_invaders.png`, `game_snake.png`, `game_breakout.png`, `game_flappy.png`, `game_racer.png`, `game_tetris.png`, `game_radar.png`) inside [`assets/`](assets).

## Hardware & EasyEDA Source Files

The electronics are built around an ESP32-S3-WROOM-1, a 16-pin USB-C port with 5.1k CC resistors, a TP4056 Li-Ion charger, an ME6211 3.3V regulator, six tactile buttons, and a PWM piezo buzzer. Pin mappings are in [`hardware/pinout.md`](hardware/pinout.md).

EasyEDA Pro source files and manufacturing outputs:
- EasyEDA Pro portable project archive: [`hardware/easyeda/Shenzhen-Explorer-Badge.epro2`](hardware/easyeda/Shenzhen-Explorer-Badge.epro2)
- EasyEDA Pro database project: [`hardware/easyeda/Shenzhen-Explorer-Badge.eprj2`](hardware/easyeda/Shenzhen-Explorer-Badge.eprj2)
- JLCPCB Gerber pack: [`Gerber_PCB1_2026-11-02.zip`](Gerber_PCB1_2026-11-02.zip)

![PCB 3D View](assets/cyber_badge_pcb_3d.png)

![Circuit Schematic](assets/cyber_badge_schematic.png)

## BOM and Flashing

The full parts list and pricing are in [`bom.csv`](bom.csv). Total budget is around $70 USD including 10 custom PCBs, components, battery, fasteners, shipping to India, and a basic soldering kit.

To build and flash the firmware, open the project in VS Code with PlatformIO and run `pio run --target upload` over USB-C using [`platformio.ini`](platformio.ini).
