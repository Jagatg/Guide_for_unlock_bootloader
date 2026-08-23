LineageOS Installation Guide for Redmi A1 (ice)

Introduction

This guide explains how to install LineageOS on the Redmi A1 (codename:
ice).

Make sure your bootloader is unlocked before starting. Follow all steps
carefully.

Requirements

-   Redmi A1 (ice)
-   Unlocked bootloader
-   PC with ADB and Fastboot installed
-   USB cable
-   LineageOS ROM ZIP file
-   TWRP recovery image

Downloads

Download the required files from the Telegram post:

-   LineageOS ROM ZIP
-   TWRP recovery image

Example files:

recovery.img lineage--ice-.zip

------------------------------------------------------------------------

Installation Steps

1. Boot Into Fastboot Mode

Connect your device to your PC.

Run:

adb reboot bootloader

or manually enter fastboot mode.

------------------------------------------------------------------------

2. Check Fastboot Connection

Run:

fastboot devices

Make sure your device is detected.

------------------------------------------------------------------------

3. Flash TWRP Recovery

Place recovery.img in your platform-tools folder.

Flash recovery:

fastboot flash boot recovery.img

After flashing is complete, reboot directly into recovery:

fastboot reboot recovery

------------------------------------------------------------------------

4. Format Data

Inside TWRP:

1.  Go to Wipe
2.  Select Format Data
3.  Type:

yes

4.  Confirm the format.

This will erase your internal storage and remove encryption.

------------------------------------------------------------------------

5. Install LineageOS ROM

In TWRP:

Go to:

Advanced > ADB Sideload

Start sideload mode.

On your PC run:

adb devices

Confirm that the device is detected in sideload mode.

Flash the ROM:

adb sideload lineageice.zip

Wait until installation completes.

Do not disconnect the USB cable while flashing.

------------------------------------------------------------------------

6. Reboot System

After installation finishes:

TWRP > Reboot > System

The first boot may take several minutes.

------------------------------------------------------------------------

Troubleshooting

Bootloop

If the device is stuck on boot animation:

-   Wait for the first boot to complete.
-   If it still fails, boot into recovery.
-   Format data again.
-   Reinstall the ROM.

ADB Sideload Not Working

Restart ADB:

adb kill-server adb start-server adb devices

Make sure TWRP is in ADB Sideload mode.

Fastboot Not Detecting Device

Try:

-   Different USB cable
-   Different USB port
-   Latest platform-tools
-   Proper USB drivers

------------------------------------------------------------------------

Credits

Thanks to all developers and maintainers who contributed to LineageOS
support for Redmi A1 (ice).

Enjoy LineageOS on Redmi A1 (ice)!

