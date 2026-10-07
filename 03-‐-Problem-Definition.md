# Mechanized Smart Lamp

A lighting-product manufacturer requires a compact smart lamp with controlled mechanical movement, as conventional lamps provide limited flexibility in automatically adjusting their position or direction according to user requirements. The proposed product should allow convenient control of light direction or position while providing simple user interaction, improving usability and adaptability for study tables, workspaces, bedrooms, offices, and educational environments.

| Questions | Answers | Objective | Function | Constraint |
| :--- | :--- | :---: | :---: | :---: |
| **What is the need of a Mechanical Smart Lamp?** | Unlike the regular lamp, our lamp automatically adjusts its position and light direction. | ✅ | | |
| **How to distinguish it from a regular lamp?** | Features mechanized automated movement and active user tracking. | | ✅ | |
| **Is it a mobile device?** | Yes, it is a mobile device and it can move according to the user's need using motion sensors. | | ✅ | |
| **Does it need any internet connection?** | Functions completely offline using local onboard mechanical controllers. | | | ✅ |
| **Is it easy to install?** | Requires less than two minutes for plug-and-play assembly. | ✅ | | |
| **Is it expensive to manufacture?** | Target manufacturing budget strictly under 5000 INR. | | | ✅ |
| **Is it rechargeable?** | Rechargeable system operates for six hours on battery. | | ✅ | |
| **What kind of a battery does it use?** | Powered by standard 3.7V rechargeable lithium-ion battery. | | | ✅ |
| **Can a person with physical disabilities use it?** | Hands-free motorized alignment improves accessibility for disabled users. | ✅ | | |
| **Is it easy to repair?** | Modular design enables component replacement under fifteen minutes. | ✅ | | |
| **How long does it last?** | Built for standard lifespan exceeding five operating years. | | | ✅ |
| **Is it a portable device?** | Lightweight compact body allows easy desk-to-desk moving. | ✅ | | |
| **Is it safe to use for kids?** | Safe for children using low voltage DC power. | | | ✅ |
| **Does it have a high maintenance cost?** | Maintenance cost capped below five percent purchase price. | | | ✅ |
| **Does it include a motion sensor?** | Detects nearby user movement via integrated motion sensors. | | ✅ | |
| **Can you adjust the light colors and intensities?** | Fully customizable brightness levels and warm-to-cool color temperatures. | | ✅ | |
| **Does it have a voice recognition software?** | Uses direct physical touch or basic sensor control. | | | ✅ |
| **What is the range of the light?** | Illuminates full standard desk surfaces up to one meter. | | ✅ | |
| **Is it easy to manufacture?** | Production cycle target limited under twenty assembly steps. | | | ✅ |
| **What is the power requirement? High or low?** | Low power operation drawing under twelve watts total. | | | ✅ |

---

## BASIC SURVEY AND REQUIREMENTS

## INDETIFYING CLIENT'S OBJECTIVES

## Problem Definition

***PD-1 (OBJECTIVES):***
The smart desk lamp project aims to modernize conventional workspace lighting by delivering adaptive, energy-efficient, convenient, and reliable illumination. The primary objective is to automate lighting control based on real-time environmental conditions, reducing manual operations and saving energy.

## Identifying Constraints

1. **Power Efficiency & Sensor Overhead:**
   High power consumption from microcontrollers like the ESP32 and continuous ultrasonic sensing.

2. **Battery Safety & Thermal Risks:**
   Increased chemical and thermal safety risks associated with standard Lithium-Ion and Lithium Polymer batteries.

3. **Manufacturing & Mechanical Cost:**
   Higher overall manufacturing costs due to complex mechanical components like counterbalanced arms.

4. **Base Surface Stability:**
   Reduced base stability on non-smooth or textured surfaces when using suction or tripod mounts.

5. **Attachment & Placement Dependency:**
   Surface-dependence for attachment methods like clamps and suction bases, limiting placement flexibility.

***PD-2 (OBJECTIVES & CONSTRAINTS):***  
Additional objectives include incorporating a directional mechanical mechanism for precise light positioning, ensuring portability, and integrating backup power for grid outages. Operational constraints mandate using safe low-voltage DC power, maintaining low component costs, and requiring minimal maintenance.

## Establishing Functions

1. **Illumination Control:**
   Provides adjustable lighting modes and color spectrums using standard or RGB LEDs.

2. **Automated Motion & Presence Detection:**
   Senses user proximity or movement via Ultrasonic or PIR sensors to trigger activation.

3. **Power Management & Portability:**
   Delivers wireless operation using rechargeable Lithium-based battery chemistry integrated with a microcontroller.

4. **Positional & Angle Adjustment:**
   Enables directional targeting of light using telescopic, counterbalanced, or gooseneck mechanisms.

5. **Surface Securing & Stability:**
   Holds the assembly firmly in place across various environments using weighted, clamp, tripod, or suction mounts.

***PD-3 (OBJECTIVES, CONSTRAINTS & FUNCTIONS):***  
Key functional requirements include PIR sensors for motion-based ON/OFF control and an LDR for dynamic ambient brightness adjustment. Constraints require a lightweight, compact footprint suitable for standard desks, ensuring long-term operational reliability alongside built-in battery power.