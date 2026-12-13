![OpenCore logo](https://github.com/acidanthera/OpenCorePkg/raw/master/Docs/Logos/OpenCore_with_text_Small.png)

# Razer-Blade-15-Advanced-2019-RZ09-0301x-OpenCore
macOS on the Razer Blade 15 Advanced (2019) RZ09-0301x thanks to [Acidanthera's OpenCore bootloader](https://github.com/acidanthera/OpenCorePkg).

> [!WARNING]
> ### Updating your EFI to my latest EFI folder on macOS Sequoia or Tahoe
> 
> If you installed `macOS Sequoia or Tahoe` with an earlier version of my EFI folder which required root patching with the `OCLP-Mod` utility and wish to update your EFI to my latest EFI which eliminates the need for root patching, you <ins>**MUST**</ins> roll back the root patches before booting with the new EFI folder. Failing to do so will very likely result in a kernel panic on boot and thus an unbootable system! Please make sure you have a bootable USB stick with a backup of your working EFI folder on hand before proceeding with the update!
>
> To roll back the root patches, open the `OCLP-Mod` app, click on the upper right option (the same button used to apply the root patches) and wait for the process to complete. Now you may reboot your Razer Blade with the latest and greatest EFI folder downloaded from this repository. Once everything is confirmed working, you can uninstall the `OCLP-Mod` app with the [official uninstaller](https://github.com/laobamac/OCLP-Mod/releases/download/3.1.9/OCLP-Mod-Uninstaller.pkg).
>
> ### Installing or upgrading to macOS Tahoe
> 
> When  <ins>**upgrading**</ins> your existing installation to macOS Tahoe, you <ins>**MUST**</ins> log out of your `Apple Account` (iCloud) before proceeding with the upgrade. Furthermore make sure you <ins>**DESELECT**</ins> the option to enable `FileVault` disk encryption in the installer and do not sign into your `Apple Account` (iCloud) until the installer is done and you reach the desktop. Failing to do so will eventually encrypt your disk and prevent you from unlocking your disk with your password on restart.
>
> If `FileVault` disk encryption is enabled in your existing installation of macOS and you wish to keep it enabled in macOS Tahoe, then [carefully read the section below](https://github.com/jlempen/Razer-Blade-15-Advanced-2019-RZ09-0301x-OpenCore/tree/main#fixing-filevault-when-upgrading-to-macos-tahoe) before proceeding with the upgrade.
>
> When doing a <ins>**clean install**</ins> of macOS Tahoe, make sure you <ins>**DESELECT**</ins> the option to enable `FileVault` disk encryption in the installer and do not sign into your `Apple Account` (iCloud) until the installer is done and you reach the desktop. Failing to do so will eventually encrypt your disk and prevent you from unlocking your disk with your password on restart.
>
> If you wish to enable `FileVault` disk encryption in macOS Tahoe, [carefully read the section below](https://github.com/jlempen/Razer-Blade-15-Advanced-2019-RZ09-0301x-OpenCore/tree/main#fixing-filevault-when-upgrading-to-macos-tahoe).

## Latest News
* (20251213) Disabled `igfxfw` and enabled `rps-control` in the graphics DeviceProperties to fix screen tearing issues
* (20261213) Use [ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm) to replace all [AirportItlwm](https://github.com/OpenIntelWireless) kexts for Tahoe, Sequoia, Sonoma and Ventura. No need for root patches on Tahoe and Sequoia any more!
* (20261213) Use [IntelBTUnified](https://github.com/laguillo/IntelBTUnified) to replace all Bluetooth related kexts
* (20261213) Added the [SimpleHDA.kext](https://github.com/laobamac/SimpleHDA) which fixes audio without the need for root patches on macOS Tahoe
* (20260127) Added instructions to enable Wifi in the macOS Sequoia and Tahoe installer ([see section below](https://github.com/jlempen/Razer-Blade-15-Advanced-2019-RZ09-0301x-OpenCore/tree/main#enabling-the-intel-wireless-card-in-the-macos-sequoia-and-tahoe-installer)).
* (20260114) Added the `apfs_aligned.efi` driver to fix `FileVault` when upgrading to macOS Tahoe ([see section below](https://github.com/jlempen/Razer-Blade-15-Advanced-2019-RZ09-0301x-OpenCore/tree/main#fixing-filevault-when-upgrading-to-macos-tahoe)).

## Software Specifications
| Software         | Version                            |
| ---------------- | ---------------------------------- |
| Target OS        | Apple macOS 26 Tahoe, 15 Sequoia, 14 Sonoma and 13 Ventura |
| OpenCore         | [MOD-OC v1.0.9](https://github.com/wjz304/OpenCore_NO_ACPI_Build/releases/download/1.0.9_3ae03d9/OpenCore-Mod-1.0.9-RELEASE.zip) |
| SMBIOS           | MacBookPro16,1 |
| UEFI Firmware    | [Modified firmware v1.05](https://github.com/jlempen/Razer-Blade-15-Advanced-2019-RZ09-0301x-OpenCore/tree/main/UEFI%20Firmware) |
| SSD format       | APFS file system, GPT partition table |

## Abstract
The Razer Blade 15 Advanced (2019) RZ09-0301x is a perfect Hackintosh laptop. Its design is reminiscent of the trusty old 2006 17-Inch MacBook Pro once you remove all the ugly Intel, Razer and NVIDIA stickers from the palmrest. It sounds great with its 2 large speakers, the huge trackpad supports all the native gestures and feels like an Apple trackpad, the keyboard with its sexy RGB lighting is quite serviceable, the Razer Blade sleeps and wakes quickly and the battery holds around five hours under normal load.

> [!IMPORTANT]
> For macOS to be able to boot on the Razer Blade, the `Secure Boot` option _**must be disabled**_ in the UEFI BIOS.

> [!IMPORTANT]
> Samsung PM981 and PM991 SSDs are known to cause various kernel panics, as well as boot and hibernation issues. If you run into such problems, consider replacing the Samsung drive with an SSD from another brand. I've had no issues with the Western Digital Black SN850X drives, for instance.

## Disclaimer
This repository is neither a howto nor an installation manual. Using these files requires at least basic knowledge of [Acidanthera's OpenCore bootloader](https://github.com/acidanthera/OpenCorePkg), ACPI, UEFI and the art of hackintoshing in general. I recommend reading the excellent [Dortania's OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide), as well as all its linked resources.

This EFI folder is based on [tylernguyen's archived repository](https://github.com/tylernguyen/razer15-hackintosh). The SSDTs required to reliably disable the dGPU even after standby/sleep were borrowed from [doubleyoustew](https://github.com/doubleyoustew/Razer-Blade-15/tree/master/Src/Hotpatches/dGPU) and the framebuffer patches needed to enable the 240Hz refresh rate were discovered by [reddit user sublime4116](https://www.reddit.com/r/hackintosh/comments/vz2lfq/comment/j223m0u/). 

## Recommendations
I recommend completely erasing the device's SSD by creating a new GPT partition table before attempting to install macOS, as it makes the installation process much easier. You may use any Linux live ISO with a partitioning tool such as `GParted` or `KPartition` to erase the SSD.

Furthermore, this EFI will only work with the modified firmware found in the [UEFI Firmware folder](https://github.com/jlempen/Razer-Blade-15-Advanced-2019-RZ09-0301x-OpenCore/tree/main/UEFI%20Firmware). Instructions on how to flash the modified firmware may be found [in this readme](https://github.com/jlempen/Razer-Blade-15-Advanced-2019-RZ09-0301x-OpenCore/blob/main/UEFI%20Firmware/flashing_firmware.md). macOS will only boot successfully after flashing the modified firmware and changing the required settings as described in [UEFI BIOS Configuration](https://github.com/jlempen/Razer-Blade-15-Advanced-2019-RZ09-0301x-OpenCore/tree/main#uefi-bios-configuration).

Please be aware that all `PlatformInfo` and `SMBIOS` information was removed from the OpenCore `config.plist` files. Users will therefore need to generate their own `PlatformInfo` with [CorpNewt's GenSMBIOS tool](https://github.com/corpnewt/GenSMBIOS) before attempting to boot a Razer Blade 15 Advanced (2019) RZ09-0301x with this repository's EFI folder.

`ForbiddenItlwm-Ventura.kext`, `ForbiddenItlwm-Sonoma.kext`, `ForbiddenItlwm-Sequoia.kext` and `ForbiddenItlwm-Tahoe.kext` from the [retropineaple repo](https://github.com/retropineaple/ForbiddenItlwm) are drivers required to enable the Wifi chip. This EFI will dynamically load the appropriate kext for macOS Ventura, Sonoma, Sequoia or Tahoe depending on the running kernel. No need to manually replace the kext file when updating your version of macOS. 

the `Itlwm.kext` driver and its companion app [HeliPort](https://github.com/OpenIntelWireless/HeliPort/releases) are included but disabled in this EFI for those who prefer to connect to their Wifi network this way. You'll find the latest stable `HeliPort.dmg` in the [Tools folder](https://github.com/jlempen/Razer-Blade-15-Advanced-2019-RZ09-0301x-OpenCore/blob/main/Tools/HeliPort.dmg) of this repo.

The macOS installer USB sticks created on Linux or Windows are __online__ installers which require a working Internet connection. To install macOS Sequoia or Tahoe with an online installer, you'll need to disable the `AirportItlwm.kext` Intel Wifi driver and use the `itlwm.kext` Intel Wifi driver instead. To do so, [follow the instructions here](https://github.com/jlempen/Razer-Blade-15-Advanced-2019-RZ09-0301x-OpenCore/tree/main#enabling-the-intel-wireless-card-in-the-macos-sequoia-and-tahoe-installer). You could also use an USB to Ethernet adapter to connect to your router with a good old Ethernet cable.

This repository uses the unofficial [OpenCore_NO_ACPI_Build fork of OpenCore by btwise](https://gitee.com/btwise/OpenCore_NO_ACPI), wich is not endorsed by Acidanthera (the dev team behind OpenCore). The main (and only) difference between this fork and the official OpenCore version is that it allows to prevent ACPI injection (e.g. patches, tables, boot parameters) into other OSes besides macOS.

Windows and Linux should be detected automagically by the OpenCore boot loader even when installed after macOS.

<details>
  <summary>Computer Specifications</summary>
	
## Computer Specifications
| Device           | Hardware                           |
| ---------------- | ---------------------------------- |
| CPU              | Intel Core i7-9750H 6-Core (2.6 - 4.5 GHz, Coffee Lake Refresh) |
| Chipset          | Mobile Intel HM370 |
| iGPU             | Intel UHD Graphics 630 |
| dGPU             | NVIDIA GeForce RTX 2070 Max-Q with 8 GB of GDDR6 VRAM (disabled) |
| RAM              | Up to 64 GB dual-channel DDR4 2667 MHz (replaceable) |
| Audio            | Realtek ALC 298 |
| Wifi + Bluetooth | Intel Wireless AX200 and Bluetooth 5 (replaceable) |
| Storage          | Up to 2 TB SSD M.2 2280 NVMe PCIe 3.0 x4 |
| 1 x USB Type-C   | Does not support Power Delivery |
| 3 x USB-A 3.0    | USB 3.2 Gen 2 |
| Camera           | 1 MPix 720p HD camera |
| Keyboard / Trackpad | Per key RGB keyboard and precision glass touchpad |
| Display          | 240 Hz, 15.6 Inch Full HD, 1920 x 1080 matte screen |
</details>

<details>
  <summary>What works</summary>

## What works
- [x] CPU power management (`SSDT-PLUG-_SB.PR00.aml`)
- [x] CPU SpeedStep (`CPUFriend.kext`, `CPUFriendDataProvider.kext`)
- [x] iGPU with full acceleration (`WhateverGreen.kext` with patches)
- [x] SSD drive (`NVMeFix.kext`)
- [x] Sleep/hibernate and wake (`SSDT-PTSWAK.aml`, `SSDT-DDGPU.aml`, `SSDT-RTEC.aml`, `HibernationFixup.kext`)
- [x] USB-C port with hotplug (`SSDT-EC-USBX-LAPTOP.aml`, `USBMap.kext`)
- [x] USB 3.0 ports with hotplug (`SSDT-EC-USBX-LAPTOP.aml`, `USBMap.kext`)
- [x] WLAN (`ForbiddenItlwm-Ventura.kext`, `ForbiddenItlwm-Sonoma.kext`, `ForbiddenItlwm-Sequoia.kext`, `ForbiddenItlwm-Tahoe.kext`)
- [x] Bluetooth (`IntelBTUnified.kext`)
- [x] Camera
- [x] Internal speakers, microphone and Combojack (`AppleALC.kext`, `alcid=3`, `SSDT-ALC298.aml`, `SSDT-ALC298a.aml`)
- [x] Keyboard with working brightness, volume and mute keys (internal USB header)
- [x] Configurable RGB color effects for the keyboard
- [x] Trackpad with native multi-touch gestures (`SSDT-I2CxConf.aml`, `SSDT-OCGPI0-GPHD.aml`, `SSDT-OCI2C-TPXX-RAZER15.aml`, `SSDT-XOSI.aml`, `VoodooI2C.kext`, `VoodooI2CHID.kext`)
- [x] Battery percentage and cycle count (`SSDT-BATT-razer15-late2019.aml`, `VirtualSMC.kext`, `SMCBatteryManager.kext`)
</details>

<details>
  <summary>What needs some more work</summary>
	
## What needs some more work
- [ ] Thunderbolt support and hotplug
</details>

<details>
  <summary>What will probably never work</summary>
	
## What will probably never work
- [ ] NVIDIA GeForce RTX 2070 Max-Q dGPU (disabled with an SSDT)
- [ ] HDMI and Mini DisplayPort outputs (hardwired to the NVIDIA dGPU)
- [ ] External Display output via USB-C (hardwired to the NVIDIA dGPU)
- [ ] Windows Hello IR camera
</details>

<details>
  <summary>Modified UEFI Firmware</summary>
	
## Modified UEFI Firmware
In order to take advantage of better CPU power management and graphics acceleration, there are a few settings that need to be unlocked and configured in the UEFI BIOS. The most convenient way to achieve this is to flash the modded firmware found in the [UEFI Firmware folder](https://github.com/jlempen/Razer-Blade-15-Advanced-2019-RZ09-0301x-OpenCore/tree/main/UEFI%20Firmware) and change the required settings in the UEFI BIOS as described below. Instructions on how to flash the modded firmware may be found [in this readme](https://github.com/jlempen/Razer-Blade-15-Advanced-2019-RZ09-0301x-OpenCore/blob/main/UEFI%20Firmware/flashing_firmware.md).

If you prefer modifying your own firmware, you may find very thorough instructions in [stonevil's excellent Razer Blade 15 Advanced early 2019 repository](https://github.com/stonevil/Razer_Blade_Advanced_early_2019_Hackintosh/#bios-unlock).
</details>

<details>
  <summary>UEFI BIOS Configuration</summary>
	
## UEFI BIOS Configuration
* Reboot computer
* Repeatedly press the ``F1`` or ``DEL`` key to enter the UEFI BIOS configuration menu
* In the UEFI BIOS navigate to the menu
	* ``Advanced``
		* ``Power & Performance``
			* ``CPU - Power Management Control``
				* ``CPU Lock Configuration``
					* Disable ``CFG Lock``
					* Disable ``Overclocking Lock``
	* ``Advanced``
		* ``Overclocking Performance Menu``
			* Disable ``XTU Interface``
	* ``Advanced``
		* ``Thunderbolt(TM) Configuration``
			* Switch ``Security Level`` to ``No Security``
	* ``Chipset``
		* ``System Agent (SA) Configuration``
			* ``Graphics Configuration``
				* Set ``DVMT Pre-Allocated`` to ``64``
				* Set ``DVMT Total Gfx Mem`` to ``MAX``
	* ``Chipset``
		* ``System Agent (SA) Configuration``
			* Disable ``VT-d``
	* ``Chipset``
		* ``SATA And RST Configuration``
			* Check ``SATA Mode Selection`` set to ``AHCI``
	* ``Security``
		* Set ``Secure Boot`` to ``Disabled``
	* ``Boot``
		* Set ``Fast Boot`` to ``Disabled``
		* ``CSM Configuration``
			* Set ``CSM Support`` to ``Disabled``
	* ``Save and Exit``
		* Hit ``Save Changes``
		* Hit ``Save Changes and Reset``
</details>

<details>
  <summary>Enabling native HiDPI display settings in macOS</summary>
	
## Enabling native HiDPI display settings in macOS
To enable native HiDPI settings in the Display Preferences of macOS, download and run [the one-key-hidpi script](https://github.com/xzhih/one-key-hidpi) and select the option `(1) 1920x1080 Display`.

You may also download and install [BetterDisplay](https://github.com/waydabber/BetterDisplay) to change and manage the display resolutions on the Razer Blade.
</details>

<details>
  <summary>Fixing broken Bluetooth on Wake from Sleep and Hibernation</summary>
  
## Fixing broken Bluetooth on Wake from Sleep and Hibernation
After the device wakes up from Sleep or Hibernation, Bluetooth may be broken / unable to connect.

A very simple fix for this issue is to [download and install Bluesnooze](https://github.com/mre/bluesnooze). Launch the app, enable `Launch at login` and you're done!
</details>

<details>
  <summary>Enabling the Intel Wireless Card in the macOS Sequoia and Tahoe installer</summary>
  
## Enabling the Intel Wireless Card in the macOS Sequoia and Tahoe installer
To have working Wifi in the installer for macOS Sequoia or Tahoe, you'll need to disable the `AirportItlwm.kext` driver and use the `itlwm.kext` driver instead.

Open the `Kernel -> Add` tab in your `config.plist` file.

Disable the following kexts:

```
ForbiddenItlwm-Tahoe.kext
ForbiddenItlwm-Sequoia.kext
```

Then enable the following kext:

```
itlwm.kext
```

Then head over to the `Kernel -> Block` tab and disable the following line:
```
com.apple.iokit.IOSkywalkFamily
```

Save and close the `config.plist` file.

Then open the `info.plist` file inside the `itlwm.kext` and add the name and password for your Wifi network in the `ssid` and `password` fields. Save and close the file and reboot into the macOS installer. Your installer should automagically connect to your Wifi network now.

<img width="930" height="771" alt="Image" src="https://github.com/user-attachments/assets/094a62e7-bb90-4d8b-a92e-57f7c4a4f682" />

Once macOS Sequoia or Tahoe is up and running, you may switch back to the `ForbiddenItlwm.kext` driver by reverting the changes you made above.
</details>

<details>
  <summary>Fixing FileVault when upgrading to macOS Tahoe</summary>
	
## Fixing FileVault when upgrading to macOS Tahoe
If `FileVault` disk encryption is enabled during the upgrade or install of macOS Tahoe, the `FileVault` login window will reject your password and the encrypted disk will remain locked after the first reboot. This is due to Tahoe's APFS filesystem driver not supporting the software `FileVault` disk encryption created with previous versions of macOS.

There are two solutions to this rather annoying issue:

### Enabling the older APFS driver from macOS Sequoia
Open the `UEFI -> Drivers` tab in your `config.plist` file and enable the `apfs_aligned.efi` driver.

Then head over to the `UEFI -> APFS` tab and disable the `EnableJumpstart` option.

Save and close the `config.plist` file and restart your computer. The `FileVault` login window should now accept your password and unlock the disk.

### Turning off FileVault in the macOS Recovery Console
Follow the nice instructions [on Jac Timms' website](https://www.ichi.co.uk/blog/removing-file-vault-from-internet-recovery-console).
</details>

<details>
  <summary>Fixing the Caps Lock LED</summary>
	
## Fixing the Caps Lock LED
The Caps Lock LED doesn't work out of the box. To fix it, download and install [Karabiner-Elements](https://karabiner-elements.pqrs.org). Then open the app's Settings and head over to the `Devices` tab and look for your keyboard. Enable the `Manipulate caps lock LED` option and you're done. Make sure Karabiner-Elements starts on system startup.
</details>

<details>
  <summary>Configuring the RGB color effects of the keyboard</summary>
	
## Configuring the RGB color effects of the keyboard
The RGB color effects of the keyboard may be managed and configured conveniently with the excellent [Razer macOS](https://github.com/stickoking/razer-macos) utility.
</details>

<details>
  <summary>Undervolting to reduce heat and improve performance</summary>
	
## Undervolting to reduce heat and improve performance
There are two undervolting tools available for macOS:
* [Volta](https://volta.garymathews.com)
* [VoltageShift](https://github.com/sicreative/VoltageShift)

The `VoltageShift.kext` is already included and enabled in this repository's `Kexts` folder. To be able to launch the `voltageshift` command line tool from anywhere, copy the [voltageshift executable](https://github.com/jlempen/Razer-Blade-15-Advanced-2019-RZ09-0301x-OpenCore/blob/main/Tools/VoltageShift/voltageshift) from the [Tools folder](https://github.com/jlempen/Razer-Blade-15-Advanced-2019-RZ09-0301x-OpenCore/tree/main/Tools) to your `/usr/local/bin` folder by entering `sudo cp voltageshift /usr/local/bin/` in the macOS terminal after navigating to the folder where you downloaded the `voltageshift` executable file.

Please refer to the instructions found in the [VoltageShift repository](https://github.com/sicreative/VoltageShift), as well as to the excellent howto found in [zearp's repository](https://github.com/zearp/Nucintosh#undervolting).

After running `voltageshift info`, it appears that Razer undervolted the Razer Blade 15 Advanced 2019 RZ09-0301x CPU and CPU cache by -102mV right from the factory! But perhaps it is possible to undervolt the machine even more. Every computer is different in this regard.

### Undervolting in the UEFI BIOS
While undervolting in macOS with `VoltageShift` works well, it is also possible to undervolt the Razer Blade directly in the UEFI BIOS. Undervolting in this way will permanently enable the voltage offsets to the computer itself and affect every operating system running on the computer.

The instructions below were borrowed from [stonevil's repository](https://github.com/stonevil/Razer_Blade_Advanced_early_2019_Hackintosh/#undervolting).

Our modified AMI BIOS provides a lot of different tools for undervolting and overclocking. The most interesting and easy to use are:
* ``Processor``
	* ``Core Voltage Offset``
* ``GT``
	* ``GT Voltage Offset``
	* ``GTU Voltage Offset``
* ``Uncore``
	* ``Uncore Voltage Offset``

`Processor` is obviously the CPU, `GT` and `GTU` represent the internal graphics card and `Uncore` is the CPU cache.

To apply an undervolting configuration:
* Reboot the computer
* Repeatedly press the ``F1`` or ``DEL`` key to enter the UEFI BIOS setup
* In the UEFI BIOS setup, navigate to the menu
	* ``Advanced``
		* ``Processor``
			* Set ``Core Voltage Offset`` to 100
			* Set ``Offset Prefix`` to ``-`` (!)
		* ``GT``
			* Set ``GT Voltage Offset`` to 100
			* Set ``Offset Prefix`` to ``-`` (!)
			* Set ``GTU Voltage Offset`` to 100
			* Set ``Offset Prefix`` to ``-`` (!)
		* ``Uncore``
			* Set ``Uncore Voltage Offset`` to 60
			* Set ``Offset Prefix`` to ``-`` (!)
		* ``Memory``
			* Set ``Memory Profile`` to the best profile for the installed memory. Usually it is something like ``XMP profile 1``
	* ``Save and Exit``
		* Hit ``Save Changes``
		* Hit ``Save Changes and Reset``
 
I would advise to test the values first in macOS with the `VoltageShift` tool and only set them in the UEFI BIOS when you found stable values.

* Boot into macOS or Windows
* Download and install the [Prime95](https://www.mersenne.org/download/) application
* Run ``Torture Test...`` from the ``Options`` menu for at least one hour
* If the system works reliably, repeat all the steps and incrementally increase the offsets by -5. It is recommended to use the same offsets for ``Processor`` and ``GT/GTU``. Repeat the ``Torture Test...``. If the system becomes unstable, freezes or reboots, revert back to the previous stable configuration.

| Setting | Start offset | Recommended step | My stable offset |
| ---: | ---: | ---: | ---: |
| ``Processor Core Voltage Offset`` | -100 mV | -5 mV | -140 mV |
| ``GT Core Voltage Offset`` | -100 mV | -5 mV | -140 mV |
| ``GTU Core Voltage Offset`` | -100 mV | -5 mV | -140 mV |
| ``Uncore Voltage Offset`` | -60 mV | -5 mV | -120 mV |

CPU limitations can be very different from one machine to another, so do not use my configuration blindly.
</details>

<details>
  <summary>Fixing broken Apple Messages and FaceTime on macOS Sonoma</summary>
	
## Fixing broken Apple Messages and FaceTime on macOS Sonoma
To fix issues with Apple Messages and FaceTime related to the [Intel Wireless driver](https://github.com/OpenIntelWireless/itlwm) on macOS Sonoma, disable all `AirportItlwm-***.kext` entries under `Kernel -> Add` in your `config.plist` file and use the [itlwm_v2.3.0_stable.kext.zip](https://github.com/OpenIntelWireless/itlwm/releases/download/v2.3.0/itlwm_v2.3.0_stable.kext.zip) and its companion app [HeliPort](https://github.com/OpenIntelWireless/HeliPort/releases/download/v1.5.0/HeliPort.dmg) instead.

The latest version 2.3.0 of `itlwm.kext` is already included in the Kext folder and `config.plist` file.
</details>

<details>
  <summary>Related repositories</summary>
	
## Related repositories
* https://github.com/tylernguyen/razer15-hackintosh
* https://github.com/stonevil/Razer_Blade_Advanced_early_2019_Hackintosh
* https://github.com/doubleyoustew/Razer-Blade-15
* https://github.com/wu-hongjun/Hackintosh-Razer-Blade-RZ09-0301
</details>
