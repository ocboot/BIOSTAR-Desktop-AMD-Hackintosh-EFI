# BIOSTAR Desktop AMD — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-AMD-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-3-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **BIOSTAR Desktop AMD** (Desktop, AMD).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **BIOSTAR A520MS** | - | - | macOS | [Download 7z](https://github.com/ocboot/BIOSTAR-Desktop-AMD-Hackintosh-EFI/releases/download/latest/BIOSTAR-A520MS-EFI.7z) · [Details](https://ocboot.com/biostar-a520ms-efi/) |
| **BIOSTAR B550T-SILVER** | - | - | macOS | [Download 7z](https://github.com/ocboot/BIOSTAR-Desktop-AMD-Hackintosh-EFI/releases/download/latest/BIOSTAR-B550T-SILVER-EFI.7z) · [Details](https://ocboot.com/biostar-b550t-silver-efi/) |
| **BIOSTAR B650MP-E PRO RX6750GRE** | - | - | macOS | [Download 7z](https://github.com/ocboot/BIOSTAR-Desktop-AMD-Hackintosh-EFI/releases/download/latest/BIOSTAR-B650MP-E-PRO-RX6750GRE-EFI.7z) · [Details](https://ocboot.com/biostar-b650mp-e-pro-rx6750gre-efi/) |

## Model Notes & BIOS Settings

### BIOSTAR A520MS

Supports an iGPU-only setup with a 6-core CPU.

Refer to the BIOS folder for BIOS settings.

Notes:
- This EFI does not include Intel Wi-Fi kexts. The test machine uses a native/OOB Broadcom BCM94360CS wireless card with AirDrop and Handoff working.
- After booting into macOS for the first time, Ethernet may temporarily fail to initialize; rebooting a few times usually resolves it.

### BIOSTAR B650MP-E PRO RX6750GRE

Motherboard BIOS version is B65BOB27.BSS; if you encounter installation issues, try matching this BIOS version first.

BIOSTAR's BIOS implementation on this board is mediocre—even the DSDT cannot be dumped completely. If possible, consider using a different motherboard for a Hackintosh.

Note: RX 67XX dGPUs are not supported on macOS Tahoe 26.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/BIOSTAR-Desktop-AMD-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
