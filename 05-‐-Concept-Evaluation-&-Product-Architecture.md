## Weight Distribution

| Objectives | Weights |
| :--- | :---: |
| **PRODUCTION COST** | 8 |
| **AESTHETICS** | 6 |
| **SAFETY** | 7 |
| **POWER EFFICIENCY** | 10 |
| **COMPLEXITY IN USAGE** | 9 |
| **PORTABILITY** | 5 |
| **RANGE** | 1 |
| **STABILITY** | 4 |


## Pugh Chart


| Design Objectives | Weights | CONCEPT 1 | CONCEPT 2 | CONCEPT 3 | CONCEPT 4 | CONCEPT 5 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **PRODUCTION COST** | 8 | ➕➕ | - | ➕ | **DATUM** | 0 |
| **AESTHETICS** | 6 | - - | 0 | - | **DATUM** | 0 |
| **SAFETY** | 7 | - - | 0 | - - - | **DATUM** | - - |
| **POWER EFFICIENCY** | 10 | - | 0 | 0 | **DATUM** | - |
| **COMPLEXITY IN USAGE** | 9 | ➕ | - - | 0 | **DATUM** | 0 |
| **PORTABILITY** | 5 | - - | - | ➕ | **DATUM** | 0 |
| **RANGE** | 1 | 0 | ➕ | 0 | **DATUM** | 0 |
| **STABILITY** | 4 | ➕➕ | ➕ | - | **DATUM** | 0 |
| **Score (+)** | | 33 | 5 | 13 | **0** | 0 |
| **Score (-)** | | 46 | 31 | 31 | **0** | 24 |
| **Total** | | -13 | -26 | -18 | **0** | -24 |


# Justification for Pugh Chart Scores

| Design No. | Objective | Score Allocated | Justification for the Score |
| :---: | :--- | :---: | :--- |
| **1** | **PRODUCTION COST** | 16 | Uses cheaper basic components like Arduino, a single LED, and a telescopic arm. |
| | **AESTHETICS** | -12 | Industrial telescopic arm and heavy weighted base look outdated compared to modern setups. |
| | **SAFETY** | -14 | Standard Li-Ion battery has higher thermal runaway risks than LiFePO4. |
| | **POWER EFFICIENCY** | -10 | Standard Arduino and continuous ultrasonic sensing draw more idle power. |
| | **COMPLEXITY IN USAGE** | 9 | Simple plug-and-play operation with basic telescoping adjustments. |
| | **PORTABILITY** | -10 | Heavy, bulky base makes it inconvenient to carry around. |
| | **RANGE** | 0 | Directional ultrasonic sensing range matches the DATUM baseline. |
| | **STABILITY** | 8 | Solid weighted base offers superior tip resistance on flat surfaces. |
| **2** | **PRODUCTION COST** | -8 | Counterbalanced arm, ESP32, and RGB lighting setup increase manufacturing cost. |
| | **AESTHETICS** | 0 | Sleek counterbalanced arm and clamp match DATUM visual appeal. |
| | **SAFETY** | 0 | Shares the same safe LiFePO4 battery chemistry as the DATUM. |
| | **POWER EFFICIENCY** | 0 | Matches DATUM's low-power PIR motion sensing configuration. |
| | **COMPLEXITY IN USAGE** | -18 | Clamp securing and counterweight tension balancing are more complex to operate. |
| | **PORTABILITY** | -5 | Constrained by requiring exposed desk edges or table lips. |
| | **RANGE** | 1 | ESP32 dual Wi-Fi/Bluetooth capabilities extend wireless range beyond the DATUM. |
| | **STABILITY** | 4 | Heavy-duty mechanical clamp holds far more securely than a suction mount. |
| **3** | **PRODUCTION COST** | 8 | Inexpensive tripod base and ESP8266 lower the overall build cost. |
| | **AESTHETICS** | -6 | Sprawling tripod legs look less clean and compact than suction mounts. |
| | **SAFETY** | -21 | LiPo battery poses severe puncture and thermal hazard risks. |
| | **POWER EFFICIENCY** | 0 | Identical low-power PIR and ESP8266 setup as the DATUM. |
| | **COMPLEXITY IN USAGE** | 0 | Standard gooseneck arm offers equal usability to DATUM. |
| | **PORTABILITY** | 5 | Foldable tripod and lightweight LiPo make it very easy to travel with. |
| | **RANGE** | 0 | Sensor and wireless communication range match the DATUM. |
| | **STABILITY** | -4 | Lightweight tripod with narrow base tips over easily. |
| **4** | **PRODUCTION COST** | DATUM | Baseline reference design. |
| | **AESTHETICS** | DATUM | Baseline reference design. |
| | **SAFETY** | DATUM | Baseline reference design. |
| | **POWER EFFICIENCY** | DATUM | Baseline reference design. |
| | **COMPLEXITY IN USAGE** | DATUM | Baseline reference design. |
| | **PORTABILITY** | DATUM | Baseline reference design. |
| | **RANGE** | DATUM | Baseline reference design. |
| | **STABILITY** | DATUM | Baseline reference design. |
| **5** | **PRODUCTION COST** | 0 | Manufacturing cost is roughly equal to the DATUM baseline. |
| | **AESTHETICS** | 0 | Uses identical gooseneck arm and suction base form factor. |
| | **SAFETY** | -14 | Standard Li-Ion battery is chemically less stable than DATUM's LiFePO4. |
| | **POWER EFFICIENCY** | -10 | Active ultrasonic distance detection uses more continuous power than PIR. |
| | **COMPLEXITY IN USAGE** | 0 | Matches the gooseneck and suction base ease of operation. |
| | **PORTABILITY** | 0 | Offers the exact same compact travel footprint as the DATUM. |
| | **RANGE** | 0 | Ultrasonic sensing coverage equals DATUM PIR performance. |
| | **STABILITY** | 0 | Features the exact same suction cup mounting stability as DATUM. |

## Selected Design

<img width="888" height="1281" alt="WhatsApp Image 2026-10-08 at 14 31 32" src="https://github.com/user-attachments/assets/0978a791-0f31-4a2a-af0a-ecdd13ee887c" />

1. Motion Sensing : PIR Sensor
2. Rechargeable Battery : LiFePo4 Battery
3. Controller : ESP83866
4. Illumination : RGB LED
5. Height/Angle Adjustment Mechanism : Gooseneck
6. Base Stability/Attachment Method : Suction
7. Movement Mechanism: Geared Motor Shaft with Continuous Slip-Ring Swivel
<img width="200" height="200" alt="images" src="https://github.com/user-attachments/assets/56b77264-75a0-449e-949c-3e007237a1c5" />


## Product Architecture

| Part | Function |
|---|---|
| PIR sensor | Detects motion of people nearby |
| ESP8266 | Reads sensor and controls light |
| RGB LED | Produces light in mixed colours |
| Gooseneck | Bends to aim the light |
| Suction base | Grips smooth surface to mount lamp |
| Battery | Stores energy to power lamp |
| Voltage regulator | Keeps voltage safe and steady |
| Charging module | Safely recharges the battery when needed |


## Function Clustering

<img width="2580" height="1500" alt="smart_lamp_functional_clustering_flowchart" src="https://github.com/user-attachments/assets/04a482b1-9327-48d2-8ba9-1f4cbe298271" />

## Interaction Between Subsystems : 

 **Subsystem List**

| Sl. No. | Subsystem |
|---|---|
| 1 | SENSING UNIT (PIR SENSOR) |
| 2 | CONTROLLER UNIT (ESP8266) |
| 3 | LIGHTING UNIT (RGB LED) |
| 4 | MECHANICAL ADJUSTMENT UNIT (GOOSENECK) |

 **Interaction Details**

## Subsystem 1

| Subsystem 1 | Subsystem 2 | Subsystem 3 | Subsystem 4 | Interaction details |
|---|---|---|---|---|
| Spatial | YES | YES | YES | The PIR sensor detects motion and sends the signal to the ESP8266 for processing. It triggers the RGB LED through the controller. |
| Data | YES | NO | NO | |
| Material | NO | NO | NO | |

## Subsystem 2

| Subsystem 2 | Subsystem 1 | Subsystem 3 | Subsystem 4 | Interaction details |
|---|---|---|---|---|
| Spatial | YES | YES | YES | The ESP8266 receives signals from the PIR sensor and carries out the lamp operation. Then it sends signals to the RGB LED to switch it ON/OFF. |
| Data | YES | YES | NO | |
| Material | NO | NO | NO | |

## Subsystem 3

| Subsystem 3 | Subsystem 1 | Subsystem 2 | Subsystem 4 | Interaction details |
|---|---|---|---|---|
| Spatial | YES | YES | YES | The RGB LED responds to the motion detected by the PIR sensor through signals processed by the ESP8266. It is physically attached to the gooseneck. |
| Data | NO | YES | NO | |
| Material | NO | NO | NO | |

## Subsystem 4

| Subsystem 4 | Subsystem 1 | Subsystem 2 | Subsystem 3 | Interaction details |
|---|---|---|---|---|
| Spatial | YES | YES | YES | Provides physical support and positioning. Supports the LED and allows directional adjustment. |
| Data | NO | NO | NO | |
| Material | NO | NO | YES | |