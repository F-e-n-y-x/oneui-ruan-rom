<div align="center">

<a href="https://github.com/F-e-n-y-x/oneui9-ruan-rom"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/F-e-n-y-x/oneui9-ruan-rom/main/assets/header-dark.png"><img src="https://raw.githubusercontent.com/F-e-n-y-x/oneui9-ruan-rom/main/assets/header-light.png" alt="One UI 9 for the Redmi Pad Pro 5G and POCO Pad 5G" width="100%"></picture></a>

<h1>One UI 9 is out</h1>

<h3><a href="https://github.com/F-e-n-y-x/oneui9-ruan-rom">Go to the One UI 9 page and download</a></h3>

</div>

> [!CAUTION]
> **This One UI 8.5 repository is archived.** It gets no new versions, fixes or replies. Ask for help in the [One UI 9 repository](https://github.com/F-e-n-y-x/oneui9-ruan-rom/issues).
>
> Moving to One UI 9 **erases the tablet**, so back up first. Staying on 8.5 is fine: the download and the existing fixes in **Settings > Ruan Fixes** still work.

<br>

---

<p align="center"><b>Old version below: One UI 8.5</b></p>

---

<br>

<img src="assets/banner.png" alt="One UI 8.5 on the Redmi Pad Pro 5G: home screen and quick panel. Ready for daily use, fixes arrive in Settings." width="100%">

# One UI 8.5 for the Redmi Pad Pro 5G

Samsung's One UI 8.5 (Android 16) from the Galaxy Tab S9 5G, running on the Redmi Pad Pro 5G and POCO Pad 5G. SIM, 5G and calls
work, the tablet joins your other Galaxy devices, and it comes rooted.

**[Download the ROM (5.5 GB zip)](https://sourceforge.net/projects/oneui-port-redmi-pad-pro-5g/files/OneUI8.5-ruan-v2.5-b40-20261110.zip/download)** or [from Google Drive](https://drive.google.com/file/d/1In1mrA5ulLOvWY5sVm2D4oRMM21Q1NBv/view?usp=sharing),
or [install it with the script](#install). Current version: **v2.5-b40**, 10 November 2026, the final full build.

## Before you start

| Check | What to know |
|---|---|
| **Right tablet?** | Only the **5G** model, codename `ruan`. The Wi-Fi model (`dizi`) is not supported, and the installer stops if it finds one. |
| **Bootloader** | Must be unlocked already. Never lock it again while this ROM is installed: the tablet may not start. |
| **Your data** | The first install erases everything. Updates keep it. |
| **Banking apps** | May refuse to run. The tablet is rooted and unlocked, and face unlock does not count as secure. |
| **Cameras** | Work in other camera apps. Samsung's own Camera app is not included. |

## What works

| | Works | Does not |
|---|---|---|
| **Phone** | Dual SIM, 4G and 5G data, SMS, calls over VoLTE and Wi-Fi | Contacts saved on the SIM card. There is no earpiece, so calls use the speaker |
| **Wireless** | Wi-Fi, 2.4 and 5 GHz hotspot, Bluetooth audio (AAC, LDAC, aptX) with the headset's battery in the status bar | |
| **Screen and sound** | 120 Hz while you touch and 60 Hz at rest, speakers, microphone, Dolby Atmos app, double tap to wake | One UI's own Dolby switch does nothing; use the Dolby Atmos app |
| **Charging** | 33 W with Xiaomi's PPS charger, fast charging with other USB PD chargers | |
| **With other Galaxy devices** | Samsung account, Quick Share, Storage share, Second screen, Samsung Flow (add-on) | Protected video on Second screen stays black |
| **Samsung features** | Classic and Modern DeX, Good Lock, Theme Center, Routines, Edge panels | Bixby, Samsung Pass, Secure Folder, Knox, S Pen: they need Samsung hardware |
| **Unlocking** | PIN, pattern, face unlock with the front camera | Face unlock is the weak kind: fine for the lock screen, not for payments |
| **Extras** | Root with Magisk 31.1, USB debugging from the first start, Android Auto over USB (add-on) | Hands-free "Hey Google" is off while the Android Auto add-on is installed; the mic button works |

## Screenshots

<table>
<tr>
<td width="33%"><img src="assets/ui/home.jpg" alt="Home screen"></td>
<td width="33%"><img src="assets/ui/quick-panel.jpg" alt="Quick panel"></td>
<td width="33%"><img src="assets/ui/settings.jpg" alt="Settings with Wi-Fi Calling on"></td>
</tr>
<tr>
<td>Home screen</td>
<td>Quick panel</td>
<td>Settings, with Wi-Fi Calling on</td>
</tr>
</table>

<img src="assets/ui/second-screen-dex.jpg" alt="A Galaxy S25 Ultra's DeX desktop shown on the tablet" width="100%">

*Second screen: a Galaxy S25 Ultra's DeX desktop, sent to the tablet without a cable.*

<details>
<summary>More screenshots: Classic DeX, sound, Dolby, About tablet</summary>
<br>
<table>
<tr>
<td width="50%"><img src="assets/ui/classic-dex.jpg" alt="Classic DeX on the tablet"></td>
<td width="50%"><img src="assets/ui/quick-panel-dex.jpg" alt="Quick panel with Modern DeX and Classic DeX tiles"></td>
</tr>
<tr>
<td>Classic DeX on the tablet's own screen</td>
<td>Both DeX modes in the quick panel</td>
</tr>
</table>
<table>
<tr>
<td width="33%"><img src="assets/ui/sound.jpg" alt="Sound settings"></td>
<td width="33%"><img src="assets/ui/dolby.jpg" alt="Dolby Atmos app"></td>
<td width="33%"><img src="assets/ui/about.jpg" alt="About tablet, shown as a Galaxy Tab S9 5G"></td>
</tr>
<tr>
<td>Sound</td>
<td>Dolby Atmos app</td>
<td>The tablet reports itself as a Tab S9 5G</td>
</tr>
</table>

Phone number, IMEI and serial number are blurred.
</details>

## Install

You need a PC, a USB-C data cable, more than 50% battery and about 13 GB of free disk space.

- **Windows:** the Xiaomi or Google USB driver, and [7-Zip](https://www.7-zip.org).
- **Linux or macOS:** `fastboot` from Android platform-tools, and `7z` (package `p7zip` or `7zip`; Homebrew: `sevenzip`).

> [!WARNING]
> This erases the tablet. Copy off anything you want to keep first.

1. **Get the installer.** Clone this repository, or choose **Code > Download ZIP** and unzip it.
   ```sh
   git clone https://github.com/F-e-n-y-x/oneui-ruan-rom
   ```
2. **Start fastboot.** Turn the tablet off, then hold **Volume Down + Power** until it shows **FASTBOOT**. Plug it into the PC.
3. **Run the installer:** `install.bat` on Windows, `./install.sh` on Linux or macOS. It downloads the ROM (about 5 GB), checks it and
   asks you to type `YES`. If the download stops, run it again and it continues.
4. **Leave it plugged in.** Flashing takes about 6 minutes. One step can sit without any progress for up to 15 minutes; that is normal.
5. **Wait for the first start,** up to 10 minutes. Set the tablet up, then **restart it once**. Root works after that restart.

<details>
<summary>Install from a single downloaded file instead, without Git</summary>
<br>

Download the zip from [SourceForge](https://sourceforge.net/projects/oneui-port-redmi-pad-pro-5g/files/OneUI8.5-ruan-v2.5-b40-20261110.zip/download)
or the [Google Drive mirror](https://drive.google.com/file/d/1In1mrA5ulLOvWY5sVm2D4oRMM21Q1NBv/view?usp=sharing), extract it, and run
`install.bat` or `./install.sh` from the extracted folder. Steps 2, 4 and 5 stay the same.

SHA-256 of the zip: `d04101de3848242317f9c7ef0c0c48c85cb535ec7ddbc1cfe9a14f6b35b3761c`

The same ROM is also on the [releases page](https://github.com/F-e-n-y-x/oneui-ruan-rom/releases/latest) in `.7z.001`, `.002` … parts.
Download all of them into one folder and open the `.001` file with 7-Zip.
</details>

## Update

**Already on b40?** You don't need a PC any more. Open **Settings > Ruan Fixes** to install the existing fixes.

**On an older build?** Run `git pull`, or download this repository again. Start fastboot as above and run `update.bat` or `./update.sh`.
Your data stays.

> [!NOTE]
> Builds before b40 gave you only 30 GB of storage, and an update keeps that size. To use the whole disk (about 103 GB free on the
> 128 GB model), back up and run `install` once.

## Ruan Fixes

Ruan Fixes is a page in Settings that installs small fixes without a PC. Each pack is signed and tested on a real tablet first.

**Fixes** install together, followed by one restart:
- **Quick Share** finds nearby Galaxy devices and sends to them.
- **Fast charging indicator** shows "Fast" or "Super fast charging", and the charging bolt no longer disappears.
- **Ruan Fixes** updates itself.

**Add-ons** are optional, and you can remove each one again:
- **Android Auto** gets the USB access it needs for your car. Install Android Auto from the Play Store too.
- **Samsung Flow** opens on this rooted tablet. Root is hidden from Samsung Flow only.
- **Wireless ADB** keeps `adb` available on port 5555 after restarts. It is meant for a home network you trust.

## If something goes wrong

| You see | Do this |
|---|---|
| `Missmatching image and device` | This is not a `ruan` tablet. The ROM will not run on it. |
| `waiting for any device` | Install the USB driver (Windows), then try another cable or port. `fastboot devices` should list the tablet. |
| 7-Zip reports a CRC or data error | One part did not download fully. Download that part again. |
| The 33 W charger only gives 18 W | Unplug it and plug it in again while the tablet is on. |
| The boot logo stays for more than 15 minutes | Run `install` again. This erases the tablet. |
| You want HyperOS back | Flash the stock HyperOS fastboot ROM with its `flash_all` script. Leave the bootloader unlocked. |

Still stuck? [Open an issue in the One UI 9 repository](https://github.com/F-e-n-y-x/oneui9-ruan-rom/issues), say that you use One UI 8.5, and write down your build number and what you did just before.

## What is inside

| Part | Version |
|---|---|
| System | Galaxy Tab S9 5G (SM-X716B), One UI 8.5, `X716BXXS6EZI2` |
| Hardware support (vendor) | Stock HyperOS OS3.0.305.0 for India, unmodified |
| Kernel | Caramel 5.10 with Magisk 31.1 |
| SELinux | Enforcing |

The installer writes the stock HyperOS firmware, the One UI system, the kernel, and a `vbmeta` with verification turned off.

<details>
<summary>Source code and licences of the open-source parts</summary>
<br>

| Part | Licence | Source |
|---|---|---|
| Caramel 5.10 kernel | GPL-2.0 | [noble6/kernel_xiaomi_ruan_caramel](https://github.com/noble6/kernel_xiaomi_ruan_caramel) |
| `md4.ko`, `cifs.ko` (Storage share) | GPL-2.0 | Android Common Kernel android12-5.10 at [`e1a4a0f26`](https://android.googlesource.com/kernel/common/+/e1a4a0f26), `gki_defconfig`, `CONFIG_CIFS=m`, `CONFIG_CRYPTO_MD4=m` |
| `ksmbd.ko` (Storage share server) | GPL-2.0 | [namjaejeon/ksmbd at `bbe4cb2`](https://github.com/namjaejeon/ksmbd/tree/bbe4cb2), built against the tree above |
| Magisk 31.1 | GPL-3.0 | [topjohnwu/Magisk v31.1](https://github.com/topjohnwu/Magisk/tree/v31.1) |

The install and update scripts in this repository are under the [MIT licence](LICENSE).
</details>

## Other systems on this tablet

[iPadOS](https://github.com/F-e-n-y-x/UniXNU-Redmi-Pad-Pro-5G/tree/ipados),
[macOS](https://github.com/F-e-n-y-x/UniXNU-Redmi-Pad-Pro-5G/tree/macos) and
[Windows 11](https://github.com/F-e-n-y-x/WoA-Redmi-Pad-Pro-5G) also start on the Redmi Pad Pro 5G. Those are experiments; this ROM is the
one for everyday use.

## Disclaimer

An unofficial community project, not connected to Samsung or Xiaomi. Flashing can void your warranty and can brick the tablet; you do it
at your own risk. Samsung and Xiaomi software remains the property of its owners.
