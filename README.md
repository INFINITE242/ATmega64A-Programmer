# ATmega64A-Programmer
ATmega64A-Standalone-programmer 
# ATmega64A Standalone Programmer

![Programmer UI](images/ste_logo_test.jpg)

A custom, portable, standalone In-System Programmer (ISP) designed to flash ATmega64A microcontrollers without the need for a PC. This project features a custom OLED user interface, SD card file storage, and a 4-button navigation menu.

## 📖 Project Overview
Most programmers require a computer to run software like AVRDUDE. This project aims to create a fully standalone tool: you plug in the target board, select a `.hex` file from the SD card using the onboard buttons, and flash the chip instantly.

**Target Chip:** ATmega64A (AVR)
**Brain:** Arduino Nano (ATmega328P)
**UI:** 128x64 I2C OLED (SSD1306)
**Storage:** MicroSD Card Module

---

## ✨ Features
- **Standalone Operation:** Reads `.hex` files directly from a FAT32 MicroSD card.
- **Custom Boot Sequence:** Displays custom company logos and chip status on startup.
- **Interactive Menu:** 4-button navigation (Up, Down, Select, Back) with smart scrolling for long file lists.
- **Software SPI Engine:** Flashes the ATmega64A using a custom bit-banged ISP protocol.
- **Safe Testing:** Includes a "Handshake" test mode to verify connections and read chip signatures before attempting to flash.

---

## 🔌 Hardware & Wiring Diagram

### 1. The Brain (Arduino Nano Connections)
The Arduino Nano handles the UI and the SD card using its hardware SPI and I2C buses.

| Component | Module Pin | Connects to Nano Pin |
| :--- | :--- | :--- |
| **OLED Display** | VCC | **5V** |
| | GND | **GND** |
| | SDA | **A4** |
| | SCL | **A5** |
| **MicroSD Module** | VCC | **5V** |
| | GND | **GND** |
| | CS | **D10** |
| | MOSI | **D11** |
| | MISO | **D12** |
| | SCK | **D13** |
| **Push Buttons** | UP | **D3** (Other leg to GND) |
| | DOWN | **D2** (Other leg to GND) |
| | SELECT | **D4** (Other leg to GND) |
| | BACK | **A0** (Other leg to GND) |

### 2. The Target (ATmega64A ISP Connections)
Because the SD card uses the Nano's hardware SPI pins (D11-D13), we use "Software SPI" on separate pins (D5-D8) to program the target ATmega64A.

*Note: The ATmega64A uses a non-standard ISP pinout (PDI/PDO on RXD0/TXD0), not standard MOSI/MISO.*

| Nano Pin | Target 10-Pin Header | ATmega64A Pin | Purpose |
| :--- | :--- | :--- | :--- |
| **Nano D5** | Pin 1 | Pin 2 (RXD0) | Data In (PDI) |
| **Nano D6** | Pin 9 | Pin 3 (TXD0) | Data Out (PDO) |
| **Nano D7** | Pin 7 | Pin 11 (SCK) | Clock |
| **Nano D8** | Pin 5 | Pin 20 (RESET) | Reset |
| **Nano GND** | Pin 4, 6, 8, or 10 | GND | Ground (Must be shared) |

*(⚠️ **Power Warning:** If the target board is already powered by its own AC/DC supply, **DO NOT** connect the Nano's 5V pin to the target. Only connect GND and the data lines. If powering from an external 5V adapter, connect the adapter + to Pin 2 and - to Pin 4).*

---

## 📚 Required Libraries
To compile this project, you need to install the following libraries via the Arduino Library Manager:

1.  **Adafruit SSD1306** (Driver for the OLED screen)
2.  **Adafruit GFX Library** (Graphics engine for drawing text and logos)
3.  **SPI.h** (Built-in: For SD Card)
4.  **SD.h** (Built-in: For reading HEX files)
5.  **Wire.h** (Built-in: For OLED I2C)

---

## 🖼️ The UI & Logo Process
To make the tool look professional, custom images (STE and TriTroIn logos) were converted into hexadecimal bitmap arrays.

1.  Images were cropped to **128x32 pixels**.
2.  Colors were inverted (Black background, White logo) because OLED screens treat `0` as OFF and `1` as ON.
3.  The images are stored in the Arduino's Flash memory using the `PROGMEM` keyword to save RAM.

```cpp
// Example of PROGMEM storage
const unsigned char STE_Logo [] PROGMEM = {
  0x00, 0x00, 0x01, 0xff, 0xff, 0xff, /* ... */ 
};
