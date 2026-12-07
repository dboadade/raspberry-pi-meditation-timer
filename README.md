# Raspberry Pi Meditation Gong Timer

A standalone, distraction-free meditation timer built with a **Raspberry Pi Zero 2 W** and a **Pimoroni Pirate Audio Speaker HAT**. Features a 1.3" IPS color display, physical tactile controls, background ambient music playback, and an automatic 10-second preparation countdown with opening and closing gong chimes.

## Features

- **10-Second Pre-Start Lead-In:** Gives you time to settle in after pressing Start before playing the opening gong (`Gong_3_times.mp3`) and starting the main timer.
- **Smart Pause & Resume:** Pausing mid-session and resuming continues immediately without re-triggering the 10-second delay or opening gong.
- **Ambient Background Music:** Loopable background audio (`music.mp3`) toggled directly from the top-left button.
- **Tactile Hardware Controls:** Adjust duration (`1` to `90` minutes), start/pause, reset, toggle music, and safely shut down the Raspberry Pi without SSH or a screen.
- **Auto-Start on Boot:** Configured to run headless as a `systemd` background service.

## Hardware Requirements

- **Raspberry Pi Zero 2 W** (with headers)
- **Pimoroni Pirate Audio: Speaker for Raspberry Pi** (ST7789 240×240 SPI display, MAX98357A I2S mono amp + 1W speaker, 4 tactile buttons)
- MicroSD card running Raspberry Pi OS (Lite or Desktop)

## Button Controls

| Button | GPIO | Short Press | Long Press |
| :--- | :--- | :--- | :--- |
| **A** (Top Left) | `GPIO 5` | `+1` minute (when stopped) | Toggle background music (`1.2s`) |
| **B** (Bottom Left) | `GPIO 6` | `-1` minute (when stopped) | — |
| **X** (Top Right) | `GPIO 16` | Start / Pause timer | — |
| **Y** (Bottom Right) | `GPIO 24` | Reset timer | Safe system shutdown (`3.0s`) |

## Project Structure

```text
/home/pi/
├── meditation_timer.py   # Main timer, GPIO, display, and audio logic
├── Gong_3_times.mp3      # Opening and closing gong chime
├── music.mp3             # Optional looping background track
└── README.md