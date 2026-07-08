# Deltapad

Deltapad is a 6 key macropad with an OLED Display , 6 keys and 1 SK6812 MINI-E LED . It uses KMK firmware .

## Features:
- 3D printed case
- 128x32 OLED Display
- 1 SK6812 MINI-E LED
- 6 Keys

## CAD Model:
Everything fits together using screws , the pcb i might have to stick onto the supports i made on the case

It has 2 separate printed pieces ,the top with the logo and the bottom with the embedded supports.

![cad model image](./resources/cad.png)

Made in Fusion360


## PCB
Here's my PCB! It was made in KiCad.

Schematic
![sch image](./resources/schematic.png)

PCB
![pcb image](./resources/pcb.png)

I used MX_Cherry for the keyswitch footprints.

## Firmware Overview
This hackpad uses KMK firmware for everything. 

![firmware image](./resources/firmware.png)

- The 6 keys currently act as shortcuts . 

![firmware img]()
I might add more in the future! That's it for now

## BOM:
Here should be everything you need to make this hackpad

- 1 unsoldered Seeed XIAO RP2040
- 6x through-hole 1N4148 Diodes
- 1x 0.91 inch OLED display (the pin order is GND-VCC-SCL-SDA, MAKE SURE YOUR PCB MATCHES)
- 1x SK6812 MINI-E LEDs
- 6x white blank DSA keycaps
- 6x M3x16mm screws
- 3D model lmao

## Extra stuff

idk well it was just a fun project i made with the help of hackclub , credits to them