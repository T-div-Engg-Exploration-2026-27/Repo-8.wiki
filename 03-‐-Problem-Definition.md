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

## Basic Survey

1. **Unattended Operation:**
   People often forget to switch OFF the lamp.

2. **Inconvenient Control:**
   Manual switching is inconvenient, especially at night.

3. **Occupancy Wasted Energy:**
   Lamps may remain ON when nobody is present.

4. **Excess Power Consumption:**
   Unnecessary power consumption increases electricity usage.

5. **Safety & Usability:**
   Users need a lamp that is easy to operate and safe.

6. **Automated Efficiency:**
   A motion-based automatic lamp can improve convenience and save energy.

## Requirements 

* Automatic Motion Control

* Efficient Lighting

* Occupancy Sensing

* Ambient Light Sensing

* Flexible Positioning

* Enclosure & Protection


## Identifying Client's Objectives

1. Smart Control

2. Versatile Ambiance

3. Energy Efficient

4. Enhanced Comfort

5. Modern Aesthetics

6. User Safety

7. Cost Efficiency

## Problem Definition

***PD-1 (OBJECTIVES):***
The smart desk lamp project aims to modernize conventional workspace lighting by delivering adaptive, energy-efficient, convenient, and reliable illumination. The primary objective is to automate lighting control based on real-time environmental conditions, reducing manual operations and saving energy. Additional objectives include incorporating a directional mechanical mechanism for precise light positioning, ensuring portability, and integrating backup power for grid outages.

## Identifying Constraints

1. Limit microcontroller unit draw below 240 mA.

2. Restrict cell voltage between 2.8–4.2 V.

3. Keep arm mechanism cost under 1800 INR.

4. Maintain base retention force above 15 N.

5. Fit mounting clamps/suction base within 200 mm.

***PD-2 (OBJECTIVES & CONSTRAINTS):***  
The smart desk lamp project aims to modernize conventional workspace lighting by delivering adaptive, energy-efficient, convenient, and reliable illumination. The primary objective is to automate lighting control based on real-time environmental conditions, reducing manual operations and saving energy. Additional objectives include incorporating a directional mechanical mechanism for precise light positioning, ensuring portability, and integrating backup power for grid outages. Operational constraints mandate using safe low-voltage DC power, maintaining low component costs, requiring minimal maintenance, ensuring a lightweight and compact footprint suitable for standard desks, ensuring long-term operational reliability, alongside built-in battery power.

## Establishing Functions

1. Regulate Illumination

2. Detect Proximity

3. Direct Beam

4. Process Signals

5. Secure Assembly

***PD-3 (OBJECTIVES, CONSTRAINTS & FUNCTIONS):***  
The smart desk lamp project aims to modernize conventional workspace lighting by delivering adaptive, energy-efficient, convenient, and reliable illumination. The primary objective is to automate lighting control based on real-time environmental conditions, reducing manual operations and saving energy. Additional objectives include incorporating a directional mechanical mechanism for precise light positioning, ensuring portability, and integrating backup power for grid outages. Operational constraints mandate using safe low-voltage DC power, maintaining low component costs, requiring minimal maintenance, ensuring a lightweight and compact footprint suitable for standard desks, ensuring long-term operational reliability, alongside built-in battery power. Key functional requirements include PIR sensors for motion-based ON/OFF control and an LDR for dynamic ambient brightness adjustment.