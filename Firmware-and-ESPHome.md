# Firmware & ESPHome

This page covers firmware installation and ESPHome configuration for the OpenIRBlaster.

## Firmware Installation

### Option 1: Pre-built Binary (Easiest)

1. Download `factory_flash.bin` from [releases](https://github.com/jaycollett/OpenIRBlaster/releases)
2. Flash using [ESPHome Web Flasher](https://web.esphome.io/) or esptool
3. Connect to "OpenIRBlaster Setup" WiFi and configure your network
4. The device will appear in Home Assistant's ESPHome integration for adoption

### Option 2: Build from Source

1. Copy `hardware/firmware/factory_flash.yaml` to your ESPHome dashboard
2. Compile and flash to your ESP device
3. Connect to "OpenIRBlaster Setup" WiFi and configure your network

## ESPHome Configuration

The firmware exposes:

- **Switch**: `switch.<device>_ir_learning_mode` - Enables IR receiver
- **Service**: `esphome.<device>_send_ir_raw` - Transmits raw IR codes
- **Event**: `esphome.openirblaster_learned` - Fired when IR code is captured

### Customization

You can customize carrier frequency and other parameters in the ESPHome YAML. Most IR devices use 38kHz, but some use 36kHz or 40kHz.

---

*See [[Troubleshooting]] for firmware and connectivity issues.*
