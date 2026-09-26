## B. INTERNAL firmware (legacy)

Firmware labeled as `INTERNAL` enables the device to operate independently as an eBUS device, eliminating the need for external control software like ebusd. To assess both passively received and actively sent commands, these must be installed in the internal command store. The outcomes of evaluated messages can be saved in this store, actively sent via MQTT, or accessed through HTTP.

**Key Features:**

- **Port Access:** Read and write operations are facilitated through ports 3333, 3334, and 3335 (supporting the ebusd enhanced protocol).
- **Internal Command Store:** Supports both active and passive commands.
- **Command Installation:** Commands can be installed via MQTT or HTTP uploads.
- **Persistent Storage:** Installed commands are saved in NVS memory and automatically loaded upon device restart.
- **Message Evaluation:** Received or sent messages are processed, with results published to MQTT.
- **Non-Installed Command Support:** Non-installed commands can be sent via MQTT.
- **eBUS Device Scanning:** The system supports scanning for eBUS devices.
- **Startup Scanning:** Automatic detection of eBUS devices occurs during startup.
- **Message Forwarding:** Messages recognized through patterns can be forwarded via MQTT.
- **Value Reading/Writing:** The system allows reading and writing values using these commands via MQTT or HTTP.
- **Home Assistant Auto Discovery:** Available for certain types of devices.

**To clarify: There is no automatic configuration like in ebusd.**

This firmware is powered by the ebus library, which can be found at [C++ library for eBUS communication](https://github.com/yuhu-/ebus). 

## What's next after flashing?

In addition to all other settings, please check the "eBUS configuration" after flashing. For the first boot, you can safely start with the following settings.

<img width="404" height="305" alt="grafik" src="https://github.com/user-attachments/assets/c6a306a9-5dc2-41a9-b6e9-11f8611976c3" />

- You should use an ebusd address suitable for your environment. ff is reserved for service devices such as PCs.
- If there are valid telegrams on the bus, you can view them under "Logs".
    





