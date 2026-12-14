**ESP Buttons – SongHub Karaoke Controller Firmware (LCD TFT Version v13.1)**
Official compiled firmware for the ESP Buttons LCD TFT remote. This version is specifically designed for the 2.8" (240x320) TFT Touchscreen display and is compatible with both **ESP32-C3** and **ESP32 Wrover (30/38 Pins)**.

---

### 🚀 Getting Started

**1. Prepare Your Song List (XLS to TSV)**
Before flashing, you need your songs in a `.tsv` format. Use our web-based converter to turn your `songhub_prebuilt_songlist.xls` file into a `songs.tsv` file.
👉 **[Click here for the Web-Based XLS to TSV Converter][(https://ryusukilight.github.io/esp-buttons-firmware-LCD-Red/XLS_to_TSV_for_touch_Type.html)](https://github.com/Ryusukilight/esp-buttons-firmware-LCD-Red/blob/main/XLS_to_TSV_for_touch_Type.html)**

**2. Flash the Firmware**
Use the One-Click Web Flasher below to install the firmware on your board.

**[Click here to use the One-Click Web Flasher](https://ryusukilight.github.io/esp-buttons-firmware-LCD-Red/flash.html)**

---

### ⚡ One-Click Web Flasher (Easiest Method)
You don't need to install Arduino IDE or any local tools to flash this firmware!
1. Plug your ESP32-C3 or ESP32 Wrover into your computer using a data-capable USB cable.
2. Open **Google Chrome** or **Microsoft Edge** on your computer (Firefox and Safari are not supported).
3. Go to the Web Flasher page: **[Click Here to Flash](https://ryusukilight.github.io/esp-buttons-firmware-LCD-Red/flash.html)**
4. Click the **CONNECT & INSTALL** button.
5. A pop-up will appear asking you to select a Serial Port. Select the COM port for your ESP32 and click Connect.
   * *Tip for ESP32-C3: If the port doesn't show up, hold the BOOT button, press and release the RESET/EN button, then release the BOOT button.*
6. Click **INSTALL** and wait for the progress bar to reach 100%.
7. Once finished, press the RESET (EN) button on your board (or unplug and replug the USB cable) to boot into the new firmware.

### 📦 Manual .bin Download & Flashing
If you prefer to download and flash the compiled `.bin` file directly, each binary in this release is a merged, all-in-one image (bootloader, partitions, and application combined) that flashes at offset `0x0`.

**Available Firmware Files (v13.1):**
*   **ESP32-C3 SuperMini:** `ESP32_C3_LCD_10.bin`
*   **ESP32 Wrover (30-Pin / 38-Pin):** `ESP32_Wrover_LCD_10.bin`

**Flashing via ESP Web Tool (0x0):**
1. Download the appropriate `.bin` file for your board from the Assets below.
2. Open Chrome/Edge and go to [ESP Web Tool](https://espressif.github.io/esptool-js/).
3. Connect your board via USB, click **Connect**, and choose your COM port.
4. (Optional) Click **Erase Flash** for a clean install.
5. Set **Flash Address** to `0x0`, choose your `.bin` file, and click **Program**.
6. Reset or replug the board once programming reaches 100%.

---

### 🚀 What's New in v13.1?
*   **TFT Touchscreen Interface:** Fully redesigned UI for the 240x320 TFT display with responsive touch controls.
*   **Idle Scroll Text:** Added a scrolling text feature when no song code is entered.
*   **Fixed Header Alignment:** Improved the Wi-Fi status display on the top bar.
*   **Enhanced Soundpad:** Dedicated screen with LAUGH, BOO, CLAP, NICE, and BGV controls.
*   **Wi-Fi & Host Setup:** Built-in touchscreen keyboard and IP entry screens, so you can configure the remote without needing a phone or PC.
*   **BGV & Melody Controls:** Quick access to background vocal toggle and melody on the touchscreen.

---

### 🔌 Hardware Pin Connections (TFT & Touch)
This firmware is designed for the 2.8" TFT Touchscreen (XPT2046) and is pre-configured for the following pins in the code. **Please double-check your wiring against these pins before powering on.**

**1. ESP32-C3 SuperMini**
*   TFT SCK (Clock): **GPIO 18**
*   TFT MOSI (Data): **GPIO 19**
*   TFT MISO: **GPIO 23**
*   TFT CS (Chip Select): **GPIO 21**
*   Touch IRQ: **GPIO 36**
*   VCC / GND: 3.3V & GND

**2. ESP32 Wrover (30-Pin / 38-Pin)**
*   *Note: The code uses the standard `TFT_eSPI` library configuration. Ensure your `User_Setup.h` in the Arduino IDE matches your exact wiring. The default pins for this build are:*
*   TFT SCK (Clock): **GPIO 18**
*   TFT MOSI (Data): **GPIO 19**
*   TFT MISO: **GPIO 23**
*   TFT CS (Chip Select): **GPIO 21**
*   Touch IRQ: **GPIO 36**
*   VCC / GND: 3.3V & GND
*   *(If your Wrover board uses different pins, you must modify the `TFT_eSPI` `User_Setup.h` file and recompile the code).*

---

### 🔑 Activation & Registration
1. Connect to the device's local Wi-Fi hotspot: `EBJRemote` (Password: `EBJ12345`).
2. Open a browser and go to: `http://192.168.4.1`.
3. The screen will show your **Device ID (HWID)** (you can also see the last 6 digits on the TFT screen under Settings).
4. Copy the HWID and send it to the developer to get your `OK88-...` activation key.
5. Paste the key into the registration box and click **REGISTER DEVICE**. The board will reboot automatically.

---

### 📩 Getting an Activation Key
To purchase or request an activation key, message the developer directly on Facebook:
*   **Developer:** ArnelJr
*   **Facebook:** [Electronicsbuilds by ArnelJr](https://www.facebook.com/Arneljreasybuild)
*   **GitHub:** [Ryusukilight](https://github.com/Ryusukilight)

### ⚠️ Disclaimer
*   **Personal Use Only:** Compiled .bin files and web flasher builds are for personal use only. Do not sell, redistribute, or claim this firmware as your own.
*   **Hardware Risk:** Flash at your own risk and verify your board type and wiring before powering on. The developer is not responsible for bricked devices or damaged hardware.
*   **Anti-Tampering:** Bypassing activation, extracting source code, or modifying compiled firmware is strictly prohibited.
