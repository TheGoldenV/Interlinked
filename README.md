<p align="center">
  <img src="docs/img/banner.png" alt="Interlinked: ESP32 nodes around a car, linked over ESP-NOW" width="100%">
</p>

<p align="center">
  <img alt="ESP32" src="https://img.shields.io/badge/ESP32-S3%20%7C%20WROOM--32-E7352C?logo=espressif&logoColor=white">
  <img alt="ESP-NOW" src="https://img.shields.io/badge/link-ESP--NOW-6E40C9">
  <img alt="BLE" src="https://img.shields.io/badge/apps-Bluetooth%20LE-0082FC?logo=bluetooth&logoColor=white">
  <img alt="CAN" src="https://img.shields.io/badge/CAN-listen--only-F5A623">
  <img alt="LEDs" src="https://img.shields.io/badge/LEDs-WS2812B-FF2D55">
  <img alt="Android Auto" src="https://img.shields.io/badge/Android%20Auto-custom%20app-3DDC84?logo=android&logoColor=white">
</p>

# Interlinked

**Interlinked** is a network of ESP32 boards built into my Hyundai Elantra (CN7). One board listens to the car's CAN bus and broadcasts what the car is doing. The others pick that up over ESP-NOW and turn it into light and sound: ambient strips that follow the drive mode and the music, a rear light bar that knows when cruise control is braking, headlight modes on the high-beam lever, and an external sound node that hums with speed and rpm.

A phone app with its own Android Auto screen ties it all together.

> This repo is a showcase: pictures and diagrams of the system, not the source code.

---

## Wall

<table>
<tr>
<td width="62%" valign="top"><img src="docs/img/aa-car-screen.jpg" alt="Interlinked on the car's Android Auto screen"></td>
<td width="38%" valign="top" rowspan="2"><img src="docs/img/phone-home.jpg" alt="Interlinked phone app home screen"></td>
</tr>
<tr>
<td valign="top"><b>Android Auto, in the car.</b> The car is the menu: tap the hood for Front or VESS, the cabin for the Hub, the trunk for the Rear. Each zone shows its mode and whether it has the CAN link. Scene buttons below set several nodes at once (Music, Flashes, Parked lighting), and Stop all ends everything.<br><br><b>Phone app, parked.</b> Same layout standing up. The car is asleep, so the nodes show offline and the hub is off, and parked lighting waits to start by itself. Tabs for scenes, per-node settings and the app's look.</td>
</tr>
</table>

---

## Where every node lives

<p align="center"><img src="docs/img/system-map.png" alt="Top-down map of the car showing each node and its LED strips" width="100%"></p>

## From the car's bus to light and sound

<p align="center"><img src="docs/img/data-flow-v2.png" alt="Data flow: car CAN to broadcaster to ESP-NOW to the nodes, and BLE to the phone and Android Auto" width="100%"></p>

The car bus is only ever **read**. Nothing in Interlinked transmits on the vehicle network.

---

## What it does

- 🚦 **Reacts to the real car.** Brake lights follow cruise-control braking, not just the pedal. Each drive mode has its own colors, and entering Sport sends a ripple across the windshield and a comet down the console and front doors.
- 🎵 **Music everywhere.** The hub measures the beat once and shares it, so windshield, console, front doors, the Lilith LED and the rear pulse together.
- 🛑 **Hard-braking flash.** The rear bar strobes under heavy braking above a set speed.
- 🏁 **Launch mode.** "Stars" sprinkle when primed and stream from the dash to the armrest on launch.
- 🎰 **Synced light shows.** One command plays a show across every strip, all running on the hub's clock.
- 🔊 **VESS.** An external sound node: an EV-style hum that follows speed and fades out at a set km/h, plus an rpm-driven whine.
- 🅿️ **Parked lighting.** Leave the car with the lights on and the app asks whether to switch to a parked scene.
- 🛡️ **Fail-safe.** Lose the CAN link and every node falls back to safe defaults. Watchdogs reboot a frozen node in seconds.

## Tuning the sound

The sounds were tuned in browser simulators before going into the car.

| Cabin sound, night drive | VESS hum and whine |
|---|---|
| ![Cabin sound simulator](docs/img/cabin-sound-drive.png) | ![VESS sound simulator](docs/img/vess-simulator.png) |
| Pick a drive mode and gear, drive with the stick, and hear the sound react to throttle, braking, cornering and rpm. | A full-throttle pull on a simulated CVT, with speed, rpm, hum and whine levels traced live. |

---

## Hardware at a glance

| Node | Board | Job |
|---|---|---|
| CAN broadcaster | ESP32 + CAN transceiver | reads the car, broadcasts ~20 signals |
| Hub | ESP32 | windshield + 71-LED console strip, music beat, node health |
| Front | ESP32-WROOM-32 | headlight relays, plus the LED in a Diablo Lilith head that replaces the front logo |
| Rear | ESP32-S3-Zero | 168-LED tail / brake bar |
| Front doors ×2 | ESP32-S3-Zero | LED strip in each front door |
| VESS | ESP32 + I²S DAC | external speaker |
| Ambience hub | ESP32-S3-Zero | live car data to the phone |

Related: [Vis](https://github.com/TheGoldenV/Vis), my comma four telemetry and radar overlays for the same car.
