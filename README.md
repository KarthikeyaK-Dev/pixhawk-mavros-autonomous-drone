# pixhawk-mavros-autonomous-drone

> 450 mm autonomous quadcopter built from the frame up — Pixhawk flight controller running PX4, bridged to ROS 2 via MAVROS for GPS waypoint missions and programmable autonomy.

![Status](https://img.shields.io/badge/status-active-success) ![Autopilot](https://img.shields.io/badge/autopilot-PX4-informational) ![Middleware](https://img.shields.io/badge/ROS%202-MAVROS-blue) ![License](https://img.shields.io/badge/license-MIT-green)

Complete DIY autonomous drone — airframe assembly, Pixhawk firmware flash, motor/ESC calibration, GPS + telemetry integration, and ROS 2 ↔ flight-controller bridging via MAVROS. Designed to execute autonomous GPS waypoint missions and accept programmatic flight commands from an off-board computer.

**Demo video:** _Coming soon — [YouTube link placeholder]_

---

## Hardware

| Component | Part |
|---|---|
| Frame | F450 / Q450 quadcopter frame (PCB version) + landing gear |
| Flight controller | Radiolink Pixhawk (running PX4) |
| Motors | Pro-Range DX2306 2400 KV brushless × 4 (2× CW, 2× CCW) |
| ESCs | SimonK 30 A BLDC × 4 |
| Propellers | 5045 3-blade CW + CCW × 4 pairs |
| GPS | Ready-to-Sky BN-880 (GPS + compass) |
| RC | FlySky FS-i6X 2.4 GHz 10-channel + FS-iA10B receiver |
| Battery | 2200 mAh 3S LiPo + XT-60 pigtail |
| Power module | SafeConnect XT-60 + LiPo voltage checker |
| Off-board compute | Raspberry Pi 5 (for MAVROS bridge, optional) |

---

## Software Stack

- **PX4 Autopilot** (flashed on Pixhawk)
- **QGroundControl** — configuration, calibration, mission planning
- **MAVROS** (ROS 2 Jazzy) — MAVLink ↔ ROS 2 bridge
- **ROS 2 Jazzy** — off-board mission node

---

## Architecture

```
┌──────────────┐    2.4 GHz    ┌──────────────┐
│  FlySky RC   ├──────────────►│              │
│  FS-i6X      │               │              │
└──────────────┘               │              │   PWM    ┌──────────┐
                               │   Pixhawk    ├─────────►│  ESC × 4 ├──►Motors
┌──────────────┐    UART       │   (PX4)      │          └──────────┘
│  BN-880 GPS  ├──────────────►│              │
└──────────────┘               │              │
                               └──────┬───────┘
                                      │ MAVLink
                                      │ (USB / UART)
                                      ▼
                               ┌──────────────┐           ┌─────────────────┐
                               │  MAVROS      │◄──ROS 2──►│  Mission node   │
                               │  (Pi 5)      │           │  (GPS waypoints,│
                               └──────────────┘           │   offboard ctrl)│
                                                          └─────────────────┘
```

---

## Features

- [x] Airframe assembly (F450, motor mounts, ESC wiring, prop balancing)
- [x] Pixhawk PX4 firmware flash + QGroundControl setup
- [x] RC transmitter binding + channel mapping
- [x] ESC calibration + motor-direction verification
- [x] GPS + compass calibration (BN-880)
- [x] Flight modes: Stabilized, Altitude, Position, Mission, Return
- [x] Failsafe logic (RC loss, battery low, GPS loss)
- [x] MAVROS ROS 2 bridge bringup
- [x] GPS waypoint mission execution via QGC
- [ ] Off-board mode programmatic control via ROS 2
- [ ] Vision-aided landing (with Jetson perception pipeline)
- [ ] Simulation in Gazebo with PX4 SITL

---

## Configuration

| Parameter | Value |
|---|---|
| Frame class | Quadrotor X |
| Airframe | Generic 450 mm quad |
| ESC protocol | PWM 490 Hz |
| RC protocol | iBus (FlySky) |
| Telemetry | USB + SiK radio |
| Failsafe | RTL on RC loss, Land on battery critical |

---

## Setup

```bash
# 1. Flash PX4 via QGroundControl
# 2. Calibrate sensors (accel, gyro, mag, level horizon, RC, ESC)
# 3. Install MAVROS on Pi 5
sudo apt install ros-jazzy-mavros ros-jazzy-mavros-extras
wget https://raw.githubusercontent.com/mavlink/mavros/ros2/mavros/scripts/install_geographiclib_datasets.sh
sudo bash ./install_geographiclib_datasets.sh

# 4. Connect Pi ↔ Pixhawk over USB (or TELEM2)
ros2 launch mavros px4.launch fcu_url:=/dev/ttyACM0:57600

# 5. Run mission node
ros2 run drone_mission waypoint_mission
```

---

## Safety

- Always arm outdoors on a GPS-fix field
- Preflight checklist: battery voltage, props tight, no loose wiring, RC range test, failsafe verified
- Use prop guards on indoor tests; remove props for bench motor tests
- Maintain VLOS (visual line of sight) during manual flight

---

## Repository Layout

```
pixhawk-mavros-autonomous-drone/
├── src/
│   └── drone_mission/          # ROS 2 mission + offboard control
├── config/
│   ├── px4_airframe_config/    # airframe params snapshot
│   └── qgc_missions/           # saved mission files
├── docs/
│   ├── build_log.md            # assembly notes
│   ├── calibration.md          # sensor calibration procedures
│   └── wiring_diagram.png
└── README.md
```

---

## Author

**Karthikeya Kollu** — AI Engineer @ TAP Innovations, building toward Robotics AI / Edge AI.
- Portfolio: [karthnode.com](https://karthnode.com)
- LinkedIn: [linkedin.com/in/kollukarthikeya](https://linkedin.com/in/kollukarthikeya)
- Email: imkarthikeyakollu@gmail.com

---

## License

MIT
