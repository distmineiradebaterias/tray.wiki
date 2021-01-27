Architecture
============

## Objective

The objective of this document is to explain the architectural design of QZ Tray and its components.

## Core Technologies

QZ Tray relies on the following core technologies, each with its own dependencies:
* Java
* JavaScript


## Overview
QZ Tray is a Java application which uses a WebSocket connection to send and receive data with a JavaScript client (usually a Web Browser).

* 🌐 Web Browser
   * JavaScript
      * [WebSocket Server](#websocket)
         * :coffee: Java
            * :printer: Printers
            * :credit_card: USB Devices
            * :balance_scale: Serial Devices
            * :open_file_folder: File IO (restricted)
            * :gear: TCP Sockets

### WebSocket

QZ Tray is able to communicate with the web browser by utilizing a secure WebSocket (`wss://`) running on `localhost` using a self-signed certificate.  With QZ Tray installed and running, this certificate can be examined by clicking **Advanced, Diagnostic, Browse Shared folder...** (e.g `C:\Program Data\qz\ssl`).

### Permissions

#### File Permissions

QZ Tray is installed using Administrator or root privileges, but is launched using standard, user permissions.  QZ Tray will read and write only to resources a user has permission to write to.  All file operations are done within the confines of a User profile or directory with exception of the shared directory.  Upon installation, QZ Tray will create and grant shared access to a shared directory.  This shared directory can be examined by clicking **Advanced, Diagnostic, Browse Shared folder...** (e.g `C:\Program Data\qz`).

#### Firewall

QZ Tray predominantly runs on port `8181`, on a secure [WebSocket](#websocket) and on port `8182` on an insecure [WebSocket](#websocket).

Due to the availability of ports, QZ Tray will attempt to open on ONE of the following ports.

|   Port      | Primary | Secondary | Tertiary | Quaternary |
|---------|--------------|----------------|---------------|------------|
| :lock: Secure | 8181 | 8282         | 8383          | 8484       |
| :unlock: Insecure | 8182 | 8283         | 8384          | 8485       |

##### Windows Firewall
To ensure viable communication, QZ Tray whitelists these ports in the Windows Firewall for all traffic using an [inbound Firewall rule](https://github.com/qzind/tray/blob/0a8c36ced45bf0546f2ac57c25a920144e3a729a/src/qz/installer/WindowsInstaller.java#L148-L152).

### AutoStart

QZ Tray will automatically start with the computer, however it also registers a URI handler (`qz:launch`) so that it can be launched by `href`.



## Java
Java is required to run QZ Tray.  Some components of QZ Tray also require Java FX, which is provided as a module by the Desktop installer.  It is possible to run QZ Tray without Java FX if the [`format: 'html'` APIs](https://qz.io/api/qz#.print) are avoided.

## JavaScript
JavaScript is required to communicate with QZ Tray though the [API](https://qz.io/api/).  