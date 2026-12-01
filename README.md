# Lenovo YOGA Intel — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-9-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Lenovo YOGA Intel** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Lenovo Yoga 13** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-YOGA-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-Yoga-13-EFI.7z) · [Details](https://ocboot.com/lenovo-yoga-13-efi/) |
| **Lenovo Yoga 3 14** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-YOGA-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-Yoga-3-14-EFI.7z) · [Details](https://ocboot.com/lenovo-yoga-3-14-efi/) |
| **Lenovo Yoga 3 Pro** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-YOGA-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-Yoga-3-Pro-EFI.7z) · [Details](https://ocboot.com/lenovo-yoga-3-pro-efi/) |
| **Lenovo Yoga 4 Pro 900-13ISK** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-YOGA-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-Yoga-4-Pro-900-13ISK-EFI.7z) · [Details](https://ocboot.com/lenovo-yoga-4-pro-900-13isk-efi/) |
| **Lenovo YOGA 500-14IBD** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-YOGA-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-YOGA-500-14IBD-EFI.7z) · [Details](https://ocboot.com/lenovo-yoga-500-14ibd-efi/) |
| **Lenovo YOGA 530-14IKB 710-14IKB 720-12IKB 720-13IKB** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-YOGA-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-YOGA-530-14IKB-710-14IKB-720-12IKB-720-13IKB-EFI.7z) · [Details](https://ocboot.com/lenovo-yoga-530-14ikb-710-14ikb-720-12ikb-720-13ikb-efi/) |
| **Lenovo Yoga 7 Pro C930-13IKB** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-YOGA-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-Yoga-7-Pro-C930-13IKB-EFI.7z) · [Details](https://ocboot.com/lenovo-yoga-7-pro-c930-13ikb-efi/) |
| **Lenovo YOGA 710-14ISK** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-YOGA-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-YOGA-710-14ISK-EFI.7z) · [Details](https://ocboot.com/lenovo-yoga-710-14isk-efi/) |
| **Lenovo YOGA C940-14IIL** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-YOGA-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-YOGA-C940-14IIL-EFI.7z) · [Details](https://ocboot.com/lenovo-yoga-c940-14iil-efi/) |

## Model Notes & BIOS Settings

### Lenovo Yoga 13

iGPU, audio, basic trackpad gestures, and USB.

### Lenovo Yoga 3 Pro

The 3K display model must have DVMT modified first: run the parameter-writing `.bat` script inside `H2OUVE`. Without fixing DVMT, macOS will not boot. CPU performance is quite mediocre.

Same as Flex 3-1470.

### Lenovo Yoga 4 Pro 900-13ISK

For the 3K display variant, DVMT must be modified before installation (refer to the 3K display DVMT modification guide). Installation can be difficult; recommended only for experienced users.

### Lenovo YOGA 530-14IKB 710-14IKB 720-12IKB 720-13IKB

Despite having only 8GB RAM, it handles Ventura effortlessly (whereas Windows might struggle). The i7-7500U offers decent performance, and its dGPU is unsupported under macOS.

Known quirks: battery percentage reading is inaccurate (display-only); Bluetooth requires a warm reboot—use Bluetooth in Windows first, then reboot into macOS for it to work.

Universal EFI for 7th Gen 530-14IKB, 710-14IKB, 720-12IKB, and 720-13IKB models.

For 720-12IKB, change the audio layout-id to 21.

### Lenovo YOGA C940-14IIL

Avoid trying to Hackintosh this model if you value your sanity—installation is complicated. Do NOT use a vanilla USB installer; use a recovery image! Recovery image! Recovery image! For the 4K display variant, modify DVMT first. Turn off the physical webcam privacy switch, otherwise the camera will show black.

For the 4K screen version, modify DVMT first (see instructions in the included image).

Modifying DVMT is mandatory, otherwise it won't boot.

Do not attempt a vanilla install—it will not work.

Both touchscreen and trackpad work.

Additionally, there is a twin model called S940 where DVMT cannot be modified, so macOS cannot be installed on it.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Lenovo-YOGA-Intel-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
