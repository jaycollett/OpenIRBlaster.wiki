# OpenIRBlaster Wiki

OpenIRBlaster is an open-source infrared transceiver designed for Home Assistant integration via ESPHome. This wiki provides comprehensive documentation for building, configuring, and troubleshooting the device.

---

## Overview

OpenIRBlaster combines an ESP8266-based microcontroller with a 360-degree IR LED array and a TSOP38238 IR receiver. The device operates at 38kHz by default but supports alternative frequencies (36kHz, 40kHz) through firmware configuration.

**Key Specifications**

| Parameter | Value |
|-----------|-------|
| Microcontroller | ESP-12F (ESP8266) |
| IR Frequency | 38kHz (configurable) |
| IR LEDs | 8x IR333-A 940nm |
| Power Input | 5V DC via USB-C |
| Power Draw | ~500mA peak (1A supply recommended) |
| Connectivity | Wi-Fi 802.11 b/g/n |

---

## Documentation

### Getting Started
- [Hardware Overview](Hardware-Overview) - Schematic walkthrough, component selection, and design rationale
- [Building Your Own](Building-Your-Own) - PCB assembly guide with step-by-step instructions

### Configuration
- [Firmware & ESPHome](Firmware-and-ESPHome) - Flashing instructions, YAML configuration, and customization options
- [Home Assistant Integration](Home-Assistant-Integration) - Device setup, entity configuration, and automation examples

### Reference
- [Troubleshooting](Troubleshooting) - Common issues and solutions
- [FAQ](FAQ) - Frequently asked questions

---

## Project Resources

| Resource | Link |
|----------|------|
| Source Code | [GitHub Repository](https://github.com/jaycollett/OpenIRBlaster) |
| Hardware Files | [Eagle CAD Files](https://github.com/jaycollett/OpenIRBlaster/tree/master/hardware) |
| Blog Post | [Project Introduction](https://www.jaycollett.com/?p=1692) |
| ESPHome | [ESPHome Documentation](https://esphome.io) |

---

## Contributing

Contributions are welcome. Please submit issues and pull requests through the [GitHub repository](https://github.com/jaycollett/OpenIRBlaster).

## License

This project is open source. See the repository for license details.