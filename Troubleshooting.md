# Troubleshooting

This page covers common issues and solutions for the OpenIRBlaster.

## Power & Connection Issues

### Device won't power on
- **Check USB-C cable**: Some cables are charge-only. Try a different cable.
- **Verify power source**: Ensure your USB power source provides at least 500mA at 5V.
- **Inspect solder joints**: Cold solder joints on the USB-C connector or AZ1117 regulator are common culprits.

### Device powers on but won't connect to WiFi
- **Check credentials**: Double-check your WiFi SSID and password in the ESPHome configuration.
- **2.4GHz only**: The ESP8266 only supports 2.4GHz networks, not 5GHz.
- **Signal strength**: Move the device closer to your router during initial setup.

### ESPHome can't find the device
- **Same network**: Ensure your computer running ESPHome is on the same network as the device.
- **mDNS issues**: Some routers block mDNS. Try using the device's IP address directly.
- **Firewall**: Check that your firewall allows traffic on port 6053 (ESPHome native API).

## IR Transmission Issues

### Device doesn't control my equipment
- **Line of sight**: Ensure at least one of the IR LEDs has clear line of sight to the target device.
- **Learn the codes**: Use the IR receiver to learn your device's specific codes rather than using generic ones.
- **Carrier frequency**: Most devices use 38kHz, but some use 36kHz or 40kHz.

### IR transmission is weak or intermittent
- **Check LED orientation**: Ensure IR LEDs are installed with correct polarity (longer leg = anode).
- **MOSFET solder joint**: Verify the IRLML6344 MOSFET has good solder connections.
- **Power supply**: Weak IR can indicate insufficient current. Each LED draws ~100mA when transmitting.

### IR receiver not learning codes
- **Distance**: Hold your remote 2-6 inches from the receiver during learning.
- **Direct aim**: Point the remote directly at the TSOP38238 receiver.
- **Check logs**: Monitor ESPHome logs to see if any signal is being received.
- **Interference**: Fluorescent lights and sunlight can interfere with IR reception.

## Home Assistant Integration Issues

### Device shows as unavailable in HA
- **API password**: Ensure the API password matches between ESPHome config and HA.
- **Network connectivity**: Verify the device is still connected to WiFi.
- **Restart HA**: Sometimes a Home Assistant restart resolves stale connections.

### Buttons/switches don't appear in HA
- **Reload integration**: Go to Settings > Devices & Services > ESPHome > Reload.
- **Check YAML**: Verify your ESPHome config has the correct entity definitions.

## Hardware Assembly Issues

### Smoke or burning smell during power-on
**IMMEDIATELY DISCONNECT POWER**
- Check for solder bridges between adjacent pads
- Verify component polarity (especially the AZ1117 regulator)
- Inspect for reversed components

### Components getting hot
- **AZ1117 regulator**: Mild warmth is normal; hot to touch indicates a short.
- **MOSFET**: Should stay cool during normal operation.
- **ESP-12F**: Moderate warmth during WiFi activity is normal.

## Getting More Help

If you're still stuck:

1. **Check existing issues**: [GitHub Issues](https://github.com/jaycollett/OpenIRBlaster/issues)
2. **Open a new issue**: Include your ESPHome logs and describe the problem in detail
3. **Community forums**: [Home Assistant Community](https://community.home-assistant.io/)

---

*Found a solution not listed here? Please contribute by editing this wiki!*