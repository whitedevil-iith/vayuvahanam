# vayuvahanam — Budget FPV Autonomous Drone
## Complete Engineering Implementation Guide
### F450-Class Build · A2212 1000KV Motors · Custom ELRS Transmitter · RPi Zero 2W CV Stack

> This guide supersedes the original `Sub240g_Drone_Engineering_Guide.docx`. That guide targeted
> a sub-240g "DGCA Nano UAS" build (no registration required). The A2212 1000KV motor (~52g
> each — 4 motors alone = 208g) makes that weight class physically impossible, so this build is
> re-targeted at an **F450-class quad (~1.0–1.2kg AUW)** for dramatically cheaper, easier-to-source
> parts while keeping every CV/autonomy/radio feature from the original plan. DGCA registration
> (required for drones >250g) is the builder's responsibility.

| | |
|---|---|
| **Frame class** | F450 (450mm motor-to-motor) |
| **AUW** | ~990g (2200mAh battery) / ~1,190g (5000mAh battery, recommended) |
| **Flight Time** | ~6.5 min (2200mAh) / ~13–14 min (5000mAh) |
| **Build Cost** | ₹22,590 (2200mAh) / ₹23,790 (5000mAh) — incl. custom transmitter |
| **Radio** | 2.4GHz ExpressLRS (control) + 5.8GHz analog (FPV video) + 2.4GHz WiFi (phone telemetry/preview) |
| **Companion Computer** | Raspberry Pi Zero 2W — MAVLink CV stack |
| **Flight Controller Firmware** | ArduPilot ArduCopter (MATEKF411/F405 target) |

---

## Table of Contents

1. Weight & Cost Budget Engineering
2. Exact Component Selection (Full BOM)
3. Power and Thrust Calculations
4. Open-Source Software Stack
5. Frame and Mechanical Design
6. Complete Wiring Guide
7. Custom ELRS Transmitter Build
8. Firmware and Flight Controller Setup
9. PID and Flight Tuning
10. Camera System
11. Step-by-Step Build Process
12. Open-Source Project Reference Table
13. Final Summary & Pre-Flight Checklist

---

## Section 1: Weight & Cost Budget Engineering

DGCA RPAS Rules 2021 (amended 2022): drones with all-up weight (AUW) under 250g qualify as
"Nano UAS" — no registration or remote pilot certificate required. **This build exceeds that
limit** because the A2212 1000KV motor (the user-specified motor for cost reasons) weighs ~52g
each — 208g for 4 motors alone, before frame, battery, ESCs, or electronics. The builder has
confirmed they will handle DGCA registration separately; this guide does not optimize for the
sub-250g exemption.

### Why A2212 + F450 is cheaper overall

The expensive components in any version of this build — Raspberry Pi Zero 2W, Matek GPS module,
optical-flow/ToF sensor, CV camera — cost the **same regardless of frame size**, because they are
sized by functionality, not by airframe. Real savings come from three places:

| Area | Sub-240g original | F450 + A2212 (this build) | Savings |
|---|---|---|---|
| Frame | Happymodel Mobula7 HD CF — ₹800 (AliExpress specialty) | Generic F450 glass-fibre w/ integrated PDB — ₹600 (10+ local Indian sellers) | ₹200 + easier sourcing |
| Motors + ESC + Props | EX1103 7500KV set ₹2,800 + Jhemcu AIO 12A ESC ₹2,200 = ₹5,000 | A2212 1000KV + 30A SimonK ESC + 1045 prop combo ₹3,200 + bare ArduPilot FC ₹1,800 = ₹5,000 | ~even cost, but A2212/1045/SimonK are the most commoditized RC parts in India — cheap spares everywhere after a crash |
| FPV camera + VTX | RunCam Nano3 ₹1,800 + Rush Tank Solo 200mW ₹1,400 = ₹3,200 | Generic 700TVL analog cam ₹600 + TS5828 600mW VTX ₹700 = ₹1,300 | ₹1,900 |
| Battery | Molicel P26A Li-ion 2S 2600mAh — ₹1,800 | 3S 2200mAh 30C/60C LiPo — ₹1,300 | ₹500 |
| GPS, RPi, CV cam, optical flow, BEC, SD | ₹8,300 | ₹8,300 (unchanged — see BOM) | ₹0 |

**Total: ₹25,590 (original) → ₹22,590 / ₹23,790 (this build)** — plus a far more crash-tolerant
and locally-repairable airframe, since the original's whoop-class parts are AliExpress-only with
multi-week shipping for replacements.

### Weight Budget — Config (Recommended 5000mAh Build)

| Component | Model | Weight (g) | Cumulative (g) |
|---|---|---|---|
| Frame (F450 glass-fibre + PDB) | Generic F450 kit | 280 | 280 |
| Motors ×4 | A2212 1000KV | 208 | 488 |
| ESCs ×4 | 30A SimonK | 100 | 588 |
| Propellers ×4 (2 pairs CW/CCW) | 1045 nylon bi-blade | 52 | 640 |
| Flight controller | Bare ArduPilot F411/F405 | 10 | 650 |
| Battery (3S 5000mAh LiPo) | Generic 3S 5000mAh 30C/60C | 400 | 1050 |
| GPS + compass | Matek M8Q-5883 | 10 | 1060 |
| ELRS receiver | BetaFPV SuperP ELRS 2.4GHz | 2 | 1062 |
| FPV camera | Generic 700TVL Mini analog | 8 | 1070 |
| 5.8GHz VTX | TS5828 600mW 48ch | 15 | 1085 |
| RPi Zero 2W | Raspberry Pi Zero 2W (bare board) | 10 | 1095 |
| CV camera | RPi Camera Module 3 NoIR Wide | 4 | 1099 |
| CV camera ribbon cable | 150mm CSI flex ribbon | 1 | 1100 |
| Optical flow + ToF | Matek 3901-L0X (PMW3901 + VL53L0X) | 3 | 1103 |
| 5V BEC module | Step-down 5V 2A (XT60 input) | 3 | 1106 |
| MicroSD card | Samsung EVO Select 32GB A1 | 1 | 1107 |
| RPi heatsink + thermal pad | 10×10mm Cu heatsink + pad | 2 | 1109 |
| 3D-printed RPi tray | TPU flex mount | 3 | 1112 |
| Wiring + connectors (XT60, signal wires, etc.) | 22–24 AWG silicone, 470µF cap | 25 | 1137 |
| Screws + standoffs | M3 Al/nylon hardware | 15 | 1152 |
| Vibration damper pads | Soft-mount grommets ×4 | 4 | 1156 |
| Prop guards ×4 (optional, recommended for hand-landing CV testing) | 3D-printed 10" TPU guards | 35 | 1191 |

**TOTAL AUW (5000mAh): ~1,191g**
**TOTAL AUW (2200mAh, drop prop guards optional): ~956–991g**

### Weight Optimization Notes

- **Frame**: F450 glass-fibre arms can be swapped for carbon-fibre F450 arms (~₹400–600 extra) to
  shave ~40–60g if needed — not required for this build's TWR budget.
- **Battery strategy**: Unlike the original sub-240g build (where Li-ion was chosen for energy
  density per gram), at F450 scale a 3S LiPo is cheaper per mAh and supports the higher discharge
  rates (10–16A hover current) that A2212+1045 motors draw. Start with 2200mAh; upgrade to
  5000mAh (+200g, +₹1,200) once the airframe is flight-tested — flight time roughly doubles.
- **RPi Zero 2W**: Still the lightest viable SBC with native CSI camera support — unchanged from
  original guide. Do not use RPi 4 (46g) or Jetson Nano (80g); weight is no longer the binding
  constraint, but RPi Zero 2W remains the cheapest/best-documented option for this CV stack.
