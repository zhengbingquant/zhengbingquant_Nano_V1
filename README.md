# zhengbingquant_Nano_V1

**English** | [Español](README.es-ES.md)

[YouTube](https://youtu.be/o9jtSHh7a54?si=MYGmc70yYvMOVar3) · [Bilibili (哔哩哔哩)](https://www.bilibili.com/video/BV1T5aczyE8L/?vd_source=7e806c69a8d91200bb913d5da4bf505b)

**DIY ATmega328P Development Board (Arduino Nano Compatible) with USB-C**

![Nano Board](3.%20Docs/photos/nano.PNG)

<br>

**Schematic** ([PDF](1.%20Hardware/zhengbingquant_Nano_V1_schematic.pdf))

![Schematic](3.%20Docs/photos/zhengbingquant_Nano_V1_schematic.png)

<br>

**PCB Layout**

![PCB Layout](3.%20Docs/photos/pcb_layout.png)

---

## Overview

**zhengbingquant_Nano_V1** is a fully DIY development board built around the **ATmega328P microcontroller**, designed for beginners interested in PCB design, microcontrollers, and electronics. This board features a **modern USB-C connector**, onboard voltage regulators, and is **compatible with Arduino Nano sketches and shields**.

This is my first self-designed PCB as a high school electronics enthusiast, intended to help beginners learn hardware design while exploring microcontroller projects.

> ⚠️ This board is **compatible with Arduino Nano**. Arduino does not manufacture or endorse it and is not affiliated with this project.

---

## Features & Specifications

| Feature                    | Specification |
|-----------------------------|---------------|
| **Microcontroller (MCU)**   | ATmega328P |
| **Architecture**            | 8-bit AVR RISC |
| **Clock Speed**             | 16 MHz |
| **Flash Memory**            | 32 KB (2 KB reserved for the bootloader) |
| **SRAM**                    | 2 KB |
| **EEPROM**                  | 1 KB |
| **Digital I/O Pins**        | 14 (6 support PWM) |
| **Analog Inputs**           | 8 (A0–A7) |
| **USB-to-Serial**           | CH340C (USB-C connector) |
| **Voltage Regulators**      | 5 V and 3.3 V |
| **VIN Input**               | 7–12 V recommended |
| **Pin Headers**             | Standard male (breadboard-friendly) |
| **Built-in LED**            | Pin 13 |
| **SMD Package Sizes**       | 0805 for capacitors, LEDs and most resistors. R1–R4 use 0603. |
| **Form Factor**             | Arduino Nano compatible |

---

## Step-by-Step Guide

### 1. Solder the Board

- Check the [bill of materials (XLSX)](3.%20Docs/BOM_Board1_1_PCB2_2025-08-31.xlsx) and use the **EasyEDA Pro soldering assistant** to locate each part.
- Start with the **surface-mount components**. Check the orientation of the LEDs, diodes and ICs before soldering.
- Solder the **through-hole components**, including the male pin headers, last.

![Soldering Assistant](3.%20Docs/photos/soldering_assistant_tool.png)

---

### 2. Burn the Bootloader

A blank ATmega328P needs a bootloader before you can upload sketches over USB-C. This guide uses an [Arduino Uno R3 as the programmer](https://support.arduino.cc/hc/en-us/articles/4841602539164-Burn-the-bootloader-on-UNO-Mega-and-classic-Nano-using-another-Arduino).

You'll need the Uno and its USB cable, six jumper wires, a USB-C data cable for the Nano and the Arduino IDE with **Arduino AVR Boards** installed.

#### 2.1 Upload ArduinoISP to the Uno

1. Connect the Uno to your computer. In the Arduino IDE, select **Arduino Uno** and its port.
2. Open **File → Examples → 11.ArduinoISP → ArduinoISP** or use [ArduinoISP.ino](2.%20Code/ArduinoISP/ArduinoISP.ino).
3. Click **Upload** and wait for the upload to finish.

![ISP Program](3.%20Docs/photos/isp_program.png)

#### 2.2 Connect the Uno to the Nano

Unplug the Uno from USB. With both boards unpowered, connect the six wires using the labels printed on the Nano.

| Uno pin | Nano pin |
|---------|----------|
| D10     | RST (RESET) |
| D11     | D11 |
| D12     | D12 |
| D13     | D13 |
| 5V      | 5V |
| GND     | GND |

![Uno connected to the Nano on a breadboard](3.%20Docs/photos/nano_connected_to_uno.png)

#### 2.3 Select the Nano and the programmer

Reconnect only the Uno to your computer. It powers the Nano through the 5 V wire. Keep the **Uno's port** selected.

1. Under **Tools → Board → Arduino AVR Boards**, select **Arduino Nano**.
2. Under **Tools → Processor**, select **ATmega328P (Old Bootloader)**.
3. Under **Tools → Programmer**, select **Arduino as ISP**.

#### 2.4 Burn the bootloader

Choose **Tools → Burn Bootloader** and wait for the IDE to confirm that the operation succeeded.

The screenshot shows the menu with **ATmega328P** selected. For this guide, choose **ATmega328P (Old Bootloader)**.

![Burn Bootloader in the Tools menu](3.%20Docs/photos/burn_bootloader.png)

---

### 3. Test Your Board

1. Unplug the Uno and remove the jumper wires. Connect the Nano directly to your computer with the USB-C data cable.
2. Select the **Nano's port**. Keep **Arduino Nano** and **ATmega328P (Old Bootloader)** selected.
3. Open **File → Examples → 01.Basics → Blink** or [Blink.ino](2.%20Code/Blink/Blink.ino) and click **Upload**.

The built-in LED on **D13** should light up for one second, turn off for one second and repeat.

```cpp
void setup() {
  pinMode(LED_BUILTIN, OUTPUT);
}

void loop() {
  digitalWrite(LED_BUILTIN, HIGH);
  delay(1000);
  digitalWrite(LED_BUILTIN, LOW);
  delay(1000);
}
```

---

### 4. You're Ready!

If the LED blinks as described, you can now upload your own sketches to the **zhengbingquant_Nano_V1** over USB-C.

---

## Purpose

This project serves as a stepping stone for beginners to dive into PCB design and microcontroller programming. It bridges the gap between learning electronics and practical application, while also being a foundation for future mechanical engineering projects that integrate electronics.
