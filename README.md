# Dashi-Tamagotchi-Pet
A keychain pet with a display.
## Description
This project aims to mimic a traditional Tamagotchi pet with some additional features. The idea is that Dashi the Shiba Inu acts like a Tamagotchi but also motivates you to study and finish your To-Do list. Dashi has a gambling problem and will actively take the money you save for his food (which you get from completing tasks on your To-Do list) to go gamble if you either do not make a To-Do list for the day or do not complete the amount of tasks you aim to complete for that day. The catch is he always loses, so the longer you don't complete tasks, the more money he takes from your balance. When the balance is 0 and you haven't fed him for more than two days, he dies (I know this is a very weird concept).  [https://hallco.onshape.com/documents/a0346f85c55b197866ffa839/w/45844834e756e30cdf49984f/e/b82fa72779c787932b57bcae?renderMode=0&uiState=6afc369c0519ccb0693a1e33](https://hallco.onshape.com/documents/038f8b6b95af86dfe23c7e08/w/775bfd5e7ff891de286e7ac1/e/f00c2f606bd87ef4b50d735c?renderMode=0&uiState=6b0a05bd115879ff1c72852c)
### Motivations
This is a very weird project. I wanted to create this pet because I have a huge problem with procrastination and motivation to do certain tasks I have to do. I thought that gamifying tasks (in a weird and funny way) would make me more likely to finish my tasks for the day.
### Next Steps
- Order parts
- Program the software
- Print the enclosure
- Assemble the pet
### Screenshots
<img width="982" height="622" alt="image" src="https://github.com/user-attachments/assets/a8972d07-6695-4cf5-944f-e3a536ccc150" />
<img width="894" height="657" alt="image" src="https://github.com/user-attachments/assets/53bb523c-b74e-4699-affa-effc113da2ea" />


## Getting Started

### Dependencies
- Access to a 3D Printer and PLA Filament (any color you want)
- Ability to solder 
- A heatset insert machine (or heatset jig for your soldering iron)
- Access to a Laptop that has (or can install) the Arduino software 

| BOM | Estimated Price | Link |
| -------- | -------- | -------- |
| EEMB 3.7V 401730 LiPo Battery 150mAh Rechargeable 1.25mm 2Pin Connector |7.99| [https://a.co/d/07HrGTW0](https://a.co/d/07DnZbhk) |
| 20 Sets Mini Micro JST-PH 2.0mm 2 Pin Male Connector with 10cm Silicone Wire Cables and Female Socket JST PH 2.0 Connector Kit | 6.99 |[ https://a.co/d/0h0Rc6CK](https://a.co/d/0cTGhp9f) |
| 800PCS M3 Screws Kit | 7.99 | https://a.co/d/02INDkjV |
| 1.8 Inch TFT LCD Screen Display Module for Arduino, 128x160 ST7735 3.3V SPI Interface 8Pin RGB Color Panel LCD Display| 7.96 | [https://a.co/d/08CN1aGD](https://a.co/d/03WwP82g) |
| Seeed Studio XIAO ESP32C3 | 7.92 | [https://a.co/d/08CN1aGD](https://a.co/d/0bKixgP1) |
| 100PCS M3x3x4mm Heat Set Inserts Kit with 2PCS M3 Heatset Adapters | 4.79 | [https://a.co/d/08CN1aGD](https://a.co/d/00SKHFQB) |
| 250PCS 10 Values 6x6mm Tactile Push Button Switch Assortment Kit 4 Pins Micro Momentary Tact Pushbutton Switches Set | 8.49 | [https://a.co/d/08CN1aGD](https://a.co/d/04b0P1TA) |

(This BOM is subject to change- I probably will get cheaper parts and update it)

### Installing
- Download Gerber ZIP to submit for PCB production
- Download both the cover and bottom enclosure files (in preferred format) to print the enclosure
- Download code for project (coming soon)
### Building Project
- Download both the cover and bottom enclosure files
- Slice all of them on whatever 3D printer software you use
- Make sure it's PLA at 15% infill (you can even put ironing on the top layers of the front plate and box if you want to)
- Print all parts
- Gather all hardware parts
- Solder parts based on PCB location
- Program ESP-32 with provided code
- You're done!
### Schematic
- Here's the schematic 
- The PCB features 3 buttons to navigate, a connector for a 3.7 V LiPo battery, and a display screen.
- The microcontroller I chose for this is the Seed Studio Xiao ESP32-C3
- I chose it for its compactness and abilities
<img width="595" height="570" alt="image" src="https://github.com/user-attachments/assets/9879acd0-8a5c-4d9d-94bc-1c9a0d090142" />

## Help
- There aren't any known issues as of now, but contact me at angel.okeke475@gmail.com if you discover any. 
## License
This project has no current license
