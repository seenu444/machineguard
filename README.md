# MachineGuard

Retrofit predictive maintenance for the FANUC ROBODRILL α-T14iA.
Built for Hardware Hackathon 4.0, problem statement 03.

Older ROBODRILL machines (about 1998 to 2000) have no condition monitoring, so shops rely on fixed service or repair after a breakdown. MachineGuard learns what a healthy machine looks like and flags drift from it.

**Sense** (vibration, temperature, current, speed) → **Learn** (store a healthy baseline) → **Score** (health 0 to 100) → **Alert** (OLED, LED, buzzer, web dashboard)

| Health score | Status | Action |
|---|---|---|
| 75 to 100 | Green | Normal |
| 40 to 74 | Amber | Plan an inspection |
| Below 40 | Red | Inspect now, buzzer |

MachineGuard monitors and alerts only. It does not replace the machine's own safety system.

## Status and limits
- Design, wiring plan, dashboard and replay mode are complete. Hardware build and testing are under way.
- No measured results yet, so none are claimed.
- Replay mode uses stored sample data (`software/sample_readings.csv`). It tests the display and alert path, not sensor accuracy.
- Thresholds will come from a measured baseline. Bearing faults need a microphone (planned). Mains-level spindle current needs an isolated clamp.

## Repository layout
| Folder | Contents |
|---|---|
| `firmware/` | ESP32-S3 Arduino sketch that shows readings on the OLED |
| `software/` | Python replay script with web dashboard, and the sample CSV |
| `pcb/` | Thiran KiCad PCB layout and Gerber/drill fabrication files |
| `cad/stl/` | 3D-printable enclosure STL files |
| `docs/` | Project presentation |

## Hardware
ESP32-S3 (PCBCUPID Glyph), MPU6050 (vibration), DS18B20 (housing temperature), BMP280 (ambient), ACS712 (current), DRV5032 Hall (speed on demo rig), SSD1306 128x64 OLED, RGB LED, buzzer, 5 V relay.

OLED wiring (I2C): **SDA = GPIO 4, SCL = GPIO 5**, plus 3.3 V and GND. Address 0x3C or 0x3D is detected automatically.

## Run the replay demo
1. **Flash the board.** In Arduino IDE install the ESP32 board package and the **Adafruit SSD1306** library (accept Adafruit GFX). Select your ESP32-S3 board and port. If you use the native USB port, set *USB CDC On Boot* to *Enabled*. Open `firmware/esp32_oled_display/esp32_oled_display.ino` and upload.
2. **Close the Arduino Serial Monitor** (only one program can use the port).
3. **Run the script.**
   ```bash
   cd software
   pip install pyserial
   python send_readings.py COM9
   ```
   Replace `COM9` with your port (Linux `/dev/ttyACM0`, macOS `/dev/cu.usbmodemXXXX`).
4. Open **http://localhost:8000** for the dashboard. The OLED and the web page update together, once per second.

Options:
```bash
python send_readings.py COM9 --no-dashboard   # serial only
python send_readings.py                       # dashboard only, no board
python send_readings.py COM9 --delay 0.3      # faster replay
python send_readings.py COM9 --loop           # repeat forever
python send_readings.py COM9 --http-port 8080 # change web port
```

Serial line format sent to the board:
`time_s,vibration_g,motor_temp_C,ambient_C,current_A,speed_rpm,health,state`

## Links
- PCB (Thiran, 85.1 x 70.1 mm, 2 layers): [`pcb/`](pcb/)
- CAD (enclosures, STL): [`cad/`](cad/)
- Presentation: [`docs/MachineGuard_ROBODRILL.pdf`](docs/MachineGuard_ROBODRILL.pdf)
