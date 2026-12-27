# Genesis Thor 404 TKL Linux Controller (`everything` branch)

AI-Assisted Linux Qt6 & C++20 controller for Genesis Thor 404 TKL keyboard (and similar compatible boards).
Thanks to [this](https://github.com/rrivvi/thor-404-controller) repository, it was easier for me to add some features.


## Features
- **Interactive TKL ISO-88 Keyboard Visualizer**: Real-time interactive visualizer matching the exact physical layout. Drag or click keys to paint individual LED colors, or use quick-group shortcuts (WASD, Arrows, Fill All).
- **Contextual Lighting Controls**: Direction, speed, rainbow toggles, and matrix painting controls automatically hide when in **Static** or non-applicable modes for a clean, distraction-free UI.
- **Home Assistant MQTT Discovery**: Auto-registers a native Light entity (`homeassistant/light/thor_404/config`) with persistent auto-reconnect on startup.

---

## Installation via `.deb` (Recommended)

Download the `.deb` release package from GitHub Releases or build your own:

```bash
sudo apt install ./build/thor-404-controller-1.0.0-Linux.deb
```

When installed via `apt`:
- Installs the binary to `/usr/bin/thor-404-controller`.
- Automatically installs `/lib/udev/rules.d/99-genesis-thor.rules` so you never get permission errors.
- Automatically generates the application launcher and taskbar icon (`thor-404-controller.desktop`).

---

## Home Assistant & MQTT Broker Setup

### 1. Set Up Mosquitto MQTT Broker (on your PC)
Option 1: Native Mosquitto via APT (Easiest for Ubuntu/Debian)

```bash
# 1. Install Mosquitto and CLI tools
sudo apt update
sudo apt install -y mosquitto mosquitto-clients

# 2. Configure local listener (allow connections without passwords for local LAN/PC):
sudo tee /etc/mosquitto/conf.d/local.conf << 'EOF'
listener 1883
allow_anonymous true
EOF

# 3. Enable and start the service
sudo systemctl enable mosquitto
sudo systemctl restart mosquitto

# 4. Verify it is running
systemctl status mosquitto
```

### 2. Connect in Home Assistant
1. Find your machine's IP address:
   ```bash
   ip a
   ```
2. In Home Assistant: Go to **Settings** $\rightarrow$ **Devices & Services** $\rightarrow$ Click **+ Add Integration** $\rightarrow$ Search for **MQTT**.
3. Select standard **MQTT** (not JSON):
   - **Broker**: Enter your PC's LAN IP (from `ip a`).
   - **Port**: `1883` (default).
   - Leave Username and Password empty (if using anonymous `local.conf`), and click **Submit**.
4. In Thor 404 Controller:
   - Go to the **Integrations** tab.
   - Enter `127.0.0.1` and Port `1883`.
   - Check **Auto-connect to MQTT on startup**.
   - Click **Connect to MQTT Broker**.
5. Done! The keyboard will instantly register as a native Light entity on your Home Assistant dashboard with On/Off, Brightness, Color Wheel, and Effect controls.

---

## Building From Source
```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j$(nproc)

# Optional: Generate deb package
cd build && cpack -G DEB
```

## Running
```bash
# Launch GUI (runs in background with system tray)
thor-404-controller

# Headless CLI commands
thor-404-controller --list-devices
thor-404-controller --set-static 0 255 0           # Static Green
thor-404-controller --set-effect breathing --speed 8
thor-404-controller --test-framing                # Verify packet framing
```


---

### Contributing / tweaking with AI? READ THIS !

>Watch on agent's actions. My agent wiped the entire firmware of the keyboard with unsuccessful python loop. Mentioned this in `AGENTS.md` file, but in case you're reading this with black unresponsive keyboard, here's guide how I've restored this keyboard:

1. Download firmware update https://genesis-zone.com/support/9134,thor-404-tkl-black-gateron-yellow-pro 
	- If not accessible, got in `backups/` folder in this repo
	
	
2. You have 2 options
	- A - use stock `EXE` firmware updater (unverified) (requires USB passthrough to windows VM / real windows machine)
	- B - flash through [SonixFlasherC](https://github.com/SonixQMK/SonixFlasherC) (I've done this way) (works on linux, not sure about windows)
		- If not accessible, got in `backups/` folder in this repo
	
3. When everything is, downloaded. Here's tricky part:
	- Get tweezers / very thin, like a human hair copper wire, from old cable for example.
	- Disassemble the keyboard
	- Find this part, and touch them with tweezers / copper wire at the same moment you connect the keyboard via USB cable to the PC (**HOLD IT FOR 3-5 SECONDS**)
		- (https://www.sonix.com.tw/webapi/fl219873/SN32F248B_V2.4_EN.pdf) PAGE 16 
			- Do this, to force keyboard go into a bootloader mode (DOT SHOULD MATCH POSITION / ROTATION)
				<img width="766" height="718" alt="image" src="https://github.com/user-attachments/assets/6a490565-0807-426c-8448-4577b4d86bd5"/>
				<img width="2364" height="2364" alt="1796934836596" src="https://github.com/user-attachments/assets/89ce47ca-c3bd-4c7e-bb5b-23430fa52864" />


		
	- If successed, you will see some "bootloader" device connected, otherwire disconnect and make sure you're connecting pin 4 and GND right before USB cable 
 

---
### Scenario A (unverified)
1. Turn on executable `PATHTOTHORFIRMWARE/Thor 404 TKL Black software v1.07/Thor 404 TKL US firmware v1.09 (fixed game mode)/THOR 404 TKL firmware update_V1.09.exe`
2. If it caught keyboard, flash it. 
3. If got HID / VID error, either keyboard didn't entered bootloader mode (nothing on windows device manager), or this scenario doesn't work.

---
### Scenario B (recommended)
1. Locate a `.hex` firmware image: `Thor 404 TKL Black software v1.07/Thor 404 TKL US firmware v1.09 (fixed game mode)/Settings/FWFiles/SN32F240B_32.hex`
2. *SonixFlasherC expects a raw .bin file, not an Intel .hex, so convert it first with objcopy (from binutils):*

```bash
objcopy -I ihex -O binary \
  "replaceMeToThePathOfThorFirmwareFolder/Thor 404 TKL Black software v1.07/Thor 404 TKL US firmware v1.09 (fixed game mode)/Settings/FWFiles/SN32F240B_32.hex" \
firmware.bin
```
3. After converting to `.bin`
4. Make sure in `lsusb`, you see keyboard in `bootloader` or similar mode
5. Flash the board
`./sonixflasher --vidpid VID:PID --file firmware.bin --offset 0x00`
>(Replace VID:PID with the actual VID:PID shown by `lsusb` while in bootloader mode.

6. If flashing was successful and keyboard turned on with stock animation and lights rainbow, congrats! Carefully assemble the keyboard and forget about this.
