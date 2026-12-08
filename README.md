<p align="center">
  <img src="assets/obk-performance-logo.png" width="400" alt="OBK Performance">
</p>

<h1 align="center">OBK EasyConnect</h1>

<p align="center">BMW Diagnostic Interface Manager by OBK Performance</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2f3b45?style=flat-square" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/platform-x86%20%7C%20.NET%20Framework%204.8-2f3b45?style=flat-square" alt="Platform: x86, .NET Framework 4.8">
</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#system-requirements">System requirements</a> ·
  <a href="#download">Download</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

---

## Overview

OBK EasyConnect is a Windows application for setting up BMW diagnostic interfaces. It brings the configuration of the EDIABAS connection, K+DCAN cable setup and related workshop tools together in one compact window, available in English and German.

The application is a single executable and does not need to be installed.

## Features

### Connection setup

| Connection type | What you can configure |
|---|---|
| **K+DCAN** | USB cable, COM port and latency timer |
| **ENET** | Vehicle IP address with automatic detection and gateway (ZGW) search |
| **ICOM** | Device search, protocol (RPLUS, Remote, ENET Passthrough) and mode selection |
| **Remote** | Remote host, port and protocol (Remote or RPLUS) |

- Selection of the EDIABAS installation and optional x64 EDIABAS (`LoadWin64`)
- Status information that distinguishes between the selected and the saved connection type

### K+DCAN cable setup

- Detection of connected FTDI-based cables, with selection if several are present
- Overview of device, driver status, driver version, COM port and latency timer
- Driver installation from within the application
- COM port assignment with a latency timer of 1 ms, written to the EDIABAS `OBD.ini`
- Configuration check and restore of the original settings

### ICOM device functions

- Reserve and release an ICOM
- Reboot the device
- Enable the internal DHCP server of the ICOM

### Workshop tools

- **ENET Forwarder:** forwards BMW ENET diagnostic traffic (TCP 6801 / UDP 6811) between a local network interface and the vehicle gateway
- **ZGW Reset:** restarts the vehicle gateway through an EDIABAS diagnostic job, using K+DCAN or ICOM, to release its DHCP lease and return it to a 169.254.x.x address
- **WinKFP Data:** points WinKFP to local SP-Daten chassis folders without copying files

### Application

- English and German user interface
- Access to application log files
- Update check at startup (can be switched off) and on demand. It only opens the release page; nothing is downloaded or installed automatically, and no telemetry is sent

## System requirements

| Component | Requirement |
|---|---|
| Operating system | Windows 10 or Windows 11 |
| Runtime | Microsoft .NET Framework 4.8 |
| EDIABAS | An existing installation (folder containing `ebas32.dll`). Not included |
| Interface hardware | K+DCAN cable, ENET cable, ICOM or remote host, depending on the connection type |
| K+DCAN cable setup | 64-bit Windows 10 (version 2004 or later) or Windows 11, an FTDI-based cable (VID 0403, PID 6001) and EDIABAS in `C:\EC-APPS\EDIABAS\BIN` |
| WinKFP Data | Existing WinKFP installation and SP-Daten. Not included |
| Permissions | Administrator rights are requested only when the K+DCAN cable or its driver is changed |
| Internet access | Only needed for the update check |

## Download

**[Download the latest release](../../releases/latest)**

No public release is available yet.

### Verify your download

Releases are provided with a SHA-256 checksum file. Compare its content with the result of:

```
certutil -hashfile OBK_EasyConnect.exe SHA256
```

## Changelog

Version 1.0.1 has not been released yet. Changes for each version are listed in the [changelog](CHANGELOG.md).

---

<sub>© 2026 OBK Performance. BMW is a registered trademark of Bayerische Motoren Werke AG. OBK Performance is not affiliated with or endorsed by BMW AG. All other product names are the property of their respective owners.</sub>
