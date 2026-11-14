## 2-Dimensional Sketches

**Rover Base**

<img width="990" height="1280" alt="WhatsApp Image 2026-11-13 at 23 28 55 (1)" src="https://github.com/user-attachments/assets/8941add4-56ba-4c12-8639-dd3a4167bada" />

**Rover Torso**

<img width="1280" height="900" alt="WhatsApp Image 2026-11-13 at 23 28 56" src="https://github.com/user-attachments/assets/03676573-c626-4ed5-a9fd-2f9d7692a6d5" />

**Articulated Arm and Lamp Head**

<img width="1280" height="900" alt="WhatsApp Image 2026-11-13 at 23 28 55 (2)" src="https://github.com/user-attachments/assets/57803f34-dda6-41b7-bdb6-067abaeca842" />

**Overall Smart Robo Lamp**

<img width="900" height="1280" alt="WhatsApp Image 2026-11-13 at 23 28 55" src="https://github.com/user-attachments/assets/60a526be-7fb5-4428-9f56-e88f35300393" />


## 3-Dimensional Modelling

**Part Studios**

*Robot Base*
|
|
|
*Robot Torso*
|
|
|
*Articulated Arm*
|
|
|
*Lamp Head*
|
|
|

**Assemblies**

*Robot Base*
|
|
|
*Robot Torso*
|
|
|
*Articulated Arm*
|
|
|
*Lamp Head*
|
|
|

## Circuit Diagram

<img width="1424" height="748" alt="WhatsApp Image 2026-11-14 at 11 09 43" src="https://github.com/user-attachments/assets/3abf374f-4250-48ac-bbb7-d15783957282" />

## Flow Chart

<img width="900" height="1280" alt="WhatsApp Image  2026-11-14 at 11 09 43" src="https://github.com/user-attachments/assets/a8e09683-edfa-4418-afd5-a03eb0a1187d" />


## Bill of Materials


