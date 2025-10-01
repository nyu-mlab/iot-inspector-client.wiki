# Documentation

IoT Inspector is a New York University-led research project designed to help individuals understand the security and privacy risks associated with their own smart homes.

## For users

[Download and install](https://github.com/nyu-mlab/iot-inspector-client/releases/download/v3.0.0/IoT_Inspector_Installer.exe) IoT Inspector.

You can find [screenshots](https://github.com/nyu-mlab/iot-inspector-client/wiki/Screenshots-(Windows)) for installing and running IoT Inspector.

Various [FAQs](https://github.com/nyu-mlab/iot-inspector-client/wiki/Frequently-Asked-Questions), including our data collection policy.

Questions? [Talk](https://github.com/nyu-mlab/iot-inspector-client/wiki/Contact-us) to the researchers.

## For developers

IoT Inspector 3 was released on October 1, 2025. We will be actively updating it for some current research. Please reach out if you have questions

To learn how Inspector scans the network and captures the traffic, look at the `core/start.py` file. The relevant modules include `arp_scanner.py`, `arp_spoofer.py`, and `packet_*.py`.

To learn how Inspector constructs the user interface, follow the `ui/start.bash` command.

See [Developers' Guide](https://github.com/nyu-mlab/iot-inspector-client/wiki/Guide-for-Developers-and-Contributors) for more information.

IoT Inspector also performs device identification, which predicts IoT vendors from network traffic metadata (OUI, DHCP, hostnames, etc.). See the [Device Identification documentation](https://github.com/nyu-mlab/iot-inspector-client/wiki/Device-Identification) for usage details.

## For researchers

Coming in September 2023.