# Fika Ride

**Winner of the [SICK X Atech Buildathon](https://luma.com/rkzruf2v).**

Fika Ride is a push-to-talk walkie-talkie built from two [Atech](https://atech.dev) 14-port boards. The boards talk to each other directly over ESP-NOW, the ESP32's own radio link, so you don't need a router, a phone or a pairing step.

## What it does

- **Push-to-talk voice.** Hold the talk button and speak, and the other board plays your voice about 0.1 s later. A red light shows while you talk and a green light while you hear.
- **Link quality on screen.** Signal strength in three tiers: **GOOD** (green), **MEDIUM** (yellow) and **BAD** (red). The screen also shows the dBm reading and a rough distance, and switches to NO LINK when the other board goes quiet.
- **Send a Christmas song.** Pick *Jingle Bells*, *We Wish You a Merry Christmas* or *Silent Night* in the menu. The song button plays it on the other board, and a second press stops it.
- **Knob menu.** Turn the knob to move and press it to select. The menu holds the volume setting and the song choice.

## Hardware

Both boards use the same layout and run the same firmware.

![One Fika Ride board in the Atech 3D board view, with each module in its port](docs/board.png)

| Port | Module | Job |
|---|---|---|
| 1–2 | Microphone | Voice in |
| 3 | Button | Push to talk |
| 4 | Light grid | Red while you talk |
| 5–6 | Rotary knob | Menu: turn to move, press to select |
| 7 | Button | Send or stop a song |
| 9 | Light grid | Green while you hear |
| 10–11 | Speaker | Voice and songs out |
| 13–14 | Screen | Link quality, volume, menu |

Port 8 is the USB-C jack, and slot 12 is the Restart button.

## Build and flash

You need Python 3 and the Atech SDK:

```bash
pip install atech
atech validate walkie
atech upload walkie --port <port>   # once per board; `atech ports` lists them
atech monitor                       # optional: events from a board on USB
```

The first build downloads the ESP32 toolchain, about 2.4 GB.

## How it works

Every packet is an ESP-NOW broadcast. The first two bytes say what kind of packet it is:

| Packet | Size | Contents | Sent |
|---|---|---|---|
| Audio | 242 B | `0x57A7` + 120 samples of 16-bit, 8 kHz voice | About 67 per second while talking |
| Ping | 2 B | `0x5049` | Every 0.5 s, so link quality is always measured |
| Song | 6 B | `0x4A42` + press number + song number | Twice per press; the press number filters out the repeat |

- **Sending.** The microphone records at 16 kHz. The firmware halves that to 8 kHz, removes the DC offset, applies gain and sends 120 samples per packet.
- **Receiving.** Incoming audio collects in a 0.5 s buffer. Playback starts once 100 ms has built up, and the audio is converted back to 16 kHz for the speaker. A board ignores incoming audio while its own talk button is held.
- **Signal strength.** ESP-NOW's receive callback reports no RSSI in this core, so the firmware also watches the raw radio frames and takes the RSSI from those. It then smooths the reading and sorts it into tiers: −67 dBm or stronger is GOOD, −67 to −80 dBm is MEDIUM, and weaker is BAD.

All of the code is in [`walkie/project.yaml`](walkie/project.yaml).

## Team

- [gAgAn-Adhikari](https://github.com/gAgAn-Adhikari)
- [candiceweijia](https://github.com/candiceweijia)
- [roxdotcom](https://github.com/roxdotcom)
- [gcgc321](https://github.com/gcgc321)