- **Prop guards**: At 10" prop diameter, guards are bulkier (~35g, ₹300–500) than the original's
  2.5" TPU guards (~12g) but remain strongly recommended for early test flights and the
  hand-landing CV feature (10" props at ~9,000 RPM are dangerous to hands/fingers).

---

## Section 2: Exact Component Selection

### Drone Components — Full BOM

| Component | Model | Wt (g) | INR | USD | Why Selected |
|---|---|---|---|---|---|
| Frame | Generic F450 glass-fibre frame kit w/ integrated PCB/PDB | 280 | ₹600 | $7.2 | Most commoditized quad frame in India — 10+ sellers, built-in power distribution, huge documentation/community |
| Frame alt. | F450 carbon-fibre arm set | 220 | ₹1,200 | $14.4 | ~60g lighter, stiffer — only if vibration becomes an issue |
| Motors+ESC+Props ×4 | A2212 1000KV + 30A SimonK ESC + 1045 bi-blade prop combo set (4 motors, 4 ESCs, 2 prop pairs) | 360 total | ₹3,200 | $38.5 | Cheapest commodity combo; SimonK ESC firmware is open-source and AM32-flashable; 1045 prop matched to 1000KV/3S |
| Flight controller | Any ArduPilot-supported bare F411/F405 board, no integrated ESC (e.g. Matek F411-Wing, HAKRC F411, SpeedyBee F405 Mini) | 10 | ₹1,800 | $21.7 | MATEKF411/F405 ArduPilot target — same firmware family as original guide |
| Battery (recommended) | Generic 3S 5000mAh 30C/60C LiPo | 400 | ₹2,500 | $30 | Best flight-time/cost ratio at this AUW; 30C covers 16A hover draw with margin |
| Battery (budget start) | Generic 3S 2200mAh 30C/60C LiPo | 200 | ₹1,300 | $15.7 | Lower upfront cost for first bench tests; ~6.5min flight time |
| Propellers (included in combo above) | 1045 nylon bi-blade, 2× CW + 2× CCW | 52 | (in combo) | — | Standard pairing for A2212 1000KV on 3S |
| GPS module | Matek M8Q-5883 (SAM-M8Q + QMC5883) | 10 | ₹2,500 | $30 | 10Hz, integrated compass, ArduPilot plug-and-play — unchanged from original |
| FPV camera | Generic 700TVL Mini analog FPV camera | 8 | ₹600 | $7.2 | Cheapest usable analog FPV cam; adequate low-light for daytime flying |
| FPV camera alt. | RunCam Nano3 (NTSC/PAL) | 4 | ₹1,800 | $21.7 | If image quality matters more than cost — 1/3" Sony sensor |
| 5.8GHz VTX | TS5828 600mW 48ch | 15 | ₹700 | $8.4 | Cheapest common 5.8GHz analog VTX with switchable power |
| ELRS receiver | BetaFPV SuperP ELRS 2.4GHz | 2 | ₹900 | $10.8 | Works with custom ESP32+SX1280 TX — unchanged from original |
| ELRS RX alt. | Radiomaster RP1 ELRS 2.4GHz | 1.5 | ₹950 | $11.4 | More robust; check 3.3V compatibility |

### Companion Computer Stack

| Component | Model | Wt (g) | INR | USD | Notes |
|---|---|---|---|---|---|
| SBC | Raspberry Pi Zero 2W | 10 | ₹1,800 | $21.7 | Quad-core 1GHz, 512MB RAM. Lightest viable SBC with CSI. Buy early — often out of stock |
| CV camera | RPi Camera Module 3 NoIR Wide | 4 | ₹2,200 | $26.5 | 12MP Sony IMX708, 120° FOV, CSI — no USB overhead, libcamera support |
| CV camera alt. | OV5647 NoIR v1.3 CSI module | 3 | ₹700 | $8.4 | Lighter, fewer features. Adequate for MediaPipe at 480p |
| Optical flow + ToF | Matek 3901-L0X (PMW3901 + VL53L0X) | 3 | ₹1,800 | $21.7 | Flow + ToF in one module, ArduPilot direct support |
| 5V BEC | Step-down 5V 2A module, XT60 input | 3 | ₹350 | $4.2 | Higher current rating than original's 500mA Pololu — RPi + CV + GPS + VTX draw more at this scale |
| MAVLink link | UART direct — FC UART1 → RPi GPIO14/15 | 0 | ₹50 | $0.6 | UART preferred: lower latency, no OTG overhead — unchanged from original |
| MicroSD | Samsung EVO Select 32GB A1 | 1 | ₹450 | $5.4 | Class A1 mandatory for RPi OS random I/O performance |

**India Sourcing:** F450 frame kits and A2212+ESC+prop combos from Robu.in, SunRobotics,
TheEngineerStore, RoboCraze, Probots — all stock these as standard combo packs. RPi Zero 2W from
Robu.in or Evelta.com. Matek GPS and optical-flow module from RoboticsBD.com. Generic 3S LiPo
batteries from Robu.in, Orange, or local hobby shops (same-day availability in most metro
cities — unlike the original's AliExpress-sourced Li-ion cells).

---

## Section 3: Power and Thrust Calculations

### Full Thrust Analysis

| Parameter | Value | Notes |
|---|---|---|
| Motor KV | 1000KV | A2212 |
| Battery voltage (nominal / full charge) | 11.1V / 12.6V | 3S LiPo |
| No-load RPM (est.) | ~11,000–12,500 RPM | KV × V |
| Loaded RPM (est.) | ~8,000–9,000 RPM | ~75% of no-load RPM under 1045 prop load |
| Thrust per motor @ 100% throttle | ~800–900g | A2212 1000KV on 1045 prop, 3S — standard bench-tested figures |
| Total max thrust (4 motors) | ~3,200–3,600g | 4 × ~800–900g |
| AUW (2200mAh build) | ~990g | |
| AUW (5000mAh build, recommended) | ~1,190g | |
| Thrust-to-weight ratio | 3.2:1 (2200mAh) / 2.7:1 (5000mAh) | Both well above the 2:1 healthy minimum |
| Hover thrust required | AUW / 4 per motor | 247g/motor (2200mAh) / 297g/motor (5000mAh) |
| Hover throttle (stick) | ~55% (2200mAh) / ~61% (5000mAh) | sqrt(hover thrust per motor / max thrust per motor) |
| Current @ hover (4 motors total) | ~12–16A | ~3–4A per motor at 55–60% throttle |
| Current @ 100% throttle | ~36–40A total | ~9–10A per motor |
| RPi Zero 2W + CV + camera + GPS + VTX | ~0.6A @ 5V | Added to hover current via BEC draw on main battery |
| Total system hover current | ~12.5–16.5A | Motors + all electronics |

### ESC Headroom Check

A2212 1000KV draws **~10A max per motor** on a 1045 prop at 3S. The specified **30A SimonK ESCs**
give a 3× headroom margin — a deliberate change from the original guide's 12A AIO ESC stack,
which would be marginal at this current draw. This margin also covers voltage sag under load and
any prop upgrades (e.g. 1147 props) later.

### Flight Time Calculation

```
Battery: Generic 3S LiPo (30C/60C)
Usable capacity = rated mAh × 0.80 (avoid full discharge below 3.5V/cell)

--- 2200mAh build ---
Usable capacity = 2200mAh × 0.80 = 1760mAh = 1.76Ah
Hover current ≈ 14A
Theoretical: 1.76Ah / 14A × 60 = 7.5 min
Real-world (×0.85 derating for wind/maneuvers/reserve): ≈ 6.4 min

--- 5000mAh build (RECOMMENDED) ---
Usable capacity = 5000mAh × 0.80 = 4000mAh = 4.0Ah
Hover current ≈ 15A (slightly higher AUW)
Theoretical: 4.0Ah / 15A × 60 = 16 min
Real-world (×0.85 derating): ≈ 13.6 min

Result: ~6.5 min on 2200mAh, ~13–14 min on 5000mAh with full CV stack active
```

### Total Power Budget — at Hover (5000mAh config)

| Subsystem | Current Draw (hover) | Power @ 11.1V |
|---|---|---|
| 4× A2212 1000KV motors | ~15A total | ~167W |
| RPi Zero 2W (idle) | 0.15A | 1.7W |
| RPi Zero 2W (CV active — MediaPipe) | 0.45A | 5.0W |
| RPi Camera Module 3 | 0.05A | 0.6W |
| GPS + compass (Matek M8Q) | 0.04A | 0.4W |
| FPV camera + 5.8GHz VTX (600mW max, ~200mW typical) | 0.15A | 1.7W |
| FC + ELRS receiver | 0.08A | 0.9W |
| **TOTAL (all active)** | **~15.9A** | **~177W** |

### Battery Upgrade Path

| Step | Change | Cost Delta | Weight Delta | Flight Time |
|---|---|---|---|---|
| Start | 3S 2200mAh | — | — | ~6.5 min |
| Upgrade | 3S 5000mAh | +₹1,200 | +200g | ~13–14 min |
| Future | 3S 6000mAh (if frame TWR allows) | +₹600 more | +~80g more | ~16–17 min, TWR drops to ~2.5:1 — still safe |

Motor KV optimization note (carried over from original guide's reasoning, applied to this
motor): 1000KV on 3S is the standard pairing for A2212 with 1045 props — it delivers strong
thrust without exceeding the 30A ESC limit even at full throttle. Going to 4S would require
~700KV motors and is not recommended for this BOM (higher voltage stresses the 30A ESCs closer
to their limit and increases prop-tip speed/noise without a corresponding flight-time benefit
at this frame size).

---

## Section 4: Open-Source Software Stack

Everything in this section is **firmware/software running on the FC or RPi** — it is independent
of frame size, motor choice, or AUW, and is carried over from the original guide essentially
unchanged. The only deltas are the battery failsafe voltages (3S LiPo vs. the original's 2S
Li-ion) and a new Section 4O for phone connectivity.

### 4A — Flight Controller Firmware

**RECOMMENDATION: ArduPilot ArduCopter over PX4.** ArduPilot has broader F411/F405 AIO board
support (MATEKF411/MATEKF405 targets), mature pymavlink Python tooling, and simpler companion
computer integration. PX4's uXRCE-DDS stack is too heavy for RPi Zero 2W.

| Item | Detail |
|---|---|
| ArduPilot firmware URL | https://firmware.ardupilot.org/Copter/stable/ |
| Board target | MATEKF411 or MATEKF405 (depending on which bare FC is purchased) |
| GitHub (ArduPilot) | https://github.com/ArduPilot/ardupilot |
| Mission Planner (Windows) | https://github.com/ArduPilot/MissionPlanner |
| QGroundControl (cross-platform) | https://github.com/mavlink/qgroundcontrol |
| AM32 ESC firmware | https://github.com/AlkaMotors/AM32-MultiRotor-ESC-firmware |
| BLHeli Configurator | https://github.com/blheli-configurator/blheli-configurator |

#### Calibration Sequence (open-source tools only)

```
1. ACCELEROMETER CALIBRATION
   Mission Planner → Initial Setup → Mandatory Hardware → Accel Calibration
   6-position calibration: flat, right side, left, nose down, nose up, back

2. COMPASS CALIBRATION
   Mission Planner → Mandatory Hardware → Compass
   Enable External Compass (Matek M8Q-5883 QMC5883)
   COMPASS_EXTERN=1, COMPASS_USE=1, COMPASS_ORIENT=0

3. ESC CALIBRATION (ArduPilot passthrough — no BLHeli Suite needed)
   Set MOT_PWM_MIN=1000, MOT_PWM_MAX=2000
   Mission Planner → Optional Hardware → Motor Test
   (30A SimonK ESCs — flash to AM32 for open-source ESC firmware if desired)

4. BATTERY FAILSAFE — 3S LiPo VALUES (CHANGED FROM ORIGINAL 2S Li-ion)
   BATT_LOW_VOLT = 11.1V   (3.7V/cell)
   BATT_CRT_VOLT = 10.5V   (3.5V/cell)
   BATT_FS_LOW_ACT = 2     (RTL on low)
   BATT_FS_CRT_ACT = 1     (Land on critical)

5. REQUIRED ARDUPILOT PARAMETERS FOR THIS BUILD
   FRAME_CLASS = 1        (Quad)
   FRAME_TYPE = 1         (X frame)
   OPTICAL_FLOW_ENABLE = 1
   RNGFND1_TYPE = 16      (VL53L0X via Matek 3901-L0X)
   RNGFND1_MAX_CM = 200
   SERIAL1_PROTOCOL = 2   (MAVLink2 for RPi Zero 2W)
   SERIAL1_BAUD = 921     (921600 baud)
   SERIAL2_PROTOCOL = 23  (CRSF for ELRS receiver)
   SERIAL2_BAUD = 416     (416000 baud for CRSF)
```

### 4B — MAVLink Communication Layer

**USE UART, NOT USB.** UART (FC TX1/RX1 → RPi GPIO14 RX / GPIO15 TX) saves weight, adds no USB
overhead, lower latency (~1ms vs ~10ms USB), and works reliably at 921600 baud. USB is acceptable
only as fallback.

| FC Pin | RPi Zero 2W Pin | Pin Number | Purpose |
|---|---|---|---|
| UART1 TX | GPIO15 (RX) | Pin 10 | FC transmits → RPi receives |
| UART1 RX | GPIO14 (TX) | Pin 8 | RPi transmits → FC receives |
| GND | GND | Pin 6 | Common ground (shared with FC) |
| 5V BEC (separate) | 5V GPIO header | Pin 2 or 4 | Power RPi — NEVER from FC 5V rail |

```bash
# RPi Zero 2W setup:
# 1. Disable serial console: raspi-config → Interface → Serial →
#    login shell: NO, serial port hardware: YES
# 2. Install MAVProxy and pymavlink
pip3 install MAVProxy pymavlink
# GitHub: https://github.com/ArduPilot/MAVProxy
# GitHub: https://github.com/ArduPilot/pymavlink

# 3. Test connection
mavproxy.py --master=/dev/serial0 --baudrate=921600 --aircraft MyDrone

# 4. Route to multiple Python scripts via UDP
mavproxy.py --master=/dev/serial0 --baudrate=921600 \
  --out udp:127.0.0.1:14550 \
  --out udp:127.0.0.1:14551

# Each Python script connects independently:
from pymavlink import mavutil
master = mavutil.mavlink_connection('udp:127.0.0.1:14550')
master.wait_heartbeat()
print('Heartbeat from system %u' % master.target_system)
```

### 4C — Obstacle Detection and Avoidance

**HONEST RPi Zero 2W ASSESSMENT:** MobileNet SSD at 320×240 runs at 2–4 FPS without a GPU. This
is adequate for slow-flight obstacle warning but NOT real-time agile avoidance. Use the Matek
3901-L0X ToF sensor as primary obstacle distance sensor (50Hz, <1ms latency) and CV detection as
secondary classification layer.

```python
# GitHub: https://github.com/google-coral/test_data (TFLite models)
# GitHub: https://github.com/tensorflow/tflite-micro
# GitHub: https://github.com/opencv/opencv
import cv2, tflite_runtime.interpreter as tflite, numpy as np
from pymavlink import mavutil

interpreter = tflite.Interpreter(model_path='mobilenet_ssd_v2_coco_quant.tflite')
interpreter.allocate_tensors()
input_det = interpreter.get_input_details()
output_det = interpreter.get_output_details()

master = mavutil.mavlink_connection('udp:127.0.0.1:14550')
cap = cv2.VideoCapture(0)
cap.set(cv2.CAP_PROP_FRAME_WIDTH, 320)
cap.set(cv2.CAP_PROP_FRAME_HEIGHT, 240)

while True:
    ret, frame = cap.read()
    if not ret: continue
    img = cv2.resize(frame, (300, 300))
    img = np.expand_dims(img, axis=0).astype(np.uint8)
    interpreter.set_tensor(input_det[0]['index'], img)
    interpreter.invoke()
    scores = interpreter.get_tensor(output_det[2]['index'])[0]
    if any(s > 0.5 for s in scores):
        distances = [65535] * 72  # 65535 = no obstacle
        distances[0] = 200        # front sector = 2m obstacle
        master.mav.obstacle_distance_send(
            0, 0, distances, 0, 50, 400, 5, 0)
```

### 4E — Smart Low Battery RTH (Complete Python Script)

Fully implementable on RPi Zero 2W — pure pymavlink, no CV, minimal CPU (<1% load). Deploy as a
systemd service so it starts automatically on boot. **Voltage thresholds below are for 3S LiPo**
(changed from the original's 2S Li-ion values).

```python
# smart_battery_rth.py — deploy as systemd service
import time, math
from pymavlink import mavutil

master = mavutil.mavlink_connection('udp:127.0.0.1:14550')
master.wait_heartbeat()

SAFETY_MARGIN_SEC = 30   # Extra buffer beyond return time
MIN_RTH_BATT_PCT = 15    # Force RTH if below this %
CRUISE_SPEED_MPS = 4.0   # F450 cruises faster than the micro build — adjust to your tuning
DISCHARGE_WINDOW_SEC = 30
CRITICAL_VOLTAGE = 10.5  # 3S LiPo, 3.5V/cell (was 6.4V for 2S Li-ion)

home_lat = home_lon = None
rth_enabled = True
voltage_history = []

def haversine(lat1,lon1,lat2,lon2):
    R=6371000; p1,p2=map(math.radians,[lat1,lat2])
    dp=math.radians(lat2-lat1); dl=math.radians(lon2-lon1)
    a=math.sin(dp/2)**2+math.cos(p1)*math.cos(p2)*math.sin(dl/2)**2
    return R*2*math.atan2(math.sqrt(a),math.sqrt(1-a))

while True:
    now = time.time()
    batt = master.recv_match(type='BATTERY_STATUS', blocking=False)
    if batt:
        voltage = batt.voltages[0] / 1000.0
        pct = batt.battery_remaining
        voltage_history.append((now, voltage))
        voltage_history = [(t,v) for t,v in voltage_history
                           if now-t <= DISCHARGE_WINDOW_SEC]
    pos = master.recv_match(type='GLOBAL_POSITION_INT', blocking=False)
    rc  = master.recv_match(type='RC_CHANNELS', blocking=False)
    if rc: rth_enabled = rc.chan8_raw > 1700
    hp  = master.recv_match(type='HOME_POSITION', blocking=False)
    if hp and home_lat is None:
        home_lat=hp.latitude/1e7; home_lon=hp.longitude/1e7
    if len(voltage_history) >= 2 and home_lat and pos:
        v_old,v_new = voltage_history[0][1], voltage_history[-1][1]
        dt = voltage_history[-1][0]-voltage_history[0][0]
        rate = (v_old-v_new)/dt if dt>0 else 0
        remaining = (voltage-CRITICAL_VOLTAGE)/rate if rate>0 else 999
        dist = haversine(pos.lat/1e7, pos.lon/1e7, home_lat, home_lon)
        return_t = (pos.relative_alt/1000/2.0) + dist/CRUISE_SPEED_MPS
        if rth_enabled and (remaining<=(return_t+SAFETY_MARGIN_SEC) or pct<MIN_RTH_BATT_PCT):
            print(f'SMART RTH: {remaining:.0f}s left, need {return_t:.0f}s')
            master.set_mode('RTL')
    time.sleep(2)
```

### 4F — Hand Landing (Combined CV + IMU)

Both CV palm detection AND IMU upward-force confirmation are required before disarm. Either
alone is insufficient for safety. GitHub: https://github.com/google-ai-edge/mediapipe

> **Note for this build:** at ~1.1–1.2kg AUW with 10" props, hand landing carries materially
> more risk than the original 180g micro build. Prop guards (Section 1, Section 5) are
> **mandatory**, not optional, before testing this feature.

```python
# hand_landing.py — requires: pip3 install mediapipe opencv-python
import cv2, time, threading
from pymavlink import mavutil
import mediapipe as mp

master = mavutil.mavlink_connection('udp:127.0.0.1:14550')
master.wait_heartbeat()
mp_hands = mp.solutions.hands
hands = mp_hands.Hands(model_complexity=0, max_num_hands=1,
                        min_detection_confidence=0.7)
cap = cv2.VideoCapture(0)
cap.set(cv2.CAP_PROP_FRAME_WIDTH, 320)
cap.set(cv2.CAP_PROP_FRAME_HEIGHT, 240)

IDLE,PALM_DETECTED,DESCENDING,LANDED = 0,1,2,3
state = IDLE; palm_t = None; imu_spike = False

def monitor_imu():
    global imu_spike
    while True:
        msg = master.recv_match(type='RAW_IMU', blocking=True, timeout=0.5)
        if msg:
            az = msg.zacc/1000.0*9.81
            if az > 3.0: imu_spike = True

threading.Thread(target=monitor_imu, daemon=True).start()

def is_open_palm(hl):
    tips=[8,12,16,20]; pips=[6,10,14,18]
    return all(hl.landmark[t].y < hl.landmark[p].y for t,p in zip(tips,pips))

while True:
    ret,frame = cap.read()
    if not ret: continue
    res = hands.process(cv2.cvtColor(frame,cv2.COLOR_BGR2RGB))
    palm = res.multi_hand_landmarks and is_open_palm(res.multi_hand_landmarks[0])
    pos = master.recv_match(type='LOCAL_POSITION_NED', blocking=False)
    alt = abs(pos.z) if pos else 99
    now = time.time()
    if state==IDLE and palm: state=PALM_DETECTED; palm_t=now
    elif state==PALM_DETECTED:
        if not palm: state=IDLE
        elif now-palm_t>=1.5 and alt<2.0:
            master.set_mode('LAND'); state=DESCENDING
    elif state==DESCENDING and imu_spike and alt<0.5:
        master.arducopter_disarm(); state=LANDED
    time.sleep(0.1)
```

### 4G — Auto Takeoff from Hand

```python
# auto_takeoff.py — CH9 switch activates hand takeoff
from pymavlink import mavutil
from pymavlink.dialects.v20 import ardupilotmega as mavlink
import time, statistics

master = mavutil.mavlink_connection('udp:127.0.0.1:14550')
master.wait_heartbeat()
STABLE_SEC = 2.0; STABLE_STD = 0.3; TAKEOFF_ALT = 1.5

def is_stable():
    samples = []
    start = time.time()
    while time.time()-start < STABLE_SEC:
        msg = master.recv_match(type='RAW_IMU', blocking=True, timeout=0.5)
        if msg:
            m = ((msg.xacc**2+msg.yacc**2+msg.zacc**2)**0.5)/1000.0
            samples.append(m)
        time.sleep(0.05)
    return (len(samples)>=10 and statistics.stdev(samples)<STABLE_STD
            and abs(statistics.mean(samples)-9.81)<1.0)

while True:
    rc = master.recv_match(type='RC_CHANNELS', blocking=True, timeout=1)
    if rc and rc.chan9_raw > 1700 and is_stable():
        master.arducopter_arm()
        master.motors_armed_wait()
        master.set_mode('GUIDED')
        time.sleep(1)
        master.mav.command_long_send(
            master.target_system, master.target_component,
            mavlink.MAV_CMD_NAV_TAKEOFF, 0,
            0, 0, 0, 0, 0, 0, TAKEOFF_ALT)
        break
    time.sleep(0.1)
```

> **Caution:** hand-launching a ~1.1kg quad with 10" props is materially more dangerous than the
> original 180g build. Confirm `is_stable()` margins on the bench and always launch with prop
> guards fitted and arms extended away from the body.

### 4H — Gesture Control

**HONEST ASSESSMENT:** MediaPipe Hands lite model on RPi Zero 2W runs at 5–8 FPS at 320×240
(125–200ms latency per frame). The 3-second hold requirement compensates for this. Do NOT use
for fast-reaction maneuvers — gesture control is suitable ONLY for mode triggers like takeoff
and land.

| Gesture | Definition | Action |
|---|---|---|
| Open palm (5 fingers extended) | Hold 3 seconds | Auto takeoff from hand |
| Closed fist (0 fingers) | Hold 3 seconds | Hand landing sequence |
| Two fingers pointing up | Index + middle extended, tips above wrist | Altitude +0.5m |
| Two fingers pointing down | Index + middle extended, tips below wrist | Altitude -0.5m |

### 4I — Active Subject Tracking

**ONBOARD vs OFFLOAD:** CSRT tracker (no detection, tracking only) runs at ~8fps onboard RPi
Zero 2W. Full person re-detection every frame is too heavy. Use GPS follow-me as primary, CSRT
as close-range enhancement. For heavy tracking (3D, long range), WiFi-offload detection to a
ground laptop via GStreamer.

```python
# subject_tracking.py — CSRT tracker approach
# GitHub: https://github.com/opencv/opencv
import cv2
from pymavlink import mavutil

master = mavutil.mavlink_connection('udp:127.0.0.1:14550')
master.wait_heartbeat()
master.set_mode('GUIDED')
cap = cv2.VideoCapture(0)
cap.set(cv2.CAP_PROP_FRAME_WIDTH, 320)
cap.set(cv2.CAP_PROP_FRAME_HEIGHT, 240)
FRAME_W,FRAME_H = 320,240
KP_YAW=0.02; KP_PITCH=0.015; MAX_VEL=1.5
tracker = cv2.TrackerCSRT_create()
tracking_active = False; bbox = None

def send_vel(vx,vy,vz=0):
    master.mav.set_position_target_local_ned_send(
        0, master.target_system, master.target_component,
        1, 0b110111000111, 0,0,0, vx,vy,vz, 0,0,0, 0,0)

while True:
    ret,frame = cap.read()
    if not ret: continue
    if tracking_active and bbox is not None:
        ok,bbox = tracker.update(frame)
        if ok:
            bx,by,bw,bh = [int(v) for v in bbox]
            ex = (bx+bw//2) - FRAME_W//2
            ey = (by+bh//2) - FRAME_H//2
            vy = max(-MAX_VEL, min(MAX_VEL, KP_YAW*ex))
            vx = max(-MAX_VEL, min(MAX_VEL, -KP_PITCH*ey))
            send_vel(vx,vy)
        else: send_vel(0,0); tracking_active=False
    import time; time.sleep(0.1)
```

### 4J — Waypoint Mission Upload

```python
# waypoint_mission.py — pymavlink mission upload
# GitHub: https://github.com/ArduPilot/pymavlink
from pymavlink import mavutil
from pymavlink.dialects.v20 import ardupilotmega as mavlink
import time

master = mavutil.mavlink_connection('udp:127.0.0.1:14550')
master.wait_heartbeat()

# Waypoints: (lat_decimal, lon_decimal, alt_meters)
# Example: 500m square around IITH campus
WAYPOINTS = [
    (17.3850, 78.4867, 10),  # Takeoff
    (17.3855, 78.4867, 10),  # WP1
    (17.3855, 78.4875, 10),  # WP2
    (17.3850, 78.4875, 10),  # WP3
    (17.3850, 78.4867, 10),  # Return
]

master.mav.mission_clear_all_send(master.target_system,master.target_component)
time.sleep(0.5)
n = len(WAYPOINTS)
master.mav.mission_count_send(master.target_system,master.target_component,
                               n,mavlink.MAV_MISSION_TYPE_MISSION)
for i in range(n):
    msg=master.recv_match(type=['MISSION_REQUEST','MISSION_REQUEST_INT'],
                          blocking=True,timeout=5)
    if not msg: break
    lat,lon,alt=WAYPOINTS[i]
    cmd = mavlink.MAV_CMD_NAV_TAKEOFF if i==0 else mavlink.MAV_CMD_NAV_WAYPOINT
    master.mav.mission_item_int_send(
        master.target_system,master.target_component,
        i,mavlink.MAV_FRAME_GLOBAL_RELATIVE_ALT_INT,cmd,
        0,1, 0,2,0,float('nan'),
        int(lat*1e7),int(lon*1e7),alt)
ack=master.recv_match(type='MISSION_ACK',blocking=True,timeout=5)
print('Upload OK' if ack and ack.type==0 else 'Upload FAILED')
```

### 4K — Crash Detection

```python
# crash_detection.py — monitor for tumble or hard landing
import math, time
from pymavlink import mavutil
from pymavlink.dialects.v20 import ardupilotmega as mavlink

master = mavutil.mavlink_connection('udp:127.0.0.1:14550')
master.wait_heartbeat()

MAX_RATE_DEG_S = 400   # deg/s — crash threshold
TUMBLE_RATE = 720      # deg/s — mid-air tumble
ALT_LOW_M = 1.0        # Only crash-disarm below this altitude
CONFIRM_FRAMES = 3     # 3 consecutive frames at 20Hz = 150ms
crash_votes = 0

while True:
    att = master.recv_match(type='ATTITUDE', blocking=True, timeout=0.5)
    if not att: continue
    max_r = max(abs(math.degrees(att.rollspeed)),
               abs(math.degrees(att.pitchspeed)),
               abs(math.degrees(att.yawspeed)))
    pos = master.recv_match(type='LOCAL_POSITION_NED', blocking=False)
    alt = abs(pos.z) if pos else 99
    hb  = master.recv_match(type='HEARTBEAT', blocking=False)
    armed = hb and (hb.base_mode & mavlink.MAV_MODE_FLAG_SAFETY_ARMED)
    crash = armed and max_r>MAX_RATE_DEG_S and alt<ALT_LOW_M
    tumble= armed and max_r>TUMBLE_RATE and alt>2.0
    if crash or tumble:
        crash_votes += 1
        if crash_votes >= CONFIRM_FRAMES:
            print(f'CRASH DETECTED: {max_r:.0f} deg/s, alt {alt:.1f}m')
            master.arducopter_disarm()
            crash_votes=0; time.sleep(2)
    else: crash_votes=max(0,crash_votes-1)
    time.sleep(0.05)
```

### 4L — Headless Mode / 4M — EIS / 4N — Gimbal

**4L: Headless Mode (ArduPilot Simple Mode)**

```
# CH6 switch → ArduPilot Simple Mode
RC6_OPTION = 9   # Simple Mode (directions relative to home heading)
RC6_OPTION = 10  # Super Simple Mode (relative to current GPS position)
# Note: requires GPS lock. Useless indoors.
```

**4M: EIS — Post-Processing (RPi Zero 2W cannot do real-time EIS)**

```bash
# Post-processing on laptop using FFmpeg + vid.stab
# GitHub: https://github.com/georgmartius/vid.stab
# GitHub: https://github.com/abhiTronix/vidgear

# Step 1: Record raw on RPi Zero 2W
rpicam-vid -o /tmp/raw.h264 --width 1920 --height 1080 -t 0

# Step 2: Pass 1 — detect motion
ffmpeg -i raw.mp4 -vf vidstabdetect=shakiness=5:accuracy=15:result=t.trf -f null -

# Step 3: Pass 2 — stabilize
ffmpeg -i raw.mp4 -vf vidstabtransform=smoothing=30:input=t.trf,unsharp=5:5:0.8:3:3:0.4 stabilized.mp4
```

**4N: Lightweight Gimbal — Servo Tilt Mount**

| Option | Weight | INR | Verdict |
|---|---|---|---|
| Single-axis brushless gimbal (generic) | 35–45g | ₹2,500–4,000 | Now affordable within budget given AUW headroom — optional upgrade |
| MG90S servo + 3D printed tilt bracket | 13g (9g servo + 4g print) | ₹200 | Best cost/weight ratio — tilt-only stabilization |
| Software EIS only (no hardware) | 0g | ₹0 | Use for first build; add servo later |

> Unlike the original sub-240g build where even a 35g brushless gimbal would have consumed
> ~20% of the entire weight budget, this F450 build (1,191g AUW, TWR 2.7:1) easily absorbs a
> 35–45g single-axis gimbal if desired — it's a straightforward future upgrade, not a weight
> emergency.

### 4O — Phone Connectivity (NEW — additive to original guide)

The original guide used 2.4GHz ELRS (control) + 5.8GHz analog (FPV video). This build keeps both
unchanged and **adds a third link**: the RPi Zero 2W's onboard 2.4GHz WiFi, used for phone
telemetry/preview. This is independent of the flight-critical ELRS link.

**1. Telemetry to phone (QGroundControl mobile app, Android/iOS):**

```bash
mavproxy.py --master=/dev/serial0 --baudrate=921600 \
  --out udp:127.0.0.1:14550 \
  --out udp:127.0.0.1:14551 \
  --out udpbcast:192.168.4.255:14550   # phone on RPi's WiFi subnet
```

QGroundControl on the phone auto-connects to UDP 14550 — full telemetry, maps, parameter access,
and mission planning from the phone.

**2. Live video preview to phone (browser, no app needed):**

```bash
# On RPi — MJPEG stream from CV camera
rpicam-vid -t 0 --width 640 --height 480 --inline -o - | \
  ffmpeg -i - -f mjpeg -q 5 http://0.0.0.0:8090/stream.mjpg
```

Phone browser → `http://<rpi-ip>:8090/stream.mjpg`. This is a **secondary, high-latency
(~300–500ms) digital preview** — not for flying, only for framing/CV debugging/ground monitoring.
The 5.8GHz analog feed remains the real-time FPV link for actual flying.

**3. RPi WiFi mode:** Set RPi Zero 2W as a WiFi **access point** (hostapd) for field use with no
internet, or join the pilot's phone hotspot for home-network testing — config-only, no extra
hardware.

**4. 2.4GHz coexistence:** ELRS (2.4GHz, frequency-hopping) and RPi WiFi (2.4GHz) sharing
spectrum on the same airframe is standard FPV-community practice and works reliably — ELRS's hop
sequence and retransmission tolerate WiFi collisions. Keep the ELRS antenna and RPi WiFi antenna
on opposite arms to minimize near-field desense.

---

## Section 5: Frame and Mechanical Design

| Component | Mounting Position | Reason |
|---|---|---|
| Flight controller (bare, no ESC) | Center plate, on soft-mount grommets | CG center, vibration isolation, shortest wiring to all 4 ESCs |
| 4× 30A ESCs | One per arm, near motor, heatshrink-covered | Shorter motor phase wires, easier per-arm troubleshooting |
| Battery (3S 5000mAh) | Bottom plate, under center, Velcro + safety strap | Lowers CG, quick swap between flights |
| RPi Zero 2W + CV camera | Front top plate, forward-facing | Forward CV view, short/clean CSI routing |
| GPS + compass (Matek M8Q-5883) | Mast, 100–150mm above center plate | Clear of ESC/motor EMI — taller mast than original's 30mm because per-motor current is ~10× higher |
| Optical flow + ToF (Matek 3901-L0X) | Bottom center, downward-facing | Must face down, unobstructed by battery or landing legs |
| FPV camera + 5.8GHz VTX (TS5828) | Front nose, 20–30° tilt up | Forward FPV viewing angle; VTX antenna positioned clear of GPS mast and RPi WiFi antenna |
| ELRS receiver | Rear arm, antenna perpendicular to frame | Maximum separation from VTX and RPi WiFi antennas |
| Prop guards ×4 (10", TPU) | Bolted to arm tips | Mandatory for hand-landing/gesture-control testing — 10" props at ~9,000 RPM are dangerous |

### CV Camera Position Conflict (carried over from original)

Gesture/tracking needs horizontal FOV; hand landing needs downward view. Best compromise: mount
at -15° (works for both), or use the MG90S servo tilt mount (Section 4N, 13g) for switchable
angle, activated by the same switch as hand-landing mode.

### Vibration Damping (Critical — more important at this scale)

Install the FC on soft-mount grommets — **never direct-mount**. At ~15A per-motor current and
10" props, vibration amplitude is significantly higher than the original micro build. Mount the
RPi Zero 2W on a 3D-printed TPU flex tray (Shore 95A absorbs vibration). Do NOT use silicone gel
between FC and arms — causes PID oscillation.

### Thermal Management for RPi Zero 2W

BCM2710 throttles at 80°C. Mitigation (unchanged from original): 10×10mm copper heatsink on
BCM2710 (2g, ₹50), drill 4mm ventilation holes above the RPi on the top deck, or use an open
honeycomb-lattice top deck (3D print at 20% infill). At F450 scale there is room for active
cooling (a small 5V fan, ~3g, ~₹100) as a future upgrade if Indian summer ambient temperatures
push past 35°C during sustained CV processing.

### Propeller Guards (Mandatory for Hand Landing — Updated for 10" Props)

Print in TPU Shore 95A at 30% infill. TPU flexes on impact without shattering. Total weight:
~35g for all 4 guards (vs. ~12g for the original's 2.5" guards). Guard spec: 4mm clearance from
prop tip, 3mm wall thickness, M3 mount holes matching the F450 arm standoff pattern. Bare 10"
props at ~9,000 RPM cause serious lacerations — guards are **non-negotiable** for any feature
that brings hands near the airframe (hand landing, auto takeoff from hand, gesture control).

### Carbon Fibre vs 3D Print Decision

| Material | Weight | Strength | Cost | Best Use |
|---|---|---|---|---|
| F450 glass-fibre (stock frame) | Standard | Good | ₹600 (included in BOM) | Frame base, arms — main structural |
| F450 carbon-fibre arm upgrade | ~40–60g lighter | Higher | +₹400–800 | Optional — only if vibration/flex becomes an issue |
| PETG printed (top deck) | Medium | Good | ₹50–100 | RPi tray, camera mounts, antenna mounts |
| TPU printed (guards, dampers) | Medium | Flexible | ₹100–200 (10" guard set) | Prop guards, vibration mounts |

---

## Section 6: Complete Wiring Guide

### Drone Wiring — Pin-by-Pin

| From | To | Signal / Pins | Wire Gauge | Voltage | Critical Notes |
|---|---|---|---|---|---|
| Battery XT60 | F450 frame PDB power pads | Power + GND | 14–16 AWG | 12.6V max 3S | **XT60, not XT30** — current draw (~15A hover, ~40A peak) exceeds XT30 rating. Confirm F450 PCB has bulk capacitance, or add a 470µF 35V electrolytic cap across the PDB pads before first power-on |
| F450 PDB | ESC ×4 (BAT+/−) | Power + GND | 16 AWG | 12.6V max 3S | Most F450 PCB frames distribute power to all 4 arms — verify continuity before connecting ESCs |
| ESC ×4 | Motors ×4 (3-phase) | 3-phase AC | 20 AWG | PWM | Twist motor wires to reduce EMI. Keep under 100mm length |
| ESC signal ×4 | FC motor outputs M1–M4 | PWM/DShot signal + GND | 26 AWG | 3.3–5V | 4 individual signal wires (vs. one AIO ribbon in original) — label each during installation |
| ELRS receiver | FC UART2 (RX→TX, TX→RX) | 4 wires: RX, TX, 5V, GND | 28 AWG | 3.3–5V | Set SERIAL2_PROTOCOL=23, SERIAL2_BAUD=416 in ArduPilot — unchanged from original |
| GPS Matek M8Q | FC UART3 + I2C | RX, TX, SCL, SDA, 5V, GND | 28 AWG | 5V | UART for NMEA GPS data; I2C for QMC5883 compass — unchanged, but routed up the taller 100–150mm mast |
| FPV camera | TS5828 VTX video input | Video, 5V, GND | 28 AWG | 5V | Keep video cable under 100mm — longer = more noise |
| Matek 3901-L0X | FC SPI/UART + I2C | Flow via UART; ToF via I2C | 28 AWG | 3.3V | Mount downward-facing, center of frame, unobstructed |
| 5V BEC (2A) | Battery XT60 tap (VIN) | BAT+, GND | 18 AWG | 12.6V in → 5V out | Higher current BEC than original (2A vs 500mA) — RPi + CV + GPS + VTX combined draw is higher. Test 5V output with multimeter before connecting RPi |

### Companion Computer — RPi Zero 2W Wiring (unchanged from original)

| From | To (RPi GPIO) | Pin Number | Purpose | Notes |
|---|---|---|---|---|
| 5V BEC output | 5V (GPIO header) | Pin 2 or 4 | Power RPi Zero 2W | MUST use dedicated BEC — NEVER power from FC 5V rail |
| GND | GND | Pin 6 | Common ground | Shared ground with FC essential |
| FC UART1 TX | GPIO15 (UART RX) | Pin 10 | MAVLink FC→RPi | 3.3V logic — direct connection safe |
| FC UART1 RX | GPIO14 (UART TX) | Pin 8 | MAVLink RPi→FC | 3.3V logic — direct connection safe |
| RPi Camera Module 3 | CSI connector | 22-pin flat | CV camera feed (CSI) | Use 150mm ribbon, route away from motor wires and ESCs |
| VL53L1X (if used standalone) | I2C: GPIO2(SDA), GPIO3(SCL) | Pins 3, 5 | Extra ranging for hand landing | 3.3V; add 4.7kΩ pull-ups if wire > 100mm |

### EMI Warning (heightened at this power level)

Keep the CSI ribbon cable and GPS/compass wiring physically separated from ESC power pads and
motor phase wires. At ~10A per motor (vs. ~1A in the original build), switching-current EMI is
substantially stronger. Fold and secure the ribbon with non-conductive nylon ties, and route it
along the opposite side of the frame from the ESC wiring loom where possible.

---

## Section 7: Custom ELRS Transmitter Build

**Unchanged from the original guide** — the transmitter is a separate handheld unit with its own
weight budget (was never constrained by the drone's 240g limit), so the A2212/F450 class change
has zero impact here. Reuse this design as-is.

### 7A — Hardware BOM

| Component | Model | Wt (g) | INR | Notes |
|---|---|---|---|---|
| Microcontroller | ESP32-S3 DevKit-C | 10 | ₹450 | Dual-core 240MHz, enough GPIOs for all channels + OLED + ELRS |
| ELRS TX module | SX1280 LoRa module + SMA antenna | 8 | ₹600 | Flash ELRS TX firmware to ESP32+SX1280 combo — lighter than pre-built module |
| ELRS TX alt. | HappyModel ES24TX Pro (2.4GHz) | 15 | ₹2,200 | Pre-built option — heavier but easier |
| Joysticks ×2 | Alps RKJXV Hall-effect (or PS2 thumbstick) | 20 total | ₹600 | Hall-effect versions for longevity; PS2 thumbstick adequate for DIY |
| Toggle switches ×8 | MTS-102 SPDT mini toggle (6mm) | 16 total | ₹200 | For: Arm, Mode, RTH, Smart Batt, Hand Landing, Gesture, Headless, E-Stop |
| OLED display | SSD1306 0.96" 128×64 I2C | 4 | ₹180 | Shows: batt%, GPS dist, flight timer, active mode |
| Battery | Samsung 21700 5000mAh 1S Li-ion | 70 | ₹800 | USB-C charging via TP4056 module |
| TP4056 charger | TP4056 with protection (USB-C) | 2 | ₹60 | Battery protection circuit included |
| 3D printed enclosure | Custom Mode 2 layout, PETG 40% infill | 90 | ₹200 | ~170mm × 120mm × 55mm, SMA antenna exit top-right |
| Misc (wire, connectors) | Various | 10 | ₹100 | |
| **TOTAL TRANSMITTER** | | **~230g** | **₹3,190** | Handheld controller — no weight limit |

### 7B — Transmitter Wiring (ESP32-S3)

| Component | ESP32 GPIO Pin | Notes |
|---|---|---|
| Joystick Left (X — Yaw) | GPIO36 (ADC1_0) | 10kΩ to 3.3V and GND |
| Joystick Left (Y — Throttle) | GPIO39 (ADC1_3) | 10kΩ to 3.3V and GND |
| Joystick Right (X — Roll) | GPIO32 (ADC1_4) | ADC — do not use GPIO34–39 for outputs |
| Joystick Right (Y — Pitch) | GPIO33 (ADC1_5) | ADC |
| Joystick Left (Push button) | GPIO25 (INPUT_PULLUP) | Active LOW |
| Joystick Right (Push button) | GPIO26 | Active LOW |
| CH5 — Arm switch | GPIO13 | SPDT → 3.3V/GND |
| CH6 — Flight Mode (3-pos) | GPIO14 + GPIO15 | Two GPIO pins for 3-position switch |
| CH7 — RTH toggle | GPIO16 | SPDT |
| CH8 — Smart Battery RTH | GPIO17 | SPDT (ON enables smart RTH on RPi) |
| CH9 — Hand Landing mode | GPIO18 | SPDT |
| CH10 — Gesture Control | GPIO19 | SPDT (ON enables gesture detection on RPi) |
| CH11 — Headless Mode | GPIO4 (GPIO21 is TAKEN) | SPDT |
| CH12 — Emergency Stop | GPIO23 | SPDT — use momentary pushbutton |
| OLED SDA | GPIO21 (I2C SDA) | SSD1306 — add 4.7kΩ pull-up to 3.3V |
| OLED SCL | GPIO22 (I2C SCL) | SSD1306 — add 4.7kΩ pull-up to 3.3V |
| ELRS SX1280 UART TX | GPIO1 (UART0 TX) | Connect to SX1280 RX |
| ELRS SX1280 UART RX | GPIO3 (UART0 RX) | Connect to SX1280 TX |

### 7C — Firmware

**RECOMMENDATION:** Custom ESP32 firmware using ExpressLRS TX firmware directly. EdgeTX requires
dedicated STM32 hardware (RadioMaster, Jumper). ESP32+SX1280 with ELRS TX firmware is lighter,
simpler, and purpose-designed for this use case. GitHub: https://github.com/ExpressLRS/ExpressLRS

```cpp
// Channel map:
// CH1  = Roll     (Joystick Right X)
// CH2  = Pitch    (Joystick Right Y)
// CH3  = Throttle (Joystick Left Y — Mode 2)
// CH4  = Yaw      (Joystick Left X)
// CH5  = Arm
// CH6  = Flight Mode (3-pos: 1000µs=Stabilize, 1500µs=AltHold, 2000µs=Loiter)
// CH7  = RTH toggle (HIGH=RTL mode)
// CH8  = Smart Battery RTH ON/OFF
// CH9  = Hand Landing mode
// CH10 = Gesture Control ON/OFF
// CH11 = Headless Mode (Simple Mode)
// CH12 = Emergency Motor Stop (momentary)

// Expo implementation on ESP32 (for cinematic feel):
// float apply_expo(float in, float expo) {
//   return in*(1.0-expo) + (in*in*in)*expo;
// }
// Recommended: roll=0.3, pitch=0.3, yaw=0.2, throttle=0.1

// ELRS bind procedure:
// 1. Power receiver in bind mode (hold bind or power with jumper)
// 2. Set TX to bind mode via ELRS Lua script or configurator
// 3. ELRS auto-binds on first connection

// OLED display (Adafruit SSD1306):
// GitHub: https://github.com/adafruit/Adafruit_SSD1306
// Update rate: 2Hz (don't update every frame)
// Display fields: Batt % | GPS Dist | Flight Timer | Active Mode
```

---

## Section 8: Firmware and Flight Controller Setup

| Criteria | ArduPilot | PX4 | Winner |
|---|---|---|---|
| F411/F405 AIO board support | MATEKF411/MATEKF405 targets — yes | Limited for low-end AIO boards | ArduPilot |
| pymavlink Python integration | Native, 10 years mature | Works but less documented | ArduPilot |
| RPi companion computer | MAVProxy, no ROS needed | uXRCE-DDS (too heavy for RPi Zero) | ArduPilot |
| ELRS CRSF protocol | Built-in SERIAL_PROTOCOL=23 | Built-in | Tie |
| Optical flow support | Built-in, robust parameters | Built-in | Tie |
| India community/documentation | Large community, Hindi forums | Smaller community | ArduPilot |

### Firmware Flashing Steps

```
1. Download Mission Planner: https://github.com/ArduPilot/MissionPlanner/releases/latest
2. Connect FC via USB-C to PC (no battery)
3. Mission Planner → Initial Setup → Install Firmware
   → Select ArduCopter → Pick board MATEKF411 (or MATEKF405, depending on FC purchased)
   → Click Load Firmware → Wait for flash complete
4. Initial parameters:
   FRAME_CLASS = 1 (Quad)
   FRAME_TYPE = 1 (X)
   MOT_SPIN_ARM = 0.10
   MOT_SPIN_MIN = 0.15
5. Run full calibration: Accel → Compass → Radio → ESC → Battery
6. Flight modes (CH6 3-pos switch):
   FLTMODE1 = 0  (Stabilize)
   FLTMODE3 = 2  (AltHold)
   FLTMODE5 = 5  (Loiter)
   FLTMODE6 = 6  (RTL)
```

### ESC Firmware (AM32 — open source, recommended over stock SimonK)

The 30A SimonK ESCs in the BOM combo can be reflashed to **AM32** (open-source, ArduPilot/DShot
friendly) via the BLHeli Configurator hardware interface:

```
GitHub: https://github.com/AlkaMotors/AM32-MultiRotor-ESC-firmware
GitHub: https://github.com/blheli-configurator/blheli-configurator
```

This is optional — stock SimonK firmware works fine with PWM output from ArduPilot — but AM32
enables DShot, telemetry-per-ESC, and bidirectional RPM feedback if `MOT_PWM_TYPE` is later
changed from PWM to DShot300/600.

---

## Section 9: PID and Flight Tuning

**These starting values differ significantly from the original micro-build's PIDs** — the
original guide's gains (e.g. `ATC_RAT_RLL_P = 0.08`) were tuned for a 2.5" prop / 180g airframe
with very high angular acceleration capability. An F450 with 10" props and ~1.1–1.2kg AUW has
much higher rotational inertia and slower-spinning props, so it needs **higher rate-loop gains
and lower acceleration limits** — these values below are close to ArduCopter's stock defaults,
which are themselves tuned around 450-class frames.

| Parameter | Starting Value | Notes |
|---|---|---|
| ATC_RAT_RLL_P | 0.135 | Roll rate P — ArduCopter default for 450-class |
| ATC_RAT_RLL_I | 0.135 | Roll rate I |
| ATC_RAT_RLL_D | 0.0036 | Increase if oscillation appears |
| ATC_RAT_PIT_P | 0.135 | Pitch rate P |
| ATC_RAT_PIT_I | 0.135 | Pitch rate I |
| ATC_RAT_PIT_D | 0.0036 | Pitch rate D |
| ATC_RAT_YAW_P | 0.18 | Yaw P |
| ATC_RAT_YAW_I | 0.018 | Yaw I |
| ATC_RAT_YAW_D | 0.000 | Yaw D — usually 0 |
| ATC_ACCEL_P_MAX | 110000 | Max pitch acceleration — F450 default; larger frame/props tolerate a higher absolute accel limit than the micro build's 50000 before motor saturation |
| ATC_ACCEL_R_MAX | 110000 | Max roll acceleration |
| ATC_ACCEL_Y_MAX | 27000 | Yaw — lower for smooth video |
| WPNAV_SPEED | 500 | 5 m/s cruise — appropriate for F450; original's 300 (3m/s) was tuned for the micro build's lower TWR |
| MOT_SPIN_ARM | 0.10 | Minimum throttle to consider motors "spinning" when armed |
| MOT_SPIN_MIN | 0.15 | Minimum throttle for stable motor control |

### ArduPilot AutoTune (Automatic PID Optimization)

```
# ArduPilot AutoTune — built-in automatic PID tuning
# Requirements: <3 m/s wind, AltHold mode, 30×30m open area

1. Set AUTOTUNE_AXES = 7   (tune all: roll + pitch + yaw)
2. Set AUTOTUNE_AGGR = 0.075  (moderate: 0.05=conservative, 0.1=aggressive)
3. Fly in AltHold mode to ~5m altitude
4. Flip CH6 switch to AUTOTUNE mode
5. Drone will twitch roll/pitch/yaw systematically for 5–15 minutes
6. When complete: flip back to AltHold → SAVE
   Land without saving → DISCARD
7. Review new PIDs in Mission Planner → confirm saved to EEPROM
```

> Always perform first hover in Stabilize mode indoors, 0.3m altitude, before enabling GPS modes
> or running AutoTune — unchanged advice from the original guide, but **more important here**
> given the higher kinetic energy of a ~1.1kg airframe vs. the original's 180g.

---

## Section 10: Camera System

| Camera | Model | Weight | INR | FOV | Purpose |
|---|---|---|---|---|---|
| FPV (pilot view) | Generic 700TVL Mini analog | 8g | ₹600 | ~120° | Analog FPV to TS5828 VTX → 5.8GHz goggles/monitor |
| FPV alt. | RunCam Nano3 | 4g | ₹1,800 | 155° | 1/3" Sony sensor, excellent low-light — upgrade if budget allows |
| CV camera | RPi Camera Module 3 NoIR Wide | 4g | ₹2,200 | 120° | CSI — no USB overhead. 12MP Sony IMX708. Primary for all CV tasks |
| CV camera alt. | OV5647 NoIR v1.3 CSI | 3g | ₹700 | 160° | Older 5MP sensor; adequate for MediaPipe gesture/tracking at 480p |

### Recording Mode Feasibility (unchanged from original — RPi Zero 2W limits are frame-size independent)

| Recording Mode | Feasible on RPi Zero 2W? | Notes |
|---|---|---|
| H.264 record to SD card only | Yes | `rpicam-vid` at 1080p30 — uses hardware encoder, low CPU |
| Record + CV (MediaPipe) | Partial | 720p record + 320p CV stream simultaneously. Use dual camera streams |
| Record + CV + MAVLink all active | Partial | 480p record only. CPU ~80% with all three active |
| Real-time EIS + record | No | Software EIS is post-process only — run on laptop after flight |

### Dual FPV Path (analog real-time + digital CV preview)

This build runs **two independent video paths**, both already covered above:

1. **Analog FPV (5.8GHz, TS5828 + analog FPV cam)** — real-time, <30ms latency, for actual flying
   via goggles/monitor.
2. **Digital CV preview (RPi Cam3 → RPi WiFi → phone browser, Section 4O)** — ~300–500ms latency,
   for ground-station monitoring, framing CV features, and debugging — not for flying.

Keeping these paths separate means a WiFi dropout never affects the pilot's real-time view, and
an analog VTX issue never affects CV/telemetry on the phone.

---

## Section 11: Step-by-Step Build Process

### Drone Build Sequence

| Step | Task | Critical Notes |
|---|---|---|
| 1 | Frame assembly (F450 arms + center plates) | Use thread-locker on all arm screws |
| 2 | Motor installation ×4 (A2212 1000KV) | Loctite 243 on all M3 motor screws. Verify CW/CCW orientation per frame layout |
| 3 | ESC mounting ×4 (one per arm) | Heatshrink-cover each ESC, zip-tie to arm near motor. Route signal+ground wires to center |
| 4 | Flight controller mounting on soft-mount grommets | Center plate. Do NOT overtighten standoffs |
| 5 | Motor-to-ESC phase wire soldering | Phase order correctable in AM32/BLHeli — don't worry about direction now |
| 6 | XT60 battery connector + bulk cap soldering to F450 PDB | Add 470µF 35V cap across PDB pads BEFORE first power-on if frame lacks bulk capacitance |
| 7 | ESC signal wires ×4 → FC motor outputs M1–M4 | Label each wire during installation — 4 separate connections, unlike original's single AIO ribbon |
| 8 | ELRS receiver wiring to FC UART2 | Confirm 3.3V vs 5V on receiver — most accept either |
| 9 | GPS mast fabrication + wiring | Elevate GPS 100–150mm above FC (taller than original's 30mm — higher EMI at this power level). 3D print mast or use CF tube + clamp |
| 10 | FPV camera + TS5828 VTX wiring | Short video cable: <100mm to minimize capacitance noise |
| 11 | Optical flow sensor (bottom mount) | Align PMW3901 axis with drone forward axis. Verify VL53L0X faces down |
| 12 | 5V BEC (2A) installation and test | Test 5.0V output with multimeter before connecting RPi |
| 13 | RPi Zero 2W tray + thermal prep | Apply thermal pad + heatsink to BCM2710 before mounting in tray |
| 14 | RPi Camera Module CSI connection | Handle 22-pin CSI connector gently. Route ribbon clear of motor wires and ESCs |
| 15 | FC UART → RPi GPIO wiring (3 wires) | TX→RX cross, RX→TX cross, GND. Double-check direction |
| 16 | Prop guard installation ×4 (10" TPU) | M3 nylon screws — mandatory before any hand-landing/gesture testing |
| 17 | Final weight audit | Weigh without battery, then with battery. Confirm AUW within ~50g of BOM estimate (~990g or ~1,191g) |
| 18 | ArduPilot firmware flashing | Flash via USB BEFORE connecting battery. Use Mission Planner, MATEKF411/MATEKF405 |
| 19 | Full calibration sequence | Accel → Compass → Radio → ESC → Battery monitor. In this exact order |
| 20 | RPi Zero 2W OS setup | Raspberry Pi OS Lite 64-bit. Disable BT, enable UART, GPU mem = 128MB |
| 21 | MAVLink connection verification | `mavproxy.py` test — verify heartbeat received before any CV scripts |
| 22 | RPi WiFi + QGroundControl phone link setup (Section 4O) | Configure hostapd or join phone hotspot; verify QGC connects via UDP 14550 |
| 23 | CV stack install (each module separately) | Test order: smart_battery_rth → hand_landing → gesture → crash_detection |
| 24 | Pre-flight safety checklist | See Section 13 |
| 25 | First hover test | Stabilize mode only, **prop guards fitted**. Throttle to hover, observe drift. GPS modes AFTER 5+ hovers |

### Transmitter Build Sequence (unchanged from original)

| Step | Task | Notes |
|---|---|---|
| 1 | Print enclosure (PETG, 40% infill, 0.3mm) | Mode 2 layout. Allow 4–6hr print time |
| 2 | Test-fit all components before soldering | Joysticks, switches, OLED, ESP32 — verify fit before any solder |
| 3 | Install joystick gimbals (M2 screws) | Verify full physical travel on both axes before securing |
| 4 | Install 8 toggle switches | Solder signal + GND. Label each switch on panel |
| 5 | Wire ESP32 to joystick ADC pins | 10kΩ pullups to 3.3V on each axis |
| 6 | Wire OLED to I2C (SDA/SCL) | 4.7kΩ pull-ups on both lines |
| 7 | Wire ELRS SX1280 to UART0 | RX/TX cross-connect |
| 8 | Flash ELRS TX firmware via USB | Use ELRS Configurator: github.com/ExpressLRS/ExpressLRS-Configurator |
| 9 | Channel map verification | Move each stick/switch and verify in ELRS Configurator |
| 10 | Bind to drone receiver | Receiver bind mode → TX bind mode → auto-bind on first connection |
| 11 | OLED telemetry verify | Should show batt%, GPS dist, mode label on power-on |
| 12 | Range test | Walk 50m: verify RSSI ≥ −90dBm, no failsafe trigger |

---

## Section 12: Open-Source Project Reference Table

| Project | GitHub URL | Purpose in This Build | License |
|---|---|---|---|
| ArduPilot / ArduCopter | github.com/ArduPilot/ardupilot | Flight controller firmware — all flight modes, failsafes, RTL, Auto | GPLv3 |
| Mission Planner | github.com/ArduPilot/MissionPlanner | FC setup, calibration, parameter config, mission planning (Windows) | GPLv3 |
| QGroundControl | github.com/mavlink/qgroundcontrol | Cross-platform GCS — Linux/Mac/Android/iOS, used for phone telemetry (Section 4O) | GPLv3 |
| MAVProxy | github.com/ArduPilot/MAVProxy | MAVLink router on RPi Zero 2W — enables multi-script + phone access to FC | GPLv3 |
| pymavlink | github.com/ArduPilot/pymavlink | All Python scripts: RTH, battery monitor, takeoff, waypoints | LGPL |
| OpenCV | github.com/opencv/opencv | Camera capture, CSRT tracker, obstacle detection pipeline | Apache 2.0 |
| MediaPipe | github.com/google-ai-edge/mediapipe | Hand landmark detection — gesture control + hand landing palm detect | Apache 2.0 |
| vidgear | github.com/abhiTronix/vidgear | Python EIS post-processing wrapper | Apache 2.0 |
| vid.stab (FFmpeg plugin) | github.com/georgmartius/vid.stab | Post-processing EIS via FFmpeg on laptop | GPLv2 |
| AM32 ESC firmware | github.com/AlkaMotors/AM32-MultiRotor-ESC-firmware | Open-source ESC firmware — alternative to stock SimonK on the 30A ESCs | GPLv3 |
| BLHeli Configurator | github.com/blheli-configurator/blheli-configurator | ESC configuration, calibration, and AM32 flashing | GPLv3 |
| ExpressLRS | github.com/ExpressLRS/ExpressLRS | RC transmitter/receiver protocol firmware (2.4GHz control link) | GPLv3 |
| ELRS Configurator | github.com/ExpressLRS/ExpressLRS-Configurator | Flash and configure ELRS TX and receiver | GPLv3 |
| TensorFlow Lite micro | github.com/tensorflow/tflite-micro | MobileNet SSD obstacle detection inference on RPi Zero 2W | Apache 2.0 |
| Coral test models | github.com/google-coral/test_data | Pre-trained MobileNet SSD TFLite models (COCO dataset) | Apache 2.0 |
| Adafruit SSD1306 | github.com/adafruit/Adafruit_SSD1306 | OLED display driver for custom transmitter | BSD |
| libcamera | github.com/raspberrypi/libcamera | RPi Camera Module 3 driver + rpicam-vid recording tool | LGPL |
| GStreamer | github.com/GStreamer/gstreamer | Video streaming for WiFi offload of heavy CV tasks to laptop | LGPL |

---

## Section 13: Final Summary & Pre-Flight Checklist

### Final BOM Summary

| Component | Model | Wt (g) | INR |
|---|---|---|---|
| Frame | Generic F450 glass-fibre w/ PDB | 280 | ₹600 |
| Motors+ESC+Props ×4 | A2212 1000KV + 30A SimonK ESC + 1045 combo | 360 | ₹3,200 |
| Flight controller | Bare ArduPilot F411/F405 | 10 | ₹1,800 |
| Battery (recommended) | 3S 5000mAh LiPo | 400 | ₹2,500 |
| GPS + compass | Matek M8Q-5883 | 10 | ₹2,500 |
| FPV camera | Generic 700TVL Mini | 8 | ₹600 |
| 5.8GHz VTX | TS5828 600mW | 15 | ₹700 |
| ELRS receiver | BetaFPV SuperP 2.4GHz | 2 | ₹900 |
| RPi Zero 2W | Raspberry Pi Zero 2W | 10 | ₹1,800 |
| CV camera | RPi Camera Module 3 NoIR Wide | 4 | ₹2,200 |
| Optical flow + ToF | Matek 3901-L0X | 3 | ₹1,800 |
| 5V BEC (2A) | Generic step-down | 3 | ₹350 |
| MicroSD | Samsung EVO 32GB A1 | 1 | ₹450 |
| Misc (wiring, standoffs, dampers, prop guards, print) | — | ~85 | ₹1,200 |
| **DRONE TOTAL** | | **~1,191g** | **₹20,600** |

| Transmitter | Model | Wt (g) | INR |
|---|---|---|---|
| MCU | ESP32-S3 DevKit-C | 10 | ₹450 |
| ELRS TX | SX1280 module + SMA | 8 | ₹600 |
| Joysticks ×2 | PS2 / Alps RKJXV | 20 | ₹600 |
| Switches ×8 | MTS-102 SPDT mini | 16 | ₹200 |
| OLED | SSD1306 0.96" 128×64 | 4 | ₹180 |
| Battery | Samsung 21700 5000mAh | 70 | ₹800 |
| Charger | TP4056 USB-C | 2 | ₹60 |
| Enclosure | Custom PETG print | 90 | ₹200 |
| Misc | Wire, connectors | 10 | ₹100 |
| **TX TOTAL** | | **~230g** | **₹3,190** |

| | |
|---|---|
| **Total AUW (drone)** | ~1,191g (5000mAh) / ~991g (2200mAh) |
| **Total Project Cost** | ₹23,790 (5000mAh) / ₹22,590 (2200mAh) |
| **Flight Time** | ~13–14 min (5000mAh) / ~6.5 min (2200mAh) |
| **DGCA Status** | Drone >250g — registration via DigitalSky required (user-handled) |

### Feature Feasibility Summary (unchanged from original — software is frame-independent)

| Feature | Runs Onboard RPi? | Feasibility | Notes |
|---|---|---|---|
| Smart Battery RTH | YES — fully onboard | High | Pure pymavlink, <1% CPU. Always keep active |
| Hand Landing (CV+IMU) | YES — fully onboard | High | MediaPipe Hands lite ~8fps at 320×240. **Prop guards mandatory at this AUW** |
| Auto Takeoff | YES — fully onboard | High | IMU-only, no camera load. Launch with guards fitted |
| Crash Detection | YES — fully onboard | High | Pure MAVLink attitude monitoring, 20Hz |
| Waypoint Mission | YES (ArduPilot AUTO mode) | High | pymavlink upload, FC handles execution |
| Headless Mode | YES (FC, no RPi needed) | High | ArduPilot Simple Mode, GPS required |
| Gesture Control | PARTIAL — 5–8fps | Medium | 150–400ms latency — use 3s hold gestures only |
| Subject Tracking | PARTIAL — CSRT ~8fps | Medium | No detection, tracking-only onboard |
| Obstacle Detection | PARTIAL — 2–4fps MobileNet | Medium | Use ToF for primary distance; CV for classification |
| Active 3D Tracking | NO — WiFi offload required | Low onboard | Ground laptop runs detection, RPi executes velocities |
| Real-time EIS | NO | Not feasible | Post-process with FFmpeg + vid.stab on laptop |
| Gimbal (hardware) | Partial (servo tilt) | Medium | MG90S servo tilt: 13g — now trivial within weight budget |
| Phone telemetry/preview (NEW) | YES — fully onboard | High | RPi WiFi + QGroundControl mobile + MJPEG stream (Section 4O) |

### Complete Pre-Flight Checklist

| Check Item | Method | Pass Criteria |
|---|---|---|
| AUW within ~50g of BOM estimate | Weigh complete drone including battery | ~991g (2200mAh) or ~1,191g (5000mAh) |
| Propellers secure + correct rotation | Visual + wiggle test each prop | No wobble, CW/CCW correct per frame layout |
| Battery voltage ≥ 12.0V | Multimeter or OSD voltage | ≥ 12.0V (3S LiPo full charge = 12.6V) |
| GPS lock ≥ 8 satellites | Mission Planner HUD or OLED on TX | ≥ 8 sats, HDOP < 2.0 |
| RPi Zero 2W boot confirmed | SSH in or wait 30s after power-on | SSH responds or green LED solid |
| MAVLink heartbeat on RPi | mavproxy.py log or script start | Heartbeat message in terminal |
| Smart Battery RTH script active | `systemctl status smart_battery_rth` | Active (running) status |
| ELRS link quality | ELRS telemetry on TX OLED | LQ ≥ 95%, RSSI ≥ −90dBm |
| 5.8GHz FPV video confirmed | Check goggles/monitor before arming | Clear image, correct orientation |
| Phone telemetry link (optional) | QGroundControl on phone | UDP 14550 connected, heartbeat received |
| All switches in safe position | Visual check TX panel | Arm=DISARM, Mode=Stabilize, RTH=OFF, Estop=OFF |
| Prop guards installed (10") | Visual inspection all 4 guards | All 4 guards secure, no cracks in TPU |
| Crash detection script active | `ps aux \| grep crash_detection` | Process running on RPi |
| ESC heat check (first flights) | Touch-test ESCs after bench run | No ESC excessively hot after full-throttle bench test |
| Area clear ≥ 30m radius | Walk the flight area | No people, pets, obstacles in zone |
| DGCA registration valid | DigitalSky portal | Drone registered (>250g — required for this build) |
| DGCA restricted airspace check | DigitalSky app or portal | No restriction at location/altitude |

> **DGCA COMPLIANCE:** Unlike the original sub-240g design, this drone's AUW (~990–1,190g)
> **exceeds the 250g Nano UAS exemption** and requires registration under DGCA RPAS Rules 2021
> (amended 2022) before operation — Micro category (250g–2kg) requires UIN registration via the
> DigitalSky portal. The builder has indicated they will handle this separately. Always verify
> with the DigitalSky portal before each flight session for local NOTAMs and temporary
> restrictions.
