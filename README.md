![boltpilot](https://i.imgur.com/azNrGqZ.gif)

# boltpilot — 2020 Chevrolet Bolt EV (non-ACC) on comma EON Gold

A community fork of [openpilot](http://github.com/commaai/openpilot) 0.8.14, tuned for one specific legacy setup: a **2020 Chevrolet Bolt EV Premier without Adaptive Cruise Control**, driven through a **comma EON Gold**, a **black panda**, a **GM/Bolt giraffe harness**, and a **BearTech Gen1 Bolt Pedal** (comma-pedal gas interceptor).

It provides lateral (lane centering) and longitudinal (speed / follow) control. Longitudinal control is done through the gas-pedal interceptor — not the stock ACC, which this car does not have.

> This is an experimental application for research and development. It is not a product and carries no warranty, expressed or implied. Use at your own risk.

## Table of Contents
- [What this fork is](#what-this-fork-is)
- [Hardware](#hardware)
- [What's implemented](#whats-implemented)
- [Repository layout](#repository-layout)
- [Installation & flashing](#installation--flashing)
- [Setup & usage](#setup--usage)
- [Tuning notes](#tuning-notes)
- [Acknowledgments](#acknowledgments)
- [What is openpilot?](#what-is-openpilot)
- [Community and Contributing](#community-and-contributing)
- [User Data and comma Account](#user-data-and-comma-account)
- [Safety and Testing](#safety-and-testing)
- [Directory Structure](#directory-structure)
- [Licensing](#licensing)

---

## What this fork is

This repository is a fork of the legacy **Bolt EV** openpilot port, pinned to the **comma EON Gold** (not the comma three). It is based on the `comma2_Eon_Good` branch of `ds5ajd/ds5ajd_bolt` (commit `fd13cb6b`), which is itself descended from [jc01rho's Bolt EV fork](https://github.com/jc01rho-openpilot-BoltEV2019-KoKr/boltpilot) on [neokii's Hyundai-Kia base](https://github.com/neokii/openpilot).

The car supported by this build is the **2020 Chevrolet Bolt EV Premier without ACC**. Lateral control works through the car's electric power steering (LKA torque). Longitudinal control works through the **Comma Pedal** gas-pedal interceptor.

## Hardware

| Component | Used here |
| --- | --- |
| Device | comma **EON Gold** |
| CAN interface | **black panda** (clone) |
| Harness | custom **GM/Bolt giraffe harness** |
| Longitudinal | **BearTech Gen1 Bolt Pedal** (comma-pedal gas interceptor) |

The panda-to-EON link is plain USB CDC-serial (CAN frames); a standard USB 2.0 data cable is sufficient. Use a short cable with adequate power conductors — the EON draws ~3 W steady and spikes past 10 W, and voltage drop across a thin cable is the usual cause of brownouts/reboots.

## What's implemented

- **Lateral (lane centering)** — electric power steering via LKA torque. Steering control is selectable in settings: `TORQUE` (default), `PID`, `LQR`, or `INDI`.
- **Longitudinal (speed)** — gas-pedal interceptor (`CommaPedal`). Enabled by the **Use Comma Pedal** toggle, which sets the `CommaPedal` parameter. It is read at startup, so reboot after changing it.
- **Curve slowing** — `SccSmoother` caps the target speed for upcoming curves. The smoothing bug (instant cap snap when `LongControlEnabled=0`) is fixed in PR #1 (branch `tune/scc-max-speed-smoothing`).
- **Car following** — vision-only (radarless). The GM radar parser is disabled, so the lead comes from the model's vision output rather than fused radar. It is therefore less reliable than radar and cannot anticipate lead deceleration.

## Repository layout

| Branch / tag | Purpose |
| --- | --- |
| `build` | Main project branch (this README + vendor source `fd13cb6b`) |
| `tune/scc-max-speed-smoothing` | Curve-slowing smoothing fix (PR #1) |
| `vendor/fd13cb6b` | Provenance tag for the vendor baseline |
| `backup/opgm-af25ebb9` | Backup tag for the prior OPGM content |

Upstream lineage: `ds5ajd/ds5ajd_bolt` @ `fd13cb6b` (`comma2_Eon_Good`), descended from `jc01rho`'s Bolt EV fork on `neokii`'s Hyundai-Kia base.

## Installation & flashing

This is an **EON Gold** (legacy) build. To install from this fork, SSH into the device and clone the `build` branch into `/data/openpilot`, then reboot:

```bash
ssh comma@<eon-ip>
cd /data
rm -rf openpilot
git clone -b build https://github.com/greasegum/openpilot-Bolt-2020-Eon-Gold.git openpilot
reboot
```

Alternatively, build from source on the device and flash the resulting image.

## Setup & usage

1. Open settings and confirm **Enable openpilot** is on.
2. Under **Vehicle**, enable **Use Comma Pedal**, select **Chevrolet Bolt EV**, and pick the steering control type (`TORQUE`/`PID`/`LQR`/`INDI`).
3. **Reboot** after changing the pedal or steering-control setting — they are read at startup.
4. Drive in **L** (the fork uses the car's regenerative braking to slow).
5. On the first drive, complete the one-time calibration.
6. **Full control** (steer + speed): stock cruise off, press **Set/−**. **Lateral only**: use the stock cruise button.

## Tuning notes

- Curve slowing: `a_y_max`, `sccCurvatureFactor` (live via ntune), `MIN_CURVE_SPEED`, and smoother `kp` in `selfdrive/car/hyundai/scc_smoother.py`.
- Longitudinal feel: pedal map and regen trigger in `selfdrive/car/gm/carcontroller.py`; planner speed PID in `selfdrive/car/gm/interface.py`.
- Lateral authority: `STEER_MAX` in `selfdrive/car/gm/values.py` (currently `300`; the EPS accepts up to ~`409`, with `384` reported as a good value) and `max_lat_accel` in `selfdrive/car/gm/interface.py`.

## Acknowledgments

- Based on `ds5ajd/ds5ajd_bolt` (`comma2_Eon_Good`).
- Descended from [jc01rho (whrho)](https://github.com/jc01rho-openpilot-BoltEV2019-KoKr)'s Bolt EV fork.
- [Jason Shuler](https://standbacklabs.com/) of Stand Back Labs — GM giraffe, harness, GM Pedal, pedal firmware, and panda coding.
- [neokii](https://github.com/neokii) — Hyundai-Kia base.
- hanabi95 — safety and CAN-bus content.
- BearTechWorkshop — Bolt harness and pedal hardware.
- Hammie K (lat icon) and neokii (screenrecorder).

---

## What is openpilot?

[openpilot](http://github.com/commaai/openpilot) is an open source driver assistance system. Currently, openpilot performs the functions of Adaptive Cruise Control (ACC), Automated Lane Centering (ALC), Forward Collision Warning (FCW) and Lane Departure Warning (LDW) for a growing variety of [supported car makes, models and model years](docs/CARS.md). In addition, while openpilot is engaged, a camera based Driver Monitoring (DM) feature alerts distracted and asleep drivers. See more about [the vehicle integration](docs/INTEGRATION.md) and [limitations](docs/LIMITATIONS.md).

<table>
  <tr>
    <td><a href="https://youtu.be/NmBfgOanCyk" title="Video By Greer Viau"><img src="https://i.imgur.com/1w8c6d2.jpg"></a></td>
    <td><a href="https://youtu.be/VHKyqZ7t8Gw" title="Video By Logan LeGrand"><img src="https://i.imgur.com/LnBucik.jpg"></a></td>
    <td><a href="https://youtu.be/VxiR4iyBruo" title="Video By Charlie Kim"><img src="https://i.imgur.com/4Qoy48c.jpg"></a></td>
    <td><a href="https://youtu.be/-IkImTe1NYE" title="Video By Aragon"><img src="https://i.imgur.com/04VNzPf.jpg"></a></td>
  </tr>
  <tr>
    <td><a href="https://youtu.be/iIUICQkdwFQ" title="Video By Logan LeGrand"><img src="https://i.imgur.com/b1LHQTy.jpg"></a></td>
    <td><a href="https://youtu.be/XOsa0FsVIsg" title="Video By PinoyDrives"><img src="https://i.imgur.com/6FG0Bd8.jpg"></a></td>
    <td><a href="https://youtu.be/bCwcJ98R_Xw" title="Video By JS"><img src="https://i.imgur.com/zO18CbW.jpg"></a></td>
    <td><a href="https://youtu.be/BQ0tF3MTyyc" title="Video By Tsai-Fi"><img src="https://i.imgur.com/eZzelq3.jpg"></a></td>
  </tr>
</table>

## Community and Contributing

openpilot is developed by [comma](https://comma.ai/) and by users like you. We welcome both pull requests and issues on [GitHub](http://github.com/commaai/openpilot). Bug fixes and new car ports are encouraged. Check out [the contributing docs](docs/CONTRIBUTING.md).

Documentation related to openpilot development can be found on [docs.comma.ai](https://docs.comma.ai). Information about running openpilot (e.g. FAQ, fingerprinting, troubleshooting, custom forks, community hardware) should go on the [wiki](https://github.com/commaai/openpilot/wiki).

You can add support for your car by following guides we have written for [Brand](https://blog.comma.ai/how-to-write-a-car-port-for-openpilot/) and [Model](https://blog.comma.ai/openpilot-port-guide-for-toyota-models/) ports. Generally, a car with adaptive cruise control and lane keep assist is a good candidate. [Join our Discord](https://discord.comma.ai) to discuss car ports: most car makes have a dedicated channel.

Want to get paid to work on openpilot? [comma is hiring](https://comma.ai/jobs/).

And [follow us on Twitter](https://twitter.com/comma_ai).

## User Data and comma Account

By default, openpilot uploads the driving data to comma.ai's servers. You can also access your data through [comma connect](https://connect.comma.ai/). We use your data to train better models and improve openpilot for everyone.

openpilot is open source software: the user is free to disable data collection if they wish to do so.

openpilot logs the road facing cameras, CAN, GPS, IMU, magnetometer, thermal sensors, crashes, and operating system logs.
The driver facing camera is only logged if you explicitly opt-in in settings. The microphone is not recorded.

By using openpilot, you agree to [our Privacy Policy](https://comma.ai/privacy). You understand that use of this software or its related services will generate certain types of user data, which may be logged and stored at the sole discretion of comma. By accepting this agreement, you grant an irrevocable, perpetual, worldwide right to comma for the use of this data.

## Safety and Testing

* openpilot observes ISO26262 guidelines, see [SAFETY.md](docs/SAFETY.md) for more details.
* openpilot has software in the loop [tests](.github/workflows/selfdrive_tests.yaml) that run on every commit.
* The code enforcing the safety model lives in panda and is written in C, see [code rigor](https://github.com/commaai/panda#code-rigor) for more details.
* panda has software in the loop [safety tests](https://github.com/commaai/panda/tree/master/tests/safety).
* Internally, we have a hardware in the loop Jenkins test suite that builds and unit tests the various processes.
* panda has additional hardware in the loop [tests](https://github.com/commaai/panda/blob/master/Jenkinsfile).
* We run the latest openpilot in a testing closet containing 10 comma devices continuously replaying routes.

## Directory Structure
    .
    ├── cereal              # The messaging spec and libs used for all logs
    ├── common              # Library like functionality we've developed here
    ├── docs                # Documentation
    ├── opendbc             # Files showing how to interpret data from cars
    ├── panda               # Code used to communicate on CAN
    ├── third_party         # External libraries
    ├── pyextra             # Extra python packages
    └── system              # Generic services
        ├── logcatd         # systemd journal as a service
        └── proclogd        # Logs information from /proc
    └── selfdrive           # Code needed to drive the car
        ├── assets          # Fonts, images, and sounds for UI
        ├── athena          # Allows communication with the app
        ├── boardd          # Daemon to talk to the board
        ├── camerad         # Driver to capture images from the camera sensors
        ├── car             # Car specific code to read states and control actuators
        ├── common          # Shared C/C++ code for the daemons
        ├── controls        # Planning and controls
        ├── debug           # Tools to help you debug and do car ports
        ├── locationd       # Precise localization and vehicle parameter estimation
        ├── loggerd         # Logger and uploader of car data
        ├── modeld          # Driving and monitoring model runners
        ├── proclogd        # Logs information from proc
        ├── sensord         # IMU interface code
        ├── navd            # Turn-by-turn navigation
        ├── test            # Unit tests, system tests, and a car simulator
        └── ui              # The UI

## Licensing

openpilot is released under the MIT license. Some parts of the software are released under other licenses as specified.

Any user of this software shall indemnify and hold harmless Comma.ai, Inc. and its directors, officers, employees, agents, stockholders, affiliates, subcontractors and customers from and against all allegations, claims, actions, suits, demands, damages, liabilities, obligations, losses, settlements, judgments, costs and expenses (including without limitation attorneys’ fees and costs) which arise out of, relate to or result from any use of this software by user.

**THIS IS ALPHA QUALITY SOFTWARE FOR RESEARCH PURPOSES ONLY. THIS IS NOT A PRODUCT.
YOU ARE RESPONSIBLE FOR COMPLYING WITH LOCAL LAWS AND REGULATIONS.
NO WARRANTY EXPRESSED OR IMPLIED.**

---

<img src="https://d1qb2nb5cznatu.cloudfront.net/startups/i/1061157-bc7e9bf3b246ece7322e6ffe653f6af8-medium_jpg.jpg?buster=1458363130" width="75"></img> <img src="https://cdn-images-1.medium.com/max/1600/1*C87EjxGeMPrkTuVRVWVg4w.png" width="225"></img>

[![openpilot tests](https://github.com/commaai/openpilot/workflows/openpilot%20tests/badge.svg?event=push)](https://github.com/commaai/openpilot/actions)
[![Total alerts](https://img.shields.io/lgtm/alerts/g/commaai/openpilot.svg?logo=lgtm&logoWidth=18)](https://lgtm.com/projects/g/commaai/openpilot/alerts/)
[![Language grade: Python](https://img.shields.io/lgtm/grade/python/g/commaai/openpilot.svg?logo=lgtm&logoWidth=18)](https://lgtm.com/projects/g/commaai/openpilot/context:python)
[![Language grade: C/C++](https://img.shields.io/lgtm/grade/cpp/g/commaai/openpilot.svg?logo=lgtm&logoWidth=18)](https://lgtm.com/projects/g/commaai/openpilot/context:cpp)
[![codecov](https://codecov.io/gh/commaai/openpilot/branch/master/graph/badge.svg)](https://codecov.io/gh/commaai/openpilot)
