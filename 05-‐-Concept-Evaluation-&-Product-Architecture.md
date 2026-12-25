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
| **Production Cost** | 8 | + | - | DATUM | + |
| **Aesthetics** | 6 | - | ++ | DATUM | 0 |
| **Safety** | 7 | + | ++ | DATUM | 0 |
| **Power Efficiency** | 10 | - - | + | DATUM | - - |
| **Complexity in Usage** | 9 | + | + | DATUM | 0 |
| **Portability** | 5 | - | 0 | DATUM | + |
| **Range** | 1 | 0 | + | DATUM | 0 |
| **Stability** | 4 | ++ | + | DATUM | - |
| **Score (+)** | — | 32 | 50 | 0 | 13 |
| **Score (-)** | — | 31 | 8 | 0 | 24 |
| **Net Total** | — | 1 | 42 | 0 | -11 |


# Justification for Pugh Chart Scores


| Design No. | Objective | Score Allocated | Justification for the Score |
| :---: | :--- | :---: | :--- |
| **1** | **PRODUCTION COST** | 8 | Uses inexpensive components such as a basic telescopic arm and standard LED. |
| | **AESTHETICS** | -6 | Rigid telescopic tube provides a basic, utilitarian appearance. |
| | **SAFETY** | 7 | Low-voltage DC operation reduces electrical hazards compared to a mains-powered lamp. |
| | **POWER EFFICIENCY** | -20 | Active ultrasonic sensor continuously consumes higher standby sensing power. |
| | **COMPLEXITY IN USAGE** | 9 | Straightforward single-axis telescopic adjustment provides simple manual operation. |
| | **PORTABILITY** | -5 | Fixed mechanical desk clamp restricts quick relocation between workspaces. |
| | **RANGE** | 0 | Narrow directional ultrasonic sensing and standard lighting throw match the datum. |
| | **STABILITY** | 8 | Heavy mechanical desk clamp delivers high resistance against tipping. |
| **2** | **PRODUCTION COST** | -8 | Dual OLEDs, ESP32, COB LEDs, and 3D-printed enclosure cost slightly more than a plain lamp while staying below ₹7,000. |
| | **AESTHETICS** | 12 | Friendly rounded robot-inspired sage-green body with OLED eyes and silver gooseneck delivers standout visual appeal. |
| | **SAFETY** | 14 | Low-voltage DC rails (≤ 12 V DC lighting, 3.3 V IR sensor logic), relay isolation, protective 3D-printed enclosure, and aluminium heatsink ensure electrical and thermal safety. |
| | **POWER EFFICIENCY** | 10 | Low-power 3.3 V IR proximity sensor automates high-efficiency COB LED shutoff after absence, preventing wasted energy without false room triggers. |
| | **COMPLEXITY IN USAGE** | 9 | Flexible gooseneck enables effortless aiming, while the instant-response IR sensor (no warm-up delay) and local ESP32 Wi-Fi web interface simplify operation without internet. |
| | **PORTABILITY** | 0 | Compact standalone desktop unit (within 305 mm envelope) offers convenient desk-to-desk relocation. |
| | **RANGE** | 1 | Dual 10 W COB LEDs with acrylic diffuser illuminate study surfaces evenly up to 1 metre, paired with focused close-range IR desk detection (~2–30 cm) that avoids distant false triggers. |
| | **STABILITY** | 4 | Wide rounded desktop base (within 200 mm footprint) provides reliable standalone stability against tipping. |
| **3** | **PRODUCTION COST** | 0 | DATUM |
| | **AESTHETICS** | 0 | DATUM |
| | **SAFETY** | 0 | DATUM |
| | **POWER EFFICIENCY** | 0 | DATUM |
| | **COMPLEXITY IN USAGE** | 0 | DATUM |
| | **PORTABILITY** | 0 | DATUM |
| | **RANGE** | 0 | DATUM |
| | **STABILITY** | 0 | DATUM |
| **4** | **PRODUCTION COST** | 8 | Simple four-bar linkage mechanism and basic LED strip lower manufacturing costs. |
| | **AESTHETICS** | 0 | Exposed linkage joints present a basic industrial appearance similar to the datum. |
| | **SAFETY** | 0 | Exposed mechanical pinch points offset the benefit of low-voltage operation. |
| | **POWER EFFICIENCY** | -20 | Active ultrasonic motion sensor increases continuous power draw. |
| | **COMPLEXITY IN USAGE** | 0 | Mechanical linkage restricts movement along a single predictable plane. |
| | **PORTABILITY** | 5 | Compact detachable suction cup mount allows quick travel between smooth surfaces. |
| | **RANGE** | 0 | Ultrasonic sensor provides narrow directional detection range comparable to the datum. |
| | **STABILITY** | -4 | Suction cup base loses grip easily on textured wooden study tables, lowering stability. |


## Selected Design

<img width="1280" height="794" alt="Gemini_Generated_Image_757eb74acd346114" src="https://github.com/user-attachments/assets/5afc0994-b028-493c-80cf-4cb220189aaf" />


1. Presence & Proximity Sensing : IR Sensor (3-Pin IR Obstacle / Proximity Module)
2. Power Supply : Low-Voltage DC Power (12 V DC Adapter for Lighting & Regulated 5 V / 3.3 V DC for Logic and Sensing)
3. Controller & Interface : ESP32 Microcontroller (Local Wi-Fi Web Interface)
4. Illumination : Dual 10 W COB LEDs (with Single-Channel Relay, Aluminium Heatsink & Acrylic Diffuser)
5. Visual & Audio Feedback : Dual 1.3" OLED Displays & Buzzer
6. Positioning & Enclosure : Flexible Metal Gooseneck with 3D-Printed Lamp Head, Torso & Desk Base

