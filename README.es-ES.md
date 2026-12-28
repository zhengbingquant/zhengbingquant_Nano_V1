# zhengbingquant_Nano_V1

[English](README.md) | **Español**

[YouTube](https://youtu.be/o9jtSHh7a54?si=MYGmc70yYvMOVar3) · [Bilibili (哔哩哔哩)](https://www.bilibili.com/video/BV1T5aczyE8L/?vd_source=7e806c69a8d91200bb913d5da4bf505b)

**Monta tu propia placa de desarrollo con ATmega328P y USB-C, compatible con Arduino Nano**

![Placa zhengbingquant_Nano_V1 con conector USB-C](3.%20Docs/photos/nano.PNG)

<br>

**Esquema eléctrico** ([PDF](1.%20Hardware/zhengbingquant_Nano_V1_schematic.pdf))

![Esquema eléctrico de la placa, con el ATmega328P, el conversor USB a serie y los reguladores de tensión](3.%20Docs/photos/zhengbingquant_Nano_V1_schematic.png)

<br>

**Diseño de la placa de circuito impreso (PCB)**

![Distribución de los componentes, las pistas y los pines de la placa](3.%20Docs/photos/pcb_layout.png)

---

## Descripción general

La **zhengbingquant_Nano_V1** es una placa de desarrollo basada en el **microcontrolador ATmega328P**. Cuenta con un conector **USB-C** y reguladores de tensión integrados. Puedes usarla con los programas (*sketches*) y las placas de expansión (*shields*) de Arduino Nano.

Diseñé esta placa, mi primera PCB, cuando estudiaba en secundaria. Me apasionaba la electrónica y quería ayudar a otros principiantes a diseñar sus propios circuitos y a programar microcontroladores.

> ⚠️ Esta placa es **compatible con Arduino Nano**. Arduino no la fabrica ni la respalda y no tiene relación con este proyecto.

---

## Características y especificaciones

| Característica | Especificación |
|----------------|----------------|
| **Microcontrolador (MCU)** | ATmega328P |
| **Arquitectura** | AVR RISC de 8 bits |
| **Frecuencia de reloj** | 16 MHz |
| **Memoria flash** | 32 KB (2 KB reservados para el gestor de arranque) |
| **SRAM** | 2 KB |
| **EEPROM** | 1 KB |
| **Pines digitales de entrada y salida** | 14, de los cuales 6 admiten PWM |
| **Entradas analógicas** | 8 (A0–A7) |
| **Conversor USB a serie** | CH340C (conector USB-C) |
| **Reguladores de tensión** | 5 V y 3,3 V |
| **Tensión de entrada recomendada (VIN)** | De 7 a 12 V |
| **Conectores** | Tiras de pines macho estándar para placas de pruebas (*protoboards*) |
| **LED integrado** | Pin 13 |
| **Encapsulados SMD** | 0805 para los condensadores, los LED y la mayoría de las resistencias. Las resistencias R1–R4 son de tamaño 0603. |
| **Formato** | Compatible con Arduino Nano |

---

## Guía paso a paso

### 1. Suelda los componentes

- Consulta la [lista de materiales (XLSX)](3.%20Docs/BOM_Board1_1_PCB2_2025-08-31.xlsx) y localiza cada pieza con el **asistente de soldadura de EasyEDA Pro**.
- Empieza por los **componentes de montaje superficial (SMD)**. Comprueba la orientación de los LED, los diodos y los circuitos integrados antes de soldarlos.
- Deja para el final los **componentes de orificio pasante**, como las tiras de pines macho.

![Asistente de soldadura de EasyEDA Pro](3.%20Docs/photos/soldering_assistant_tool.png)

---

### 2. Graba el gestor de arranque

Para cargar programas por USB-C en un ATmega328P sin programar, primero debes grabar el gestor de arranque (*bootloader*). En esta guía usarás una placa [Arduino Uno R3 como programador](https://support.arduino.cc/hc/en-us/articles/4841602539164-Burn-the-bootloader-on-UNO-Mega-and-classic-Nano-using-another-Arduino).

Necesitarás la Uno con su cable USB, seis cables de conexión, un cable USB-C de datos para la Nano y el IDE de Arduino con el paquete **Arduino AVR Boards** instalado.

#### 2.1 Carga ArduinoISP en la Uno

1. Conecta la Uno al ordenador. En el IDE de Arduino, selecciona **Arduino Uno** y su puerto.
2. Abre **Archivo → Ejemplos → 11.ArduinoISP → ArduinoISP** o usa el archivo [ArduinoISP.ino](2.%20Code/ArduinoISP/ArduinoISP.ino).
3. Pulsa **Cargar** y espera a que termine la carga.

![Ubicación del ejemplo ArduinoISP en el menú de ejemplos del IDE en inglés](3.%20Docs/photos/isp_program.png)

#### 2.2 Conecta la Uno a la Nano

Desconecta el cable USB de la Uno. Con ambas placas sin alimentación, conecta los seis cables siguiendo las etiquetas impresas en la Nano.

| Pin de la Uno | Pin de la Nano |
|-------------|----------------|
| D10         | RST (RESET) |
| D11         | D11 |
| D12         | D12 |
| D13         | D13 |
| 5V          | 5V |
| GND         | GND |

![Placa Arduino Uno conectada a la Nano sobre una placa de pruebas](3.%20Docs/photos/nano_connected_to_uno.png)

#### 2.3 Selecciona la Nano y el programador

Vuelve a conectar solo la Uno al ordenador. La Uno alimentará la Nano a través del cable de 5 V. Mantén seleccionado el **puerto de la Uno**.

1. En **Herramientas → Placa → Arduino AVR Boards**, selecciona **Arduino Nano**.
2. En **Herramientas → Procesador** (*Processor*), selecciona **ATmega328P (Old Bootloader)**.
3. En **Herramientas → Programador**, selecciona **Arduino as ISP**.

#### 2.4 Graba el gestor de arranque en la Nano

Elige **Herramientas → Grabar Bootloader** (*Tools → Burn Bootloader*) y espera a que el IDE confirme que la grabación se ha completado sin errores.

La captura muestra el menú con **ATmega328P** seleccionado. Para esta guía, elige **ATmega328P (Old Bootloader)**.

![Opción Burn Bootloader en el menú Tools del IDE en inglés](3.%20Docs/photos/burn_bootloader.png)

---

### 3. Prueba la placa

1. Desconecta la Uno del ordenador y retira los cables que unen las dos placas. Conecta la Nano directamente al ordenador con el cable USB-C de datos.
2. Selecciona el **puerto de la Nano**. Mantén seleccionados **Arduino Nano** y **ATmega328P (Old Bootloader)**.
3. Abre **Archivo → Ejemplos → 01.Basics → Blink** o el archivo [Blink.ino](2.%20Code/Blink/Blink.ino) y pulsa **Cargar**.

El LED integrado en el pin **D13** debería encenderse durante un segundo, apagarse durante otro y repetir el ciclo.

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

### 4. ¡Tu placa está lista!

Si el LED parpadea como se indica, ya puedes cargar tus propios programas en la **zhengbingquant_Nano_V1** por USB-C.

---

## Objetivo del proyecto

Con este proyecto puedes aprender a diseñar una placa de circuito impreso y a programar un microcontrolador mientras montas y pruebas tu propio circuito. La placa también puede servirte de base para futuros proyectos de ingeniería mecánica que incorporen electrónica.
