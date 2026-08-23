# LineageOS Installation Guide for Redmi A1 (ice)

## Introduction

This guide explains how to install LineageOS on the Redmi A1 (codename:
`ice`).

> Follow every step carefully. Make sure your bootloader is unlocked
> before starting.

------------------------------------------------------------------------

## Requirements

-   Redmi A1 (`ice`)
-   Unlocked bootloader
-   PC with ADB and Fastboot installed
-   USB cable
-   LineageOS ROM ZIP file
-   TWRP recovery image

------------------------------------------------------------------------

## Downloads

Download the required files from the Telegram post:

-   LineageOS ROM ZIP
-   TWRP recovery image

Example:

``` text
recovery.img
lineage-*-ice-*.zip
```

------------------------------------------------------------------------

# Installation Steps

## 1. Boot Into Fastboot Mode

Connect your device to your PC.

Run:

``` bash
adb reboot bootloader
```

You can also manually boot into fastboot mode.

------------------------------------------------------------------------

## 2. Verify Fastboot Connection

Check if your device is detected:

``` bash
fastboot devices
```

------------------------------------------------------------------------

## 3. Flash TWRP Recovery

Place the recovery image in your platform-tools folder.

Flash recovery:

``` bash
fastboot flash boot recovery.img
```

After flashing is completed, reboot directly into recovery:

``` bash
fastboot reboot recovery
```

------------------------------------------------------------------------

## 4. Format Data

Inside TWRP:

1.  Open **Wipe**
2.  Select **Format Data**
3.  Type:

``` text
yes
```

4.  Confirm the format.

------------------------------------------------------------------------

## 5. Install LineageOS ROM

In TWRP:

Go to:

    Advanced → ADB Sideload

Start the sideload process.

On your PC run:

``` bash
adb sideload lineage*ice*.zip
```

Wait until the installation completes.

Do not disconnect the USB cable during installation.

------------------------------------------------------------------------

## 6. Reboot System

After installation finishes:

Go to:

    Reboot → System

The first boot may take several minutes.

------------------------------------------------------------------------

## Troubleshooting

### Device Not Detected in ADB Sideload

Run:

``` bash
adb kill-server
adb start-server
adb devices
```

Make sure TWRP is in ADB Sideload mode.

### Fastboot Not Detecting Device

Try:

-   Install latest platform-tools
-   Use another USB cable
-   Use another USB port

### Bootloop After Installation

Try:

1.  Boot into TWRP
2.  Format Data again
3.  Reinstall the ROM
4.  Reboot System

------------------------------------------------------------------------

## Credits

Thanks to all developers and maintainers who contributed to LineageOS
support for Redmi A1 (`ice`).

# Enjoy LineageOS on Redmi A1! 🎉