## Product Architecture


| Part / Component | Function |
| :--- | :--- |
| **IR Sensor** | Detects nearby hand or user presence (2–30 cm) via reflected infrared light on a 3.3 V rail to automatically trigger and hold lighting without distant false triggers. |
| **ESP32 Microcontroller** | Processes IR sensor signals, manages the auto-off timer, hosts the local Wi-Fi web interface, and coordinates all electronic subsystems. |
| **Dual 10 W COB LEDs** | Serves as the primary high-intensity task illumination source for study surfaces up to 1 metre. |
| **Single-Channel Relay Module** | Electrically isolates and switches the 12 V COB LED circuit ON/OFF based on ESP32 control signals. |
| **Aluminium Heatsink & Acrylic Diffuser** | Dissipates heat generated by the COB LEDs and softens glare for uniform, eye-friendly lighting. |
| **Dual 1.3" OLED Displays** | Displays live time, date, reminders, and friendly interactive eye visuals on the torso. |
| **Buzzer** | Emits audible alerts for study alarms, timers, and reminders. |
| **Low-Voltage DC Power Supply (12 V, 5 V & 3.3 V)** | Supplies separate safe, regulated DC power rails for the COB lighting branch, ESP32 logic electronics, and 3.3 V IR sensor. |
| **Flexible Metal Gooseneck** | Connects the lamp head to the torso for effortless manual aiming while internally routing lamp wiring. |
| **3D-Printed Enclosure (Head, Torso & Base)** | Houses and protects internal electronics, mounts the sensor and displays, and provides a stable desktop base. |



## Function Clustering

<img width="1800" height="1000" alt="Smart Lamp Functional Clustering" src="https://github.com/user-attachments/assets/d81b1edd-0487-46aa-8fd4-0e91703f8ad5" />




## Interaction Between Subsystems :

 **Subsystem List**

| Sl. No. | Subsystem | Component / Description |
| :---: | :--- | :--- |
| 1 | **Sensing Unit** | IR Proximity Sensor |
| 2 | **Controller Unit** | ESP32 Microcontroller (Local Wi-Fi Web Interface) |
| 3 | **Lighting Unit** | Dual 10 W COB LEDs, Single-Channel Relay, Heatsink & Diffuser |
| 4 | **Display & Alert Unit** | Dual 1.3" OLED Displays & Buzzer |
| 5 | **Mechanical & Enclosure Unit** | Flexible Metal Gooseneck & 3D-Printed Body (Head, Torso & Base) |


 **Interaction Details**

## Subsystem 1

| Subsystem 1 | Subsystem 2 | Subsystem 3 | Subsystem 4 | Subsystem 5 | Interaction details |
|---|---|---|---|---|---|
| Spatial | NO | NO | YES | YES | The IR sensor is mounted centrally on the 3D-printed torso face between the dual OLED displays. Powered at 3.3 V, it detects nearby hand or user presence and sends a digital signal to the ESP32 for instant automated lighting control. |
| Data | YES | NO | NO | NO | |
| Material | NO | NO | NO | YES | |

## Subsystem 2

| Subsystem 2 | Subsystem 1 | Subsystem 3 | Subsystem 4 | Subsystem 5 | Interaction details |
|---|---|---|---|---|---|
| Spatial | NO | YES | YES | YES | Housed inside the 3D-printed base alongside the relay and buzzer, the ESP32 receives presence signals from the IR sensor and user commands via local Wi-Fi, then drives the COB LED relay (including the 5-second auto-off timer), OLED displays, and buzzer. |
| Data | YES | YES | YES | NO | |
| Material | NO | NO | NO | YES | |

## Subsystem 3

| Subsystem 3 | Subsystem 1 | Subsystem 2 | Subsystem 4 | Subsystem 5 | Interaction details |
|---|---|---|---|---|---|
| Spatial | NO | YES | NO | YES | The dual 10 W COB LEDs, heatsink, and acrylic diffuser are housed inside the 3D-printed lamp head on the gooseneck, while the single-channel relay in the base receives ON/OFF signals from the ESP32 to switch the lighting. |
| Data | NO | YES | NO | NO | |
| Material | NO | NO | NO | YES | |

## Subsystem 4

| Subsystem 4 | Subsystem 1 | Subsystem 2 | Subsystem 3 | Subsystem 5 | Interaction details |
|---|---|---|---|---|---|
| Spatial | YES | YES | NO | YES | The dual OLED displays are mounted on the torso face beside the IR sensor, and the buzzer is seated in the base. Both receive live time, date, visual, and alert signals from the ESP32. |
| Data | NO | YES | NO | NO | |
| Material | NO | NO | NO | YES | |

## Subsystem 5

| Subsystem 5 | Subsystem 1 | Subsystem 2 | Subsystem 3 | Subsystem 4 | Interaction details |
|---|---|---|---|---|---|
| Spatial | YES | YES | YES | YES | The 3D-printed head, torso, base, and flexible gooseneck mechanically support and protect all subsystems, route internal power and signal wiring safely, provide desktop stability, and allow manual aiming of the lamp head. |
| Data | NO | NO | NO | NO | |
| Material | YES | YES | YES | YES | |