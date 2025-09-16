# Documentation

IoT Inspector is a New York University led research project to help everyone understand the security and privacy risks within their own smart homes.

## For users

[Download and install](https://github.com/nyu-mlab/iot-inspector-client/wiki/Download-&-Install) IoT Inspector.

You can find [screenshots](https://github.com/nyu-mlab/iot-inspector-client/wiki/Screenshots-(Windows)) for installing and running IoT Inspector.

Various [FAQs](https://github.com/nyu-mlab/iot-inspector-client/wiki/Frequently-Asked-Questions), including our data collection policy.

Questions? [Talk](https://github.com/nyu-mlab/iot-inspector-client/wiki/Contact-us) to the researchers.

## For developers

More details coming in September 2023.

To learn how Inspector scans the network and captures the traffic, look at the `core/start.py` file. The relevant modules include `arp_scanner.py`, `arp_spoofer.py`, and `packet_*.py`.

To learn how Inspector constructs the user interface, follow the `ui/start.bash` command.

See [Developers' Guide](https://github.com/nyu-mlab/iot-inspector-client/wiki/Guide-for-Developers-and-Contributors) for more information.

IoT Inspector also performs device identification, which predicts IoT vendors from network traffic metadata (OUI, DHCP, hostnames, etc.).  
See the [Device Identification documentation](https://github.com/nyu-mlab/iot-inspector-client/wiki/Device-Identification) for usage details.

## For researchers

Coming in September 2023.