| S. No. | Category | Part Name | Specification / Description | Quantity |
|:---:|---|---|---|:---:|
| 1 | Electronics | ESP32 Development Board | ESP32-WROOM-32, 3.3V logic | 1 |
| 2 | Electronics | Rechargeable Battery | 12.8V battery pack; confirm chemistry and capacity | 1 |
| 3 | Electronics | Battery Management System (BMS) | Compatible with battery chemistry and cell configuration; only if not built in | 1 |
| 4 | Electronics | DC-DC Buck Converter | Battery voltage to regulated 5V; suitable current rating | 1 |
| 5 | Electronics | Main Power Switch | Rated for battery voltage and system current | 1 |
| 6 | Electronics | Wheel Enable Switch | Enables/disables motor operation | 1 |
| 7 | Electronics | Lamp and Display Switch | Controls lamp and display power | 1 |
| 8 | Electronics | DC Geared Motors | Compatible with battery voltage and required torque | 2 |
| 9 | Electronics | Dual-Channel Motor Driver | H-bridge driver rated for both motors' voltage and stall current | 1 |
| 10 | Electronics | Wheels | Compatible with motor shafts and rover chassis | 4 |
| 11 | Electronics | PIR Motion Sensor | HC-SR501 or compatible module | 1 |
| 12 | Electronics | Buzzer | 5V active buzzer or compatible module | 1 |
| 13 | Electronics | Logic Level Shifter | 74AHCT125, for 3.3V-to-5V LED data signal | 1 |
| 14 | Electronics | RGB LED Ring | WS2812B-compatible addressable LED ring | 1 |
| 15 | Electronics | OLED Display | 0.96-inch, 128×64, I2C interface | 1 |
| 16 | Electronics | White Lamp LED | High-brightness white LED / COB LED for study lighting | 1 |
| 17 | Electronics | LED Driver | Constant-current driver suitable for selected lamp LED, if required | 1 |
| 18 | Electronics | Battery Charger | Charger matched to confirmed battery chemistry and configuration | 1 |
| 19 | Electronics | Fuse and Fuse Holder | Suitable DC voltage and current rating for battery protection | 1 |
| 20 | 3D Printed Parts | Rover Base Chassis | PETG / PLA+; main structural base | 1 |
| 21 | 3D Printed Parts | Robot Torso | PETG / PLA+; main body enclosure | 1 |
| 22 | 3D Printed Parts | Shoulder Joint Housing | Reinforced housing for shoulder pivot | 1 |
| 23 | 3D Printed Parts | Upper Arm | Reinforced 3D-printed arm section | 1 |
| 24 | 3D Printed Parts | Lower Arm | Reinforced 3D-printed arm section | 1 |
| 25 | 3D Printed Parts | Lamp Head Housing | Holds lamp LED, heat sink and diffuser | 1 |
| 26 | 3D Printed Parts | Motor Mounts | Reinforced motor mounting brackets | 2 |
| 27 | 3D Printed Parts | Battery Holder | Custom holder matching actual battery dimensions | 1 |
| 28 | 3D Printed Parts | Electronics Mounting Supports | Supports for ESP32 and electronic modules | 1 set |
| 29 | 3D Printed Parts | OLED Display Holder | Front display mounting frame | 1 |
| 30 | 3D Printed Parts | PIR Sensor Holder | Sensor mounting bracket | 1 |
| 31 | 3D Printed Parts | RGB LED Holder | LED ring mounting support | 1 |
| 32 | 3D Printed Parts | Buzzer Holder | Buzzer mounting support | 1 |
| 33 | 3D Printed Parts | Removable Covers | Access covers for electronics and battery | 2 |
| 34 | 3D Printed Parts | Cable Clips | Cable routing and wire management | 6 |
| 35 | Structural Materials | Acrylic Sheet | 2mm thick, approximately 100 × 100mm; OLED face cover / diffuser | 1 |
| 36 | Structural Materials | Acrylic Sheet | 3mm thick, approximately 180 × 150mm; electronics mounting plate | 1 |
| 37 | Structural Materials | Aluminium Angle | 10 × 10mm, approximately 40mm long; optional motor mount reinforcement | 2 |
| 38 | Structural Materials | Aluminium Flat Strip | 12 × 2mm, approximately 50mm long; optional base reinforcement | 2 |
| 39 | Fasteners | M3 Bolts | M3 × 10mm, for electronics and removable covers | 12 |
| 40 | Fasteners | M3 Nuts | Compatible with M3 bolts | 12 |
| 41 | Fasteners | M3 Washers | Compatible with M3 bolts | 12 |
| 42 | Fasteners | M4 Bolts | M4 × 12mm, for base and torso mounting | 8 |
| 43 | Fasteners | M4 Nuts | Compatible with M4 bolts | 8 |
| 44 | Fasteners | M4 Washers | Compatible with M4 bolts | 8 |
| 45 | Fasteners | M8 Shoulder Pivot Bolt | M8 × 40mm, for shoulder joint | 1 |
| 46 | Fasteners | M8 Locknut | Compatible with M8 bolt | 1 |
| 47 | Fasteners | M8 Washers | Compatible with M8 bolt | 2 |
| 48 | Fasteners | M6 Pivot Bolts | M6 × 35mm, for elbow / head joints | 2 |
| 49 | Fasteners | M6 Locknuts | Compatible with M6 bolts | 2 |
| 50 | Fasteners | M6 Washers | Compatible with M6 bolts | 4 |
| 51 | Fasteners | Nylon Washers | 6mm inner diameter; reduce pivot friction | 6 |
| 52 | Consumables | Cable Ties | Small size, for wire management | 10 |
| 53 | Consumables | Heat Shrink Tubing | 2mm / 4mm / 6mm assorted | 200mm |
| 54 | Consumables | Electrical Hookup Wire | Insulated wire, suitable gauge for load | 1m |
| 55 | Consumables | Jumper Wires | Male-to-female jumper wires | 10 |
| 56 | Consumables | Electrical Insulation Tape | For insulating electrical connections | 1 roll |
| 57 | Consumables | Double-Sided Tape | For light-duty component mounting | 1 roll |
| 58 | Consumables | Adhesive | Fevibond or suitable general-purpose adhesive | 1 small pack |
| 59 | Consumables | M-Seal | For filling gaps and sealing small openings | 1 small pack |
| 60 | Fabrication | 3D Printing Filament | PETG / PLA+ for chassis, body, arms and holders | As required |


