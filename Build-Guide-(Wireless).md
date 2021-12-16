# Build Guide - Wireless

The wireless build uses a Pro Micro-compatible Bluetooth board like the [nice!nano](https://nicekeyboards.com/nice-nano/) or [nRFMicro](https://github.com/joric/nrfmicro) and [ZMK](https://zmk.dev/) as firmware. ZMK does not yet support TrackPoint or a linear actuator. Therefore this components are only listed in the wired build guide.

## Bill Of Materials

| Part Name                | Amount | Notes / Link                                                 |
| ------------------------ | ------ | ------------------------------------------------------------ |
| PCB                      | 2      | See the [release page](https://github.com/crehmann/Buzzard/releases) for the latest Gerber files or use KiCad to generate them |
| Top Plate                | 2      | For a sandwich-case build. See the [release page](https://github.com/crehmann/Buzzard/releases) for the latest Gerber files or use KiCad to generate them. Note that the top and bottom plate are designed to be little bit larger than the PCB of the keyboard itself. |
| Bottom Plate             | 2      | For a sandwich-case build but could also be omitted if you want to go really low profile. In this case you can also omit the M2 case spacers / screws<br />See the [release page](https://github.com/crehmann/Buzzard/releases) for the latest Gerber files or use KiCad to generate them. Note that the top and bottom plate are designed to be little bit larger than the PCB of the keyboard itself. |
| nice!nano or nRFMicro or | 2      | see [nice!nano](https://nicekeyboards.com/nice-nano/) or [nRFMicro](https://github.com/joric/nrfmicro) |
| Battery                  | 2      | A 301230 LiPo battery fits good under the n!n / nRFMicro     |
| Microcontroller Sockets  | 4      | (*Optional*)                                                 |
| Battery Connector        | 2      | (*Optional*)<br />You can also solder the battery directly to the pins of the PCB or use otherwise a JST PH connector |
| Battery Switch           | 2      | Yuandi TA-3521-A3<br />https://lcsc.com/product-detail/Slide-Switches_Yuandi-TA-3521-A3_C514008.html |
| Diodes (e.g. 1N4148)     | 40     | You can either use through hole or surface mount diodes <br />e.g. https://www.aliexpress.com/item/32334222067.html |
| Switches                 | 40     | Only Kailh Choc switches are supported (PG1350)              |
| Hot Swap Sockets         | 30     | *(Optional)*<br />e.g. https://aliexpress.com/item/33023283633.html |
| Tactile push button      | 2      | *Technically optional*: you can use metal tweezers whenever you need to reset the microcontroller.<br />https://aliexpress.com/item/10000184124465.html |
| M2 Case Spacers          | 14     | `4mm` long spacers when no hot swap sockets are used and otherwise better `5mm` long spacers |
| M2 Guard Spacers         | 4      | *Optional*: Spacers for the acrylic glass shield. The length depends on the socketing of the microcontroller / display. |
| M2 Screws                | 36     | For the M2 spacers (plate & guard)                           |
| Display                  | 2      | *(Optional)*<br />It is possible to use an OLED display. In this case you would also need the two 4.7kΩ resistor for I2C connection (see wired build guide). However, OLED displays consume a lot of energy and therefore a much more power friendly Sharp Memory Display is used in this build guide.<br />The breakout board and BOM can be found here: https://github.com/crehmann/Sharp-Memory-LCD-Breakout |

## Instructions

### 1) Prepare the PCBs

The PCB is reversible and it is easy to solder a component on the wrong side if you pay not attention to it. Tipp: mark the front/top side by a piece of tape in order to remember which side is which.

![Mark top side of PCB with tape](https://raw.githubusercontent.com/crehmann/Buzzard/main/Pictures/build_guide_pcb_prepare.jpg?raw=true)

### 2) Diodes

The diodes have to be soldered on the **back/bottom** of the PCB. Make sure you have the orientation right. The end with the line is cathode (-) and it should go in the direction of the "arrow" symbol on the PCB

|                     Surface mount diode                      |                      Through hole diode                      |
| :----------------------------------------------------------: | :----------------------------------------------------------: |
| ![Surface Mount Diode](https://raw.githubusercontent.com/crehmann/Buzzard/main/Pictures/build_guide_diode_smd.jpg?raw=true) | ![Through Hole Diode](https://raw.githubusercontent.com/crehmann/Buzzard/main/Pictures/build_guide_diode_tht.jpg?raw=true) |

 ### 3) Hot Swap Sockets (Optional)

The use of hot swap sockets is optional. They must also be soldered on the **back** of the PCB like the diodes

![Hot Swap Sockets](https://raw.githubusercontent.com/crehmann/Buzzard/main/Pictures/build_guide_hot_swap.jpg?raw=true)

### 4) Reset Button

Now it is time to solder on the optional reset button. Use a piece of tape to fix it on the **front** side of the PCB and solder from the bottom side.

### 5) Microcontroller Board

Socketing a microcontroller is quite useful. It makes it easier to remove the microcontroller later in case you would want to reuse it. Further you will need some space between the PCB and the n!n / nRFMicro for the battery

Align the microcontroller/sockets with the outline columns of the pads. Which pair of rows you need to solder the controller to will be different depending on which half you solder it to. The microcontroller always faces with its backside up.

![Sockets](https://raw.githubusercontent.com/crehmann/Buzzard/main/Pictures/build_guide_microcontroller_sockets.jpg?raw=true)

### 6) Battery 

You can either add a JST PH connector or solder the battery cables directly to the PCB. make sure to solder the red wire to `Bat+` and the black one to `Bat-`

### 7) Top Plate & Switches

Install the switches through the plate and make sure they sit fully seated and solder them in case you are not using the hot swap sockets. It is easier when you start with a switch near each corner and working your way to the center.

### 8) Sharp Memory Display

OLED displays consume quite some power and are therefore not optimal when using a wireless keyboard with battery. Sharp Memory Displays use less power and were therefore the preferred option for me. Bridge the red marked jumpers on the **front** of the PCB. See [this repository](https://github.com/crehmann/Sharp-Memory-LCD-Breakout) for the breakout board for the display. You may also socket the display like the microcontroller.

![LCD Jumpers](https://raw.githubusercontent.com/crehmann/Buzzard/main/Pictures/build_guide_lcd.jpg?raw=true)

### 9) Bottom Plate

Finally the bottom plate can be screwed on and you are finished with your build (after adding your keycaps)!

![Mark top side of PCB with tape](https://raw.githubusercontent.com/crehmann/Buzzard/main/Pictures/build_guide_final_wireless.jpg?raw=true)

## Firmware
See my ZMK Config repo: https://github.com/crehmann/buzzard-config