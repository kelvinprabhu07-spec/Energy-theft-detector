# ⚡ Energy Theft Detector — Smart Electricity Monitoring with IoT

> An IoT-based system that detects electricity theft in real time by comparing the power supplied from the distribution line with the power recorded by the consumer's energy meter, and alerts the utility instantly through the cloud.

---

## 📑 Table of Contents

1. [Abstract](#1-abstract)
2. [Introduction](#2-introduction)
3. [The Hidden Problem Behind Electricity Consumption](#3-the-hidden-problem-behind-electricity-consumption)
4. [The Real Cost of Electricity Theft](#4-the-real-cost-of-electricity-theft)
5. [Objectives](#5-objectives)
6. [Our Solution — Smart Monitoring with IoT](#6-our-solution--smart-monitoring-with-iot)
7. [Components Used](#7-components-used)
8. [How Our System Is Connected](#8-how-our-system-is-connected)
9. [How Our System Detects Theft (Flowchart)](#9-how-our-system-detects-theft-flowchart)
10. [Working Principle — Step by Step](#10-working-principle--step-by-step)
11. [Results and Observations](#11-results-and-observations)
12. [Advantages](#12-advantages)
13. [Limitations](#13-limitations)
14. [Why Does This Project Matter?](#14-why-does-this-project-matter)
15. [Future Scope](#15-future-scope)
16. [Conclusion](#16-conclusion)
17. [References](#17-references)

---

## 1. Abstract

Electricity theft is one of the largest causes of revenue loss for power distribution companies, especially in developing countries. Common methods such as hooking directly onto overhead lines, bypassing the energy meter, or tampering with it cause power to be consumed without being billed. Conventional detection depends on manual inspection, which is slow, costly and often ineffective.

This project presents an **IoT-based Energy Theft Detector** that monitors electricity flow at two points: the **supply side** (the distribution line feeding the consumer) and the **consumer side** (the energy meter). A microcontroller continuously compares the two current readings. Under normal conditions the readings are nearly equal; when the difference exceeds a set threshold, the system concludes that power is being drawn through an unauthorised path. It then raises a local alarm, displays the event, and sends a real-time alert with the measured values to a cloud dashboard, so the utility can act immediately. The system is low-cost, simple to install, and can be scaled to cover an entire distribution network.

**Keywords:** Electricity theft, IoT, smart metering, current sensing, non-technical losses, real-time monitoring.

---

## 2. Introduction

Electricity is the backbone of modern life: homes, hospitals, industries, schools and communication networks all depend on a reliable power supply. Generating and delivering that electricity is expensive, and every unit lost between the power station and the consumer adds to that cost.

Losses in a power system fall into two groups:

| Type | Cause | Example |
|---|---|---|
| **Technical losses** | Physics of the network | Heating of conductors and transformers |
| **Non-technical losses** | Human actions | Theft, meter tampering, billing errors, unpaid bills |

Technical losses can be reduced with better equipment, but **non-technical losses, mainly theft, are deliberate and hidden**. They are hard to locate because the utility usually only sees the final bill, not where the energy actually went.

With the growth of the **Internet of Things (IoT)**, low-cost sensors and Wi-Fi-enabled microcontrollers can now measure, compare and report electrical quantities continuously. This project uses that capability to build a system that detects theft as it happens, rather than weeks later during an inspection.

---

## 3. The Hidden Problem Behind Electricity Consumption

When a consumer switches on a load, energy flows from the distribution line → service cable → energy meter → household wiring. The bill is based **only on what the meter records**. Anything that flows around the meter is invisible to the utility.

### Common methods of electricity theft

| Method | How it is done | Why it is hard to catch |
|---|---|---|
| **Direct hooking** | A wire is hooked directly onto the overhead line | No meter involved at all; often done at night |
| **Meter bypassing** | The input and output terminals of the meter are shorted so current skips the meter | Meter shows low or zero usage; looks normal from outside |
| **Meter tampering** | Magnets, opened covers or damaged internals slow down or stop the meter | Requires physical inspection to detect |
| **Neutral tampering** | The neutral is disconnected or earthed elsewhere, so the meter under-records | Meter appears to work |
| **Illegal extensions** | A neighbour's or unauthorised load is connected after the meter | Billed to the wrong person or not at all |

### Why it stays hidden

- **Manual inspection** covers only a small sample of connections and is done rarely.
- **Monthly billing** means theft is only suspected long after it starts.
- **No real-time data**: the utility cannot see a mismatch between supply and recorded consumption.
- **Overloaded transformers and voltage drops** caused by theft are blamed on the network, not on the thief.

> **The core problem:** the utility measures energy at the meter, but theft happens *around* the meter. There is no comparison point, so the loss goes unnoticed.

---

## 4. The Real Cost of Electricity Theft

### Financial impact

- Worldwide, utilities lose an estimated **US $96 billion every year** to electricity theft and other non-technical losses *(Northeast Group, 2017)*.
- An earlier study estimated **US $58.7 billion** of these losses in the top 50 emerging-market countries alone *(Northeast Group, 2014)*.
- In **India**, the aggregate **Aggregate Technical & Commercial (AT&C) losses** of the distribution utilities stood at **15.04% in FY 2024-25**, down from 15.97% in FY 2023-24 *(Ministry of Power, 14th Integrated Rating of Power Distribution Utilities)*. AT&C losses include technical losses and billing/collection gaps as well as theft, but theft is a major part of the commercial loss.

### Who actually pays?

| Affected party | Impact |
|---|---|
| **Honest consumers** | Higher tariffs to recover lost revenue |
| **Power utilities (DISCOMs)** | Revenue loss, financial stress, less money for maintenance and upgrades |
| **The power grid** | Overloaded transformers, voltage fluctuations, frequent breakdowns |
| **Public safety** | Illegal hooking with bare wires causes fires, electrocution and accidents |
| **Government and economy** | Subsidies and bailouts for loss-making utilities; slower infrastructure growth |
| **Environment** | Extra generation to cover losses means more fuel burnt and more emissions |

> Electricity theft is not a victimless crime. Every stolen unit is paid for by someone else, through higher bills, poorer supply quality or public money.

---

## 5. Objectives

1. Measure the current on the **supply line** and at the **consumer meter** in real time.
2. Detect a **mismatch** between the two readings that indicates theft (hooking or bypassing).
3. Give an immediate **local alert** (buzzer, LED, LCD message).
4. Send a **remote alert** and live data to a **cloud IoT dashboard** for the utility.
5. Optionally **disconnect the supply** through a relay when theft is confirmed.
6. Keep the system **low-cost, compact and easy to deploy** on existing connections.

---

## 6. Our Solution — Smart Monitoring with IoT

### The key idea

> **Energy supplied should equal energy billed.**
> If the current leaving the distribution point is noticeably higher than the current passing through the consumer's meter, the difference is being consumed through an unauthorised path, which means theft.

### How it works, in short

1. **Sensor A** measures the current on the incoming supply line (at the pole or distribution box).
2. **Sensor B** measures the current passing through the consumer's energy meter.
3. The **microcontroller** reads both sensors continuously and computes the difference:

   ```
   ΔI = I_supply − I_meter
   ```

4. If **ΔI** stays above a threshold (to ignore small normal losses and sensor noise) for several consecutive readings, the system declares **THEFT DETECTED**.
5. The system then:
   - sounds the **buzzer** and turns on the **red LED**,
   - shows the event on the **LCD**,
   - sends an alert with the readings, time and location to the **IoT cloud**,
   - optionally trips a **relay** to cut the illegal supply.

### Why IoT?

| Without IoT | With IoT |
|---|---|
| Theft found during occasional inspections | Theft detected within seconds |
| No record of when it started | Time-stamped data logged in the cloud |
| Inspector must visit every site | Utility monitors all sites from one dashboard |
| Evidence is hard to collect | Measured readings serve as evidence |

---

## 7. Components Used

> ⚠️ **Note:** Update this table to match the exact parts used in your build.

| # | Component | Quantity | Purpose |
|---|---|---|---|
| 1 | ESP32 / NodeMCU (ESP8266) microcontroller | 1 | Reads sensors, runs detection logic, connects to Wi-Fi |
| 2 | ACS712 current sensor (or SCT-013 CT sensor) | 2 | Sensor A on the supply line, Sensor B at the meter |
| 3 | ZMPT101B voltage sensor *(optional)* | 1 | Measures line voltage for power (W) calculation |
| 4 | 16×2 LCD display with I²C module | 1 | Shows current values and system status |
| 5 | Buzzer | 1 | Audible theft alarm |
| 6 | LEDs (green and red) | 2 | Normal / theft indication |
| 7 | Relay module (5 V) | 1 | Cuts off supply when theft is confirmed |
| 8 | Energy meter (or meter model) | 1 | Represents the consumer's billing meter |
| 9 | Loads (bulbs) | 2–3 | Legal load and illegal (theft) load for demonstration |
| 10 | 5 V power supply / adapter | 1 | Powers the electronics |
| 11 | Cloud platform (Blynk / ThingSpeak) | — | Remote dashboard and alerts |
| 12 | Connecting wires, switch, PCB or breadboard | — | Wiring |

---

## 8. How Our System Is Connected

### 8.1 Block diagram

```mermaid
flowchart LR
    AC[AC Supply / Distribution Line] --> SA[Current Sensor A<br/>Supply Side]
    SA --> MTR[Energy Meter]
    MTR --> SB[Current Sensor B<br/>Consumer Side]
    SB --> LOAD[Legal Consumer Load]
    SA -. illegal tap .-> THEFT[Illegal Load<br/>Hooking / Bypass]

    SA -->|Analog signal| MCU[ESP32 / NodeMCU<br/>Microcontroller]
    SB -->|Analog signal| MCU
    VS[Voltage Sensor] -->|Analog signal| MCU

    MCU --> LCD[16x2 LCD Display]
    MCU --> BUZ[Buzzer]
    MCU --> LED[Red / Green LEDs]
    MCU --> RLY[Relay - Supply Cut-off]
    MCU -->|Wi-Fi| CLOUD[IoT Cloud<br/>Blynk / ThingSpeak]
    CLOUD --> APP[Utility Dashboard /<br/>Mobile Alert]
```

*(Image version: [images/block-diagram.png](images/block-diagram.png))*

### 8.2 Explanation of the connection

- **Power path:** The AC supply passes through **Sensor A** first, then through the **energy meter** and **Sensor B**, and finally to the consumer's load. Any illegal connection (hook or bypass) is made **after Sensor A but before Sensor B**, so current flows through Sensor A but never reaches Sensor B.
- **Sensing path:** Both current sensors give an analog voltage proportional to the current, which is read by the microcontroller's ADC pins. The optional voltage sensor lets the system calculate real power (W) and energy (kWh).
- **Output path:** The microcontroller drives the LCD (via I²C), the buzzer, LEDs and relay through its digital pins.
- **Communication path:** The ESP32/NodeMCU connects to Wi-Fi and pushes readings and alerts to the IoT cloud, where the utility can view them from anywhere.

### 8.3 Pin connections

> ⚠️ **Note:** Pins below are a typical ESP32 mapping. Change them to match your code and wiring.

| Component | Component pin | ESP32 pin |
|---|---|---|
| Current Sensor A (supply) | OUT | GPIO 34 (ADC) |
| Current Sensor B (meter) | OUT | GPIO 35 (ADC) |
| Voltage Sensor | OUT | GPIO 32 (ADC) |
| LCD I²C | SDA / SCL | GPIO 21 / GPIO 22 |
| Buzzer | + | GPIO 25 |
| Red LED | Anode (via 220 Ω) | GPIO 26 |
| Green LED | Anode (via 220 Ω) | GPIO 27 |
| Relay module | IN | GPIO 33 |
| All sensors / modules | VCC / GND | 5 V or 3.3 V / GND |

> ⚡ **Safety:** The project works with mains AC. Use proper insulation and fuses, keep the low-voltage electronics isolated, and test with supervision.

---

## 9. How Our System Detects Theft (Flowchart)

```mermaid
flowchart TD
    A([START]) --> B[Initialise ESP32, sensors,<br/>LCD, Wi-Fi and cloud connection]
    B --> C[Calibrate sensors<br/>set zero-current offset]
    C --> D[Read current from Sensor A<br/>I_supply]
    D --> E[Read current from Sensor B<br/>I_meter]
    E --> F[Calculate difference<br/>ΔI = I_supply − I_meter]
    F --> G[Display I_supply, I_meter<br/>and status on LCD]
    G --> H{Is ΔI greater<br/>than threshold?}

    H -- No --> I[Status: NORMAL<br/>Green LED ON, buzzer OFF<br/>reset theft counter]
    I --> J[Send readings to cloud]
    J --> D

    H -- Yes --> K[Increase theft counter]
    K --> L{Has the condition held for<br/>N consecutive readings?}
    L -- No --> D
    L -- Yes --> M[⚠ THEFT DETECTED]
    M --> N[Red LED ON + Buzzer ON<br/>LCD: THEFT DETECTED]
    N --> O[Send alert to IoT cloud<br/>readings + time + location]
    O --> P[Trip relay to cut<br/>illegal supply - optional]
    P --> Q{Has the utility reset<br/>or is the fault cleared?}
    Q -- No --> N
    Q -- Yes --> D
```

*(Image version: [images/flowchart.png](images/flowchart.png))*

### Detection logic (pseudo-code)

```text
THRESHOLD   = 0.2 A      // ignores sensor noise and small normal losses
CONFIRM_N   = 5          // consecutive readings needed to confirm theft
counter     = 0

loop:
    I_supply = readCurrent(SENSOR_A)
    I_meter  = readCurrent(SENSOR_B)
    deltaI   = I_supply - I_meter

    show(I_supply, I_meter, deltaI)

    if deltaI > THRESHOLD:
        counter = counter + 1
        if counter >= CONFIRM_N:
            alarmOn()                 // buzzer + red LED
            lcd("THEFT DETECTED")
            sendCloudAlert(I_supply, I_meter, deltaI, time)
            relayCut()                // optional
    else:
        counter = 0
        normalStatus()                // green LED, buzzer off
        sendCloudData(I_supply, I_meter)

    wait(1 second)
```

**Why a threshold and a counter?** Sensors have small errors and wires have small losses, so the two readings are never exactly equal. The **threshold** ignores these small differences, and the **counter** ensures that a brief spike (for example when a motor starts) does not cause a false alarm.

---

## 10. Working Principle — Step by Step

| Case | Situation | Sensor A | Sensor B | ΔI | Result |
|---|---|---|---|---|---|
| 1 | No load | ≈ 0 A | ≈ 0 A | ≈ 0 | ✅ Normal |
| 2 | Only legal load ON | I | ≈ I | ≈ 0 | ✅ Normal |
| 3 | Illegal hook / bypass ON | I + I_theft | I | I_theft | 🚨 Theft detected |
| 4 | Meter fully bypassed | I | ≈ 0 A | ≈ I | 🚨 Theft detected |

1. **Power ON:** the system initialises, connects to Wi-Fi and calibrates both sensors.
2. **Normal operation:** the consumer uses power through the meter, so both sensors read the same current. The LCD shows *NORMAL* and data is uploaded to the cloud.
3. **Theft attempt:** an illegal load is connected before the meter. Sensor A now reads more than Sensor B.
4. **Detection:** the difference crosses the threshold for several readings in a row and theft is confirmed.
5. **Alert:** the buzzer sounds, the red LED glows, the LCD shows *THEFT DETECTED*, and an alert reaches the utility dashboard or phone.
6. **Action:** the relay can cut off the supply until the utility inspects and resets the system.

---

## 11. Results and Observations

> ✏️ **Fill in with your own measured values from testing.**

| Test condition | I_supply (A) | I_meter (A) | ΔI (A) | System output |
|---|---|---|---|---|
| No load | | | | |
| Legal load only | | | | |
| Legal + illegal load | | | | |
| Meter bypassed | | | | |

**Observations:**

- The system correctly showed *NORMAL* when all power passed through the meter.
- When an illegal load was connected, the alert was raised within a few seconds.
- The cloud dashboard displayed live readings and the theft alert remotely.

*(Add photos of your hardware setup, LCD output and cloud dashboard screenshots in an `images/` folder and link them here.)*

---

## 12. Advantages

- ⚡ **Real-time detection:** theft is identified within seconds, not months.
- 🌐 **Remote monitoring:** the utility watches many connections from one dashboard.
- 💰 **Low cost:** uses inexpensive, widely available sensors and microcontrollers.
- 🔧 **Easy installation:** fits on existing connections without replacing the meter.
- 📊 **Data logging:** time-stamped records support billing disputes and legal action.
- 🔒 **Deterrence:** consumers know that theft will be detected immediately.
- 🛡️ **Safety:** cutting off illegal connections reduces fire and electrocution risks.

---

## 13. Limitations

- Needs a **stable Wi-Fi / internet connection** for remote alerts (GSM can be used as a backup).
- **Sensor accuracy** affects the threshold; very small thefts may fall below it.
- **Calibration** is needed for different load ranges and sensors.
- The supply-side sensor must be placed where it **cannot be tampered with** (e.g., sealed at the pole).
- The prototype covers a **single-phase, single consumer** setup.

---

## 14. Why Does This Project Matter?

- **For the nation:** reducing non-technical losses improves the finances of power distribution companies, which is a stated national goal for India's power sector.
- **For honest consumers:** less theft means fairer tariffs; people no longer pay for power others steal.
- **For grid reliability:** fewer illegal loads mean fewer overloaded transformers, fewer outages and steadier voltage.
- **For safety:** illegal hooks with bare wires are a leading cause of electrical accidents and fires; detecting them saves lives.
- **For the environment:** every unit saved is a unit that does not need to be generated, so fuel use and emissions go down.
- **For smart cities:** it is a practical step toward a **smart grid**, where every part of the network is measured and monitored automatically.
- **For engineering learning:** it combines sensors, embedded programming, IoT communication and power systems in one practical, real-world application.

---

## 15. Future Scope

- 📱 **GSM / SMS alerts** for areas without Wi-Fi.
- 📍 **GPS tagging** to pinpoint the exact location of theft.
- 🔌 **Three-phase support** for industrial and commercial connections.
- 🧠 **Machine learning** on consumption patterns to spot tampering that current comparison alone cannot catch.
- 🧲 **Tamper sensors** (magnetic field sensor, meter-cover switch) for meter tampering detection.
- 🏙️ **Network-wide deployment** with a sensor at each transformer and an energy balance across all meters it feeds.
- 💳 **Integration with prepaid smart meters** and automatic billing.
- 🔋 **LoRa / NB-IoT** communication for long range and low power.

---

## 16. Conclusion

Electricity theft is a hidden but serious problem: it drains utility revenue, raises costs for honest consumers, damages the grid and puts lives at risk. Because it happens around the meter, traditional billing and manual inspection cannot catch it in time.

Our **IoT-based Energy Theft Detector** solves this with a simple principle: *compare what is supplied with what is billed*. By measuring current on both the supply line and the meter side and checking the difference continuously, the system detects hooking and meter bypassing in real time, raises a local alarm, notifies the utility through the cloud, and can disconnect the illegal supply.

The project shows that a low-cost combination of sensors, a microcontroller and IoT connectivity can make the power distribution system **transparent, accountable and smarter**. With future additions such as GSM alerts, three-phase support and machine-learning analytics, it can grow into a practical, large-scale tool for building the smart grids of the future.

---

## 17. References

1. Northeast Group LLC, *"Electricity Theft & Non-Technical Losses: Global Markets, Solutions and Vendors"*, May 2017. [PR Newswire summary](https://www.prnewswire.com/news-releases/96-billion-is-lost-every-year-to-electricity-theft-300453411.html)
2. Northeast Group LLC, *"Emerging Markets Smart Grid: Outlook 2015"*, 2014. [PR Newswire summary](https://www.prnewswire.com/news-releases/world-loses-893-billion-to-electricity-theft-annually-587-billion-in-emerging-markets-300006515.html)
3. Ministry of Power, Government of India, *14th Integrated Rating and Ranking of Power Distribution Utilities*. Reported by [T&D India, January 2026](https://www.tndindia.com/overall-atc-losses-of-distribution-utilities-improve-to-15-04-per-cent-in-fy25/)
4. Wikipedia, ["Electricity theft"](https://en.wikipedia.org/wiki/Electricity_theft)
5. Allegro MicroSystems, *ACS712 Hall-Effect Current Sensor Datasheet*.
6. Espressif Systems, *ESP32 Technical Reference Manual*.

---

<p align="center"><b>⚡ Save Energy · Stop Theft · Build a Smarter Grid ⚡</b></p>
