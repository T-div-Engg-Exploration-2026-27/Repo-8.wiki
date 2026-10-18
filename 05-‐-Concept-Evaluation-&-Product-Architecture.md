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


| Design Objectives | Weight | Concept 1 | Concept 2 | Concept 3 | Concept 4 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Production Cost** | 8 | + | 0 | DATUM | + |
| **Aesthetics** | 6 | - | + | DATUM | 0 |
| **Safety** | 7 | + | ++ | DATUM | 0 |
| **Power Efficiency** | 10 | - - | 0 | DATUM | - - |
| **Complexity in Usage** | 9 | + | + | DATUM | 0 |
| **Portability** | 5 | - | 0 | DATUM | 0 |
| **Range** | 1 | 0 | + | DATUM | 0 |
| **Stability** | 4 | ++ | + | DATUM | 0 |
| **Score (+)** | — | 32 | 34 | 0 | 8 |
| **Score (-)** | — | 31 | 0 | 0 | 20 |
| **Net Total** | — | 1 | 34 | 0 | -12 |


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


1. Motion Sensing : PIR Sensor
2. Rechargeable Battery : LiFePo4 Battery
3. Controller : ESP32
4. Illumination : RGB LED
5. Base Stability/Attachment Method : Tripod
6. Movement Mechanism: Articulated Arm


## Product Architecture


| Part / Component | Function |
| :--- | :--- |
| **PIR Sensor** | Detects human motion via infrared radiation changes. |
| **LiFePO4 Battery** | Provides safe and durable rechargeable power source. |
| **ESP32 Microcontroller** | Controls sensor data and handles system processing. |
| **RGB LED** | Serves as the primary adjustable illumination source. |
| **Articulated Arm** | Allows flexible positioning across multiple movement axes. |
| **Tripod Base** | Offers stable standalone support and high portability. |
| **Voltage Regulator** | Steps down and stabilizes the operating voltage. |
| **Charging Module** | Manages safe battery recharging and prevents damage. |
| **Micro Servo Motor** | Controls precise angular movement of articulated joints. |


## Function Clustering

<img width="1900" height="1000" alt="functional_clustering_flowchart" src="https://github.com/user-attachments/assets/e36236eb-eb01-4283-892b-325f77ba32fe" />


## Interaction Between Subsystems : 

 **Subsystem List**

| Sl. No. | Subsystem | Component / Description |
| :---: | :--- | :--- |
| 1 | **Sensing Unit** | PIR Sensor |
| 2 | **Controller Unit** | ESP32 |
| 3 | **Lighting Unit** | RGB LED |
| 4 | **Mechanism** | Articulated Arm |


 **Interaction Details**

## Subsystem 1

| Subsystem 1 | Subsystem 2 | Subsystem 3 | Subsystem 4 | Interaction details |
|---|---|---|---|---|
| Spatial | NO | NO | YES | The PIR sensor detects motion and sends the signal to the ESP8266 for processing. It triggers the RGB LED through the controller. |
| Data | YES | NO | NO | |
| Material | NO | NO | NO | |

## Subsystem 2

| Subsystem 2 | Subsystem 1 | Subsystem 3 | Subsystem 4 | Interaction details |
|---|---|---|---|---|
| Spatial | NO | NO | NO | The ESP8266 receives signals from the PIR sensor and carries out the lamp operation. Then it sends signals to the RGB LED to switch it ON/OFF. |
| Data | YES | YES | NO | |
| Material | NO | NO | NO | |

## Subsystem 3

| Subsystem 3 | Subsystem 1 | Subsystem 2 | Subsystem 4 | Interaction details |
|---|---|---|---|---|
| Spatial | NO | NO | YES | The RGB LED responds to the motion detected by the PIR sensor through signals processed by the ESP8266. It is physically attached to the gooseneck. |
| Data | NO | YES | NO | |
| Material | NO | NO | NO | |

## Subsystem 4

| Subsystem 4 | Subsystem 1 | Subsystem 2 | Subsystem 3 | Interaction details |
|---|---|---|---|---|
| Spatial | NO | NO | YES | Provides physical support and positioning. Supports the LED and allows directional adjustment. |
| Data | NO | NO | NO | |
| Material | NO | NO | YES | |