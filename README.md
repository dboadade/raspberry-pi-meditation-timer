# Raspberry Pi Meditation Gong Timer

A standalone, distraction-free meditation timer built with a **Raspberry Pi Zero 2 W** and a **Pimoroni Pirate Audio Speaker HAT**. Features a 1.3" IPS color display, physical tactile controls, background ambient music playback, and an automatic 10-second preparation countdown with opening and closing gong chimes.

## Features

* **10-Second Pre-Start Lead-In:** Gives you time to settle in after pressing Start before playing the opening gong (`Gong_3_times.mp3`) and starting the main timer.

* **Smart Pause & Resume:** Pausing mid-session and resuming continues immediately without re-triggering the 10-second delay or opening gong.

* **Ambient Background Music:** Loopable background audio (`music.mp3`) toggled directly from the top-left button.

* **Tactile Hardware Controls:** Adjust duration (`1` to `90` minutes), start/pause, reset, toggle music, and safely shut down the Raspberry Pi without SSH or a screen.

* **Auto-Start on Boot:** Configured to run headless as a `systemd` background service.

## Hardware Requirements

* **Raspberry Pi Zero 2 W** (with headers)

* **Pimoroni Pirate Audio: Speaker for Raspberry Pi** (ST7789 240x240 SPI display, MAX98357A I2S mono amp + 1W speaker, 4 tactile buttons)

* MicroSD card running Raspberry Pi OS (Lite or Desktop)

## Button Controls

| Button | GPIO | Short Press | Long Press | 
| ----- | ----- | ----- | ----- | 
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
```

## Setup & Installation

### 1. Configure Pirate Audio Hardware

Enable SPI and the I2S audio overlay in `/boot/firmware/config.txt` (or `/boot/config.txt` on older Raspberry Pi OS releases):

```ini
dtparam=spi=on
dtoverlay=hifiberry-dac
gpio=25=op,dh
```

Reboot the Raspberry Pi after updating `config.txt`:

```bash
sudo reboot
```

### 2. Install Dependencies

Install the required system and Python packages:

```bash
sudo apt update
sudo apt install -y python3-pip python3-pil python3-numpy python3-pygame python3-rpi.gpio fonts-dejavu-core
pip3 install st7789 --break-system-packages
```

### 3. Clone the Repository & Add Audio Files

Clone the project into `/home/pi` and place your `Gong_3_times.mp3` and `music.mp3` files alongside `meditation_timer.py`:

```bash
cd /home/pi
git clone https://github.com/dboadade/raspberry-pi-meditation-timer.git .
```

### 4. Test Manually

Run the timer script directly to verify the display, buttons, and audio:

```bash
python3 /home/pi/meditation_timer.py
```

## Run Automatically on Boot (`systemd`)

Create a service unit at `/etc/systemd/system/meditation-timer.service`:

```ini
[Unit]
Description=Meditation Gong Timer
After=multi-user.target sound.target

[Service]
Type=simple
User=pi
WorkingDirectory=/home/pi
ExecStart=/usr/bin/python3 /home/pi/meditation_timer.py
Restart=on-failure
RestartSec=3

[Install]
WantedBy=multi-user.target
```

Enable and start the service:

```bash
sudo systemctl daemon-reload
sudo systemctl enable meditation-timer.service
sudo systemctl start meditation-timer.service
```

Check service status or logs at any time:

```bash
sudo systemctl status meditation-timer.service
journalctl -u meditation-timer.service -f
```

## Roadmap

* [x] Configurable countdown timer (`1–90` min) with ST7789 UI
* [x] Looping background music toggle & safe shutdown
* [x] 10-second pre-start countdown and opening gong (skipped on pause/resume)
* [ ] Button-based volume control with on-screen percentage indicator