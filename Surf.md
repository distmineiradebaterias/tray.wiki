The box, from QZ.

<img width="100%" alt="QZ Surf Logo" src="https://github.com/user-attachments/assets/860b44ae-a3fb-4ff3-9f3e-20e14a687b3e" />

### Compatibility
* :white_check_mark: 2.3 | :white_check_mark: 2.2.6+ [...](Roadmap)

# Update 2026-07-26
## Project on hold
This project is on hold due to a cancelled partnership agreement with our firmware provider.  Thanks again to all the early beta testers! -Tres


## Description

[QZ Surf](https://qz.io/surf) is a stand-alone [print-server](print-server) hardware for [QZ Tray](getting-started) that simplifies the configuration for secure communication to a print-server instance.

<details>
<summary>Product details (click to expand)</summary>

## Project on hold
This project is on hold due to a cancelled partnership agreement with our firmware provider.  The below is kept in the event we can create our own firmware and bring this product back to life.

<table>
<tr>
<td><img height="334" alt="device in shipping box" src="https://github.com/user-attachments/assets/6eb6c5ed-dce3-400f-8dd6-b830ad3a8a9c" /></td>
<td><img height="334" alt="device connected to router" src="https://github.com/user-attachments/assets/d92cd0d5-5599-42ab-a5d4-adbca18c1ae0" /></td>
</tr>
<tr><td colspan=2>
<img width="890" alt="device with phone in warehouse" src="https://github.com/user-attachments/assets/f585c464-218c-4aee-a588-164eb096ccdf" />
</td>
</table>


## Purpose

Portable, sandboxed devices (such as iPads, iPhones, Android Tablets, Android Phones and Chromebooks) historically have **strict requirements for secure-communication** to QZ Tray, but this has been [historically challenging](print-server#https-support) to support in the field.

## Features

* QZ Surf has a small-footprint, yet runs a full-blown instance of QZ Tray, offering 100% feature-parity with the Desktop version.
* To connect to a QZ Surf box, please ask your app team to add a new `connect` option.  Your box has a name, such as `orca` printed on the top of the box.  You'll need this name to connect to it.
* For most devices, QZ Surf is plug-and-play.  If your device doesn't show up, scan the QR code on the top of the QZ Surf box and click the "Add CUPS Queue" link.

# The Interface

The interface is a familiar configuration screen with the details that matter most such as uptime, resource usage, network information, printer info, USB devices and QZ Tray status.

Wi-Fi setup is as simple as selecting your network and typing your password.

<img with="100%" alt="QZ Surf Configuration Page" src="https://github.com/user-attachments/assets/94c5e10c-3359-4457-9308-a5b101efd9c2" />

## Hardware

QZ Surf is powered by a Raspberry Pi 5 8GB model running Raspbian (Debian) OS on ARM64 architecture.

### Specification
| Hardware            | Details/Specification                                    |
|-------------------|----------------------------------------------------------------|
| **Processor** | Broadcom BCM2712 2.4GHz quad-core 64-bit Arm Cortex-A76         |
| **RAM** | 8GB LPDDR4X-4267 SDRAM                       |
| **Storage** | MicroSD card slot             |
| **Wireless** | Dual-band 802.11ac Wi-Fi® & Bluetooth 5.0 / BLE                 |
| **USB Ports** | 2 × USB 3.0 (5Gbps simultaneous) & 2 × USB 2.0                  |
| **Ethernet** | Gigabit Ethernet |
| **Power** | 5V/5A DC via USB-C (Power Delivery supported)                   |

> 💡 NOTE:
> Hardware specifications are subject to change

<img with="100%" alt="QZ Surf 3D Render" src="https://github.com/user-attachments/assets/07d1c942-df6c-4697-9b54-9a3c4946788c" />

## Infrastructure 

QZ Surf works by binding an address (e.g `orca.qz.surf`) to your local network and receiving a certificate for secure communications.  This requires:
* Connectivity to a certificate authority server (e.g. LetsEncrypt)
* Connectivity to a DNS registrars (e.g. Cloudflare)

## Integration

Integration is as simple as providing your users a name field to connect to. 

> <img width="387" height="272" alt="image" src="https://github.com/user-attachments/assets/74b42d85-d057-423c-bee5-db503988f1c5" />
>
> 💡 **Note:**  If you already have a QZ Surf box, you can test your connection right now by visiting https://demo.qz.io and clicking the down arrow on the "Connect" button.


Are you the app developer?  That's simple too!
> ```diff
> // Each QZ Surf box has its own unique name
> - qz.websocket.connect();
> + qz.websocket.connect({ host: "orca" }); // qz-tray@2.2.6+
> ```
> 💡 **Note**: If you're a developer, the code is as simple as adding the `host` parameter to your `qz.websocket.connect()` call.

## Availability and Pricing

~~QZ Surf is available in limited quantities during a beta rollout in the second quarter of 2026.  Please inquire at [sales@qz.io](mailto:sales@qz.io?subject=QZ%20Surf&cc=support@qz.io) for pricing and availability.~~

~~Compatibility with websites will depend on cooperation from your website maintainer.~~

QZ was working with a 3rd party firmware provide that's recently backed out, this project is on hold until further notice.

</details>
