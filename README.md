# Shm1tOS 1.5.1-dev.12 · Standard

[Русский](README_RU.md) · [Known issues](KNOWN_ISSUES.md) · [Downloads](https://github.com/shm1ti/Shm1t0S/releases)

ShmClassic 0.3.0 Alpha 3.2 runs on the ESP32-S3. The board draws the desktop and runs the applications. Viewer displays the desktop on your computer and sends keyboard and mouse input over USB.

Standard includes File Manager, Task Manager, Settings and Shell. ShmPaint, System Monitor, Storage Monitor and Devices are installed in LittleFS.

## ShmClassic in Viewer

| Desktop | Shell |
| --- | --- |
| ![ShmClassic desktop with six application icons and the taskbar](desktop.png) | ![Shell window on the ShmClassic desktop](shell.png) |

Viewer captured both frames at 240 × 135 over USB from an ESP32-S3 running the Alpha 3.2 development firmware. The installed applications can differ from Standard.

## Clean install

Use an ESP32-S3 N16R8 with 16 MB flash, 8 MB octal PSRAM and native USB. Extract the Standard ZIP from Releases. Install Python 3.12 with Tk. Replace COM8 with your board's port.

**The image replaces the partition table, settings and user files. Back up the board first.** Close Viewer and any serial monitor before flashing.

~~~sh
python -m pip install "esptool>=4.8,<5" pyserial
python -m esptool --chip esp32s3 --port COM8 write_flash 0x0 Standard.bin
python Viewer.pyz
~~~

Select the port and click **Connect**. Start at 240 × 135. For a larger desktop try 320 × 200, click **Apply**, then **Keep preview**.

## Open ShmPaint

Open Shell from the Start menu and run these commands one at a time.

~~~text
elf enable
elf list
elf run shmpaint-alpha22.elf
~~~

The other programs are named corestatus.elf, storage.elf and devices.elf. Only run files you trust. Native applications share the operating system's address space.
