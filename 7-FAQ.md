# Firmware FAQ

This FAQ focuses on recurring eBUS adapter setup and firmware questions. Defaults and port assignments below describe the current firmware; older releases and different adapter revisions may behave differently.

## Hardware and firmware

### Can I use this firmware on any ESP32 or ESP8266 board?

No. The firmware needs a supported eBUS adapter board with the required eBUS interface circuitry. A generic ESP module cannot connect directly to the eBUS line. Check the adapter hardware documentation and select a firmware image intended for that board revision.

### Which firmware mode should I use?

- **Bridge** is for a separate computer or Home Assistant add-on running `ebusd`. The adapter forwards eBUS traffic over TCP.
- **INTERNAL** runs the polling and command logic on the adapter and can publish data through MQTT with Home Assistant autodiscovery.

Choose Bridge if you already use `ebusd`; choose INTERNAL if you want the adapter to handle polling and MQTT itself. See [Bridge mode](https://github.com/danielkucera/esp-ebus/wiki/5.-Bridge-mode) and [INTERNAL firmware](https://github.com/danielkucera/esp-ebus/wiki/6.-INTERNAL-firmware-current) for details.

### What are the default Wi-Fi access point credentials?

The current firmware advertises the access point as `esp-eBus`; its default password is `ebusebus`. Connect to that network and use the web interface to enter your home Wi-Fi credentials. The AP password can be changed with the `apModePassword` setting. Older firmware or a previously configured device may use a different password.

Once connected to your home network, the default hostname is `esp-eBus.local` where mDNS is supported. Otherwise, find the adapter's IP address in your router.

### The access point does not appear. What should I check?

Confirm that the adapter is powered and that the firmware image matches the board revision and intended firmware mode. If it is still missing, collect the board revision, firmware version, LED behavior, and USB serial boot log. Do not repeatedly flash arbitrary full-flash images; recovery steps depend on the exact hardware revision.

## Home Assistant and eBUS

### Do I need `ebusd` for Home Assistant?

Not necessarily. In Bridge mode, run `ebusd` on another device and connect it to the adapter; Home Assistant can then use the `ebusd` integration. In INTERNAL mode, the adapter can publish MQTT data and Home Assistant discovery without a separate `ebusd` instance. See the [README](../README.md#smart-home-integration) for the mode overview.

### Which TCP port should `ebusd` use?

The current firmware exposes these Bridge listeners:

| Port | Listener |
| --- | --- |
| `3333` | Regular |
| `3334` | Read-only |
| `3335` | Enhanced |

Match the `ebusd` connection mode to the listener you select.

### Wi-Fi works, but no eBUS data is visible. What does that mean?

Wi-Fi connectivity only confirms the network link. Check that the firmware mode and image match the adapter, that `ebusd` is using a supported listener, and that the board is wired according to its hardware documentation. For help, include the adapter revision, firmware version, boiler/controller model, selected TCP listener, and relevant status or serial logs.

Compatibility with eBUS at the physical layer does not guarantee that every boiler exposes the same data or commands. Available values also depend on the appliance and, when used, the `ebusd` configuration files.

### Is this compatible with my boiler?

The adapter is intended for eBUS systems, including many Vaillant-based installations, but support for a particular model and its available values cannot be guaranteed from the brand alone. Check that the appliance has an eBUS connection and look for model-specific support in the relevant `ebusd` configuration or firmware profile.

## Updating and troubleshooting

### How should I update the firmware?

Use a release image for the exact adapter hardware revision and the firmware mode you want. Follow the update method documented for that board and release; some builds support network updates, while recovery may require USB. Start at the [releases page](https://github.com/esp-ebus/esp-ebus-firmware/releases) and see [Device Commands](commands.md) for the current INTERNAL OTA examples.

Do not use a full-flash image for a different hardware family. If an update fails, keep the complete flashing log and boot log and confirm the board revision before trying recovery steps.

### What information should I include when asking for support?

Include the adapter hardware revision, firmware version and mode, boiler/controller model, what you expected and what happened, the LED behavior, the network address or selected TCP listener (if relevant), and a short status or serial log. Remove Wi-Fi passwords, MQTT credentials, and other secrets before sharing logs.

> **Electrical warning:** Never connect an external power supply to the eBUS terminals. Follow the adapter's hardware-specific power and wiring instructions; incorrect power can damage the transmit circuit.