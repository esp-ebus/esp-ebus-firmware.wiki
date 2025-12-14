Firmware labeled as `INTERNAL` enables the device to operate independently as an eBUS device, eliminating the need for external control software like ebusd. To assess both passively received and actively sent commands, these must be installed in the internal command store. The outcomes of evaluated messages can be saved in this store, actively sent via MQTT, or accessed through HTTP.

**Key Features:**

- **Port Access:** Read and write operations are facilitated through ports 3333, 3334, and 3335 (supporting the ebusd enhanced protocol).
- **Status Queries:** Status checks can be conducted through port 5555.
- **Internal Command Store:** Supports both active and passive commands.
- **Command Installation:** Commands can be installed via MQTT or HTTP uploads.
- **Persistent Storage:** Installed commands are saved in NVS memory and automatically loaded upon device restart.
- **Message Evaluation:** Received or sent messages are processed, with results published to MQTT.
- **Non-Installed Command Support:** Non-installed commands can be sent via MQTT.
- **eBUS Device Scanning:** The system supports scanning for eBUS devices.
- **Startup Scanning:** Automatic detection of eBUS devices occurs during startup.
- **Message Forwarding:** Messages recognized through patterns can be forwarded via MQTT.
- **Value Reading/Writing:** The system allows reading values from stored commands via MQTT and writing values using these commands.
- **Home Assistant Auto Discovery:** Available for certain types of devices.

This firmware is powered by the ebus library, which can be found at [C++ library for eBUS communication](https://github.com/yuhu-/ebus). 