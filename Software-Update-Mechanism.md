The SSTV must have update capabilities to ensure resilience against errors and enable further development after flight model integration.

![](https://github.com/user-attachments/assets/fe2059d8-6fdc-4856-b6ee-122e491423dd)

The update mechanism should enable the MOVE-III maintainers to flash the ESP32 running the SSTV program using the ground station. The ground station communicates with the satellite using the [cubesat space protocol (csp)](https://github.com/libcsp/libcsp). The binary containing the SSTV software must therefore be packaged into this format. Since a CSP message only has limited payload capacity, a single update must be spread over multiple messages.

The messages are transmitted to the satellite via UHF and are forwarded to the CAN bus by the UHF receiver. They are then picked up and stored by the MCU on the payload sub-board. This MCU collects the messages, reconstructs the binary, verifies its validity and then flashes the ESP32 using UART. Since the bootloader of the ESP32 already has builtin UART flashing capability, the bootloader does not need to be customised.

The only drawback of this design is the necessity to buffer the entire binary in the payload MCU memory. Since the available memory on this device is limited, the total payload size is also restricted.