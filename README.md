# Nabeeh Watch | سوار نبيه

Firmware for the Nabeeh bracelet, a wearable for deaf and hard-of-hearing users. The bracelet captures the sounds around the user and streams them to the [Nabeeh app](https://github.com/raghadzworld/2026-GP2-1), which classifies them. When an important sound is detected, the bracelet vibrates and shows the alert as Arabic text with an icon, or as a looping Saudi Sign Language clip.

The firmware runs on the LILYGO T-Watch S3 Plus and is built with PlatformIO, the Arduino framework for ESP32, and LVGL.

## Supported Alerts

| Alert | Arabic label | Code from the app |
|---|---|---|
| Doorbell | جرس الباب | `D` |
| Door knock | طرق على الباب | `K` |
| Baby crying | بكاء أطفال | `B` |
| Fire alarm | إنذار حريق | `F` |
| Athan | الأذان | `A` |
| Reminder | تذكير | `T` |
| Low battery | شحن منخفض | `L` (raised by the bracelet itself) |

## Features

- **Arabic interface** with a splash screen, onboarding, home, settings, and alert screens, using the Tajawal font.
- **Two display modes:** text with an icon, or sign language. The mode is chosen during onboarding and can be changed in Settings.
- **Home screen** showing the time, the Arabic date, the battery level, and the phone connection status.
- **Audio streaming:** the onboard PDM microphone is streamed as 16 kHz, 16-bit mono PCM over TCP (port 3333) while the app is listening.
- **Haptic alerts** through the DRV2605L driver, with the vibration pattern and strength sent by the app for each alert.
- **Wi-Fi setup** through a setup access point and a web page protected by a setup code. Up to 5 networks are saved, and the user can switch between them from Settings.
- **Secure pairing:** the bracelet pairs with one phone using an X25519 key exchange, and every connection is authenticated with HMAC-SHA256. The phone can be unpaired from Settings.
- **Discovery:** the bracelet advertises itself on the local network as `nabeeh-watch.local`.
- **Reminders:** the app sends up to 16 reminders, which are stored in flash (NVS) and fire from the bracelet's real-time clock, even when the phone is off or out of range.
- **Battery:** low-battery alert at 20%, and the screen dims after 10 seconds without use to save power.

## Hardware

- LILYGO T-Watch S3 Plus: ESP32-S3, 16 MB flash, 8 MB PSRAM, 240×240 touch display
- AXP2101 power management, PCF8563 real-time clock, DRV2605L haptic driver, PDM microphone

## Project Structure

| Path | Description |
|---|---|
| `wifi_test/main.cpp` | **The bracelet firmware:** UI screens, Wi-Fi and pairing, audio streaming, alerts, reminders, and battery handling |
| `src/main.cpp` | Microphone bring-up test (`twatchs3` environment) |
| `main_ui_backup.cpp` | Earlier version of the UI, kept for reference |
| `src/images/`, `src/fonts_bitmap/` | Alert icons, sign language GIFs, logo, and Arabic fonts converted for LVGL |
| `assets/sign_language/` | Sign language GIFs for each alert (doorbell, door knock, baby cry, fire alarm, athan) |
| `include/` | LVGL configuration and font and image declarations |
| `boards/`, `variants/` | PlatformIO board definition for the T-Watch S3 |
| `LilyGoLib/` | LILYGO hardware library (git submodule) |
| `tools/record_dataset.py` | Records labeled training clips from the bracelet microphone, used to build the bracelet dataset |
| `tools/sign_videos_to_lvgl.py` | Converts the interpreter's sign language videos into the GIFs and LVGL image files above |
| `tools/dump_wav.py`, `test-scripts/` | Helper scripts for testing audio and Wi-Fi |
| `platformio.ini` | Build configuration |

## Build and Upload

The project uses [PlatformIO](https://platformio.org/). Clone it with its submodule, then build and upload the `wifi_test` environment, which is the full firmware:

```bash
git clone --recursive https://github.com/lRenadl/Nabeeh-Watch.git
cd Nabeeh-Watch
pio run -e wifi_test -t upload
pio device monitor
```

The `platformio.ini` file explains why the build uses the pioarduino platform, which provides Arduino-ESP32 3.x.

## Connecting to the App

1. Turn on the bracelet. On the first start, choose the display mode.
2. Open Settings, tap «شبكة الإنترنت», then «تغيير الشبكة». The bracelet shows a setup network and a setup code.
3. On the phone, join that network, choose your Wi-Fi network, and enter its password and the setup code.
4. Open the Nabeeh app on a phone connected to the same Wi-Fi network. Pairing happens automatically.

## Team

- Renad Alowais
- Abeer Alsahli
- Ragad Alrashid
- Ruba Alrzouq

**Supervisor:** Dr. Noura Alhakbani

King Saud University, College of Computer and Information Sciences, Information Technology Department
IT497: Graduation Project 2, Fall 2026
