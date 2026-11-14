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

**Assemblies**

*Robot Base*

<img width="370" height="300" alt="Screenshot 2026-11-14 134058" src="https://github.com/user-attachments/assets/c8dd5178-8b4a-450d-a4c7-23b6c1abf558" />

<img width="370" height="300" alt="Screenshot 2026-11-14 134115" src="https://github.com/user-attachments/assets/ae7cf06e-646a-42dc-8afa-24640fd04893" />

<img width="370" height="300" alt="Screenshot 2026-11-14 134127" src="https://github.com/user-attachments/assets/f0cb03bd-6399-4836-a594-05b654f991c8" />

<img width="370" height="300" alt="Screenshot 2026-11-14 134137" src="https://github.com/user-attachments/assets/21d87a58-caf9-48ca-b980-f3ef935c4aa3" />

*Robot Torso*

<img width="370" height="300" alt="Screenshot 2026-11-14 134643" src="https://github.com/user-attachments/assets/abdaa465-96f9-41e0-9553-ccf11646f3f0" />

<img width="370" height="300" alt="Screenshot 2026-11-14 134701" src="https://github.com/user-attachments/assets/3be3f08b-20f0-4b08-814c-1978bfb96fd3" />

<img width="370" height="300" alt="Screenshot 2026-11-14 134711" src="https://github.com/user-attachments/assets/5375d018-0826-4cde-8138-7f10cce1823d" />


*Articulated Arm*

<img width="370" height="300" alt="Screenshot 2026-11-14 134846" src="https://github.com/user-attachments/assets/628d555e-e0c4-467b-a533-504e875e0003" />

<img width="370" height="300" alt="Screenshot 2026-11-14 134919" src="https://github.com/user-attachments/assets/9a9862d1-930e-4aec-b53f-656b76cd288f" />


*Lamp Head*

<img width="370" height="300" alt="Screenshot 2026-11-14 135334" src="https://github.com/user-attachments/assets/3a76c8d4-2d1c-4928-b280-1f7638db8565" />

<img width="370" height="300" alt="Screenshot 2026-11-14 135346" src="https://github.com/user-attachments/assets/318b14e6-a541-4fff-b461-e7f0d5e804b8" />

<img width="370" height="300" alt="Screenshot 2026-11-14 135358" src="https://github.com/user-attachments/assets/69298d3c-0977-4a44-88cf-252c853c13e8" />



**Smart Robo Lamp - Final Assembly**

<img width="310" height="300" alt="Screenshot 2026-11-14 121724" src="https://github.com/user-attachments/assets/70c89d0b-b37b-4de3-9901-9a4ce736f89a" />

<img width="310" height="300" alt="Screenshot 2026-11-14 121739" src="https://github.com/user-attachments/assets/9333a30f-17f7-4089-9a5e-c8c58df927e1" />

## Circuit Diagram

<img width="1400" height="900" alt="circuit (1)" src="https://github.com/user-attachments/assets/b451122a-0468-4649-9ca9-48aad0c37d39" />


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


