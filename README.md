# Huawei MediaPad T5 — Intel macOS installation guide

**English** | [Deutsch](README.de.md)

**Confirmed working on one AGS2-L09:** permanent bootloader unlock, TWRP, LineageOS 18.1 (Android 11), Google Play Store and SD card setup. No Windows, Linux VM or Homebrew was used. The owner reported noticeably smoother performance.

## 1. Tested environment and warnings

- Huawei MediaPad T5 AGS2-L09 (Agassi), Kirin 659, stock EMUI 8.0.0.
- Intel Mac, Darwin 24.6.0, Python 3.15 virtual environment, Apple Command Line Tools.
- Android SDK platform-tools, PotatoNV cross-platform implementation, Huawei USB Update Tool.
- This is an unofficial, single-device success report, not a universal compatibility guarantee. Unlocking and formatting erase data. Back up your files. An incorrect loader, recovery or partition can render the device unusable.
- The ROM and Google Apps used here are from 2022 and are not current security releases. Do not assume banking apps, LTE, cameras, DRM or every hardware feature work; those were not systematically tested.

## 2. Tools and references

- [PotatoNV upstream](https://github.com/kitsuned/PotatoNV)
- [Huawei USB Update Tool](https://github.com/Dlltec/huawei-usbupdate-tool)
- [libusb 1.0.30](https://github.com/libusb/libusb/releases/tag/v1.0.30)
- [Android SDK platform-tools](https://developer.android.com/tools/releases/platform-tools)
- [MediaPad T5 ROM installation reference](https://ministryofsolutions.com/huawei-mediapad-t5-lineage-18-android-11-ags2-w09-l09/)
- [LineageOS 18.1 Prague image download](https://sourceforge.net/projects/darkjoker360-developements/files/Huawei/P8%20Lite%202017/Android-11/LineageOS/lineage-18.1-20220523-UNOFFICIAL-prague.img.xz/download)

The exact cross-platform PotatoNV fork URL and revision were not recorded. The local checkout was named `PotatoNV-crossplatform` and contained the `usrlock` Python module with a `--skip-bootloader` option. The original upstream Windows application is not a substitute for that Python module. Obtain the appropriate cross-platform implementation and follow its dependency instructions before attempting this workflow. The following commands document the working environment, not a fully reproducible clean installation.

## 3. macOS USB transport

The Huawei USB boot device appeared as `12d1:3609` (HISILICON USB SER), but macOS did not create a serial device. Direct USB through libusb worked.

Build libusb locally:

```sh
cd ~/Downloads
curl -fLO https://github.com/libusb/libusb/releases/download/v1.0.30/libusb-1.0.30.tar.bz2
tar -xjf libusb-1.0.30.tar.bz2
cd libusb-1.0.30
./configure --prefix="$HOME/.local"
make && make install
```

Build the USB tool:

```sh
cd ~/Downloads
git clone https://github.com/Dlltec/huawei-usbupdate-tool.git
cd huawei-usbupdate-tool
make CXXFLAGS="-std=c++17 -Wall -Wextra -O2 -DB921600=921600 -I$HOME/.local/include -I$HOME/.local/include/libusb-1.0" LDFLAGS="-L$HOME/.local/lib -lusb-1.0 -lz"
./huawei_dload --test
```

All protocol self-tests passed. The include paths resolved the missing libusb.h error, the macro resolved the missing B921600 definition, and -lz resolved the zlib linker errors.

## 4. Bootloader unlock

The hardware USB download mode was entered using the device's testpoint. The exact physical contact and battery connection sequence were not reliably recorded; consult the upstream model-specific instructions rather than guessing or shorting random contacts.

The direct USB version check returned `U` (0x55). The USB tool successfully transferred the two original PotatoNV `hisi65x_a` loader images. The first Fastboot session reported unlocked, but that was temporary: after restarting the stock bootloader still reported locked.

The cross-platform PotatoNV second stage initially failed in `fastbootpy` at `detach_kernel_driver` with USBError 13 (permission denied). Running the Python application with administrator privileges and the locally installed libusb resolved the permission error. The application reported successful writes to USRKEY and WVLOCK and `Bootloader code updated`. The normal bootloader subsequently accepted the newly configured 16-digit code and performed a factory reset.

After the reset, the device was switched off and connected to USB while holding Volume Down. A fresh Fastboot session confirmed permanent unlocking:

```sh
cd ~/Downloads/platform-tools
./fastboot devices
./fastboot oem get-bootinfo
```

Expected output: `(bootloader) unlocked`.

For the actual loader and unlock procedure, follow the upstream PotatoNV documentation and the corresponding cross-platform implementation. Personal unlock code and device identifiers are intentionally omitted.

## 5. Prepare Android 11

Files used:
- `lineage-18.1-20220523-UNOFFICIAL-prague.img.xz`
- `TWRP_3.4.0-0-warsaw_DarkJoker360_20200611.img`
- `Huawei-Decrypt-Emui_8.zip`
- `open_gapps-arm64-11.0-pico-20220215.zip`

The recovery and ZIP files came from the MediaPad T5 installation reference linked above. No third-party binaries are redistributed here.

If xz is unavailable on macOS, use Python with lzma support:

```sh
cd ~/Downloads
python3 -c "import lzma, shutil; f='lineage-18.1-20220523-UNOFFICIAL-prague.img'; shutil.copyfileobj(lzma.open(f+'.xz','rb'),open(f,'wb'))"
ls -lh lineage*.img
```

The extracted image was 2,418,761,728 bytes.

## 6. Install TWRP

With the permanently unlocked device in normal Fastboot mode:

```sh
cd ~/Downloads/platform-tools
./fastboot devices
sudo ./fastboot -S 0 flash recovery_ramdisk "$HOME/Downloads/Mediapad-T5-Lineage-Tools/TWRP_3.4.0-0-warsaw_DarkJoker360_20200611.img"
```

Both Sending and Writing returned OKAY. Ordinary Fastboot commands sometimes hung on this old Huawei device; the command above worked. Warnings about fetching super and an AVB footer did not prevent successful writing in this specific test.

To enter recovery, hold Volume Up during a reboot and disconnect USB as the screen goes black. If the stock system still boots, enabling USB debugging and running `./adb reboot recovery` was another successful way to enter TWRP. If EMUI recovery appears instead, do not assume TWRP is running. Reflashing recovery followed immediately by the Volume Up reboot sequence also worked later in the test.

## 7. Decryption package and partition preparation

In TWRP, Advanced > ADB Sideload worked even when normal ADB showed unauthorized. Start sideload on the tablet first.

```sh
./adb devices
./adb sideload "$HOME/Downloads/Mediapad-T5-Lineage-Tools/Huawei-Decrypt-Emui_8.zip"
```

The device must appear as sideload. The host reported Total xfer: 2.00x. Always check the recovery's installation result as well.

The initial installation used Advanced Wipe of Dalvik/ART Cache, Cache, Data, Internal Storage and System, following the model-specific guide. **Do not wipe Vendor or MicroSD.** This destroys the old OS and user data, so verify all required files are available on the Mac before proceeding.

Use TWRP > Reboot > Bootloader, and verify that Fastboot detects the device before flashing.

## 8. Flash LineageOS

```sh
cd ~/Downloads/platform-tools
./fastboot devices
sudo ./fastboot -S 0 flash system "$HOME/Downloads/lineage-18.1-20220523-UNOFFICIAL-prague.img"
```

In our test the tool split the image into six sparse transfers. All six Sending and Writing operations returned OKAY, with total time approximately 94 seconds. The initial super/AVB and sparse header warnings did not prevent successful transfers in this instance. Do not ignore actual FAILED writing results.

### Critical bootloop fix

The first boot failed and returned to EMUI recovery. After returning to TWRP, selecting **Wipe > Format Data**, typing `yes`, and rebooting resolved the issue. This is different from Advanced Wipe. Formatting destroys user data and can affect adopted SD storage. Do not wipe System or Vendor again.

If TWRP asks to install its own app, choose **Do Not Install**.

## 9. Google Play Store

Open GApps ARM64 Android 11 Pico worked. Google Apps should normally be installed before the first system boot; in this test they were added later with a TWRP factory reset before sideloading. Back up data first, especially adopted storage. In TWRP, enter Advanced > ADB Sideload again:

```sh
./adb sideload "$HOME/Downloads/Mediapad-T5-Lineage-Tools/open_gapps-arm64-11.0-pico-20220215.zip"
```

Verify success on the tablet, reboot System and decline the optional TWRP app. The owner confirmed Google Play Store worked.

## 10. Final result and limitations

- Permanent bootloader unlock confirmed after restart.
- TWRP recovery working.
- Android 11 / LineageOS 18.1 running.
- Bootloop resolved with Format Data.
- Google Play Store working.
- SD card configured; exact adopted-storage configuration was not recorded.
- Noticeably smoother operation reported by the owner.

This is a community success report, not official support. Exact tool revisions, file checksums and hardware feature coverage are incomplete. Verify downloads and model compatibility independently. Keep a backup of the working system.

## Credits and licensing

Thanks to the PotatoNV, Huawei USB Update Tool, TWRP, DarkJoker360/LineageOS, Open GApps and MediaPad T5 guide contributors. This repository contains original documentation only, licensed under [CC BY 4.0](LICENSE.md); third-party software retains its own licenses.
