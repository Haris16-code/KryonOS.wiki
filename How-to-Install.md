# How to Install KryonOS

There are two primary ways to install KryonOS onto your ESP32: using precompiled binaries (easiest) or building it from the source code.

## Option 1: Use Web Flasher (Recommended)

<div align="center">

### Web Flasher

Flash KryonOS directly to your supported ESP32 device from your browser. No manual firmware downloading or flashing tools required.

<a href="https://kryonos.harislab.tech/flasher">
  <img src="https://img.shields.io/badge/Open-Web%20Flasher-0284C7?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Open KryonOS Web Flasher">
</a>

</div>

---

## Option 2: Build it Yourself (PlatformIO)

If you want to modify the C++ core or compile the OS for a custom pinout, you'll need to build it from source.

1. **Prerequisites:** Install [Visual Studio Code](https://code.visualstudio.com/) and the [PlatformIO IDE extension](https://platformio.org/).
2. **Download Source:** Clone the repository or download the ZIP file.
3. **Open Project:** Open the `KryonOS` folder in VS Code. PlatformIO will automatically install required libraries (like `TFT_eSPI` and `ArduinoJson`).
4. **Compile and Upload:** Connect your ESP32 and click the `Upload` button in PlatformIO, or run the following command in the terminal:
```bash
pio run -t upload
```

*Note: The first compilation might take a few minutes as it downloads dependencies.*