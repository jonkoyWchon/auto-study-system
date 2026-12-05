# Auto Study System

A touchscreen study timer for a Raspberry Pi 5 that uses a webcam and YOLO to
notice when you pick up your phone. It drives an Arduino with a 4-digit
7-segment display, a buzzer and an LED. Time spent distracted is subtracted
from your next break.

This repository is my part of **Auto Study System**, a six-person group
final project for IT 254: implementing the desktop GUI, plus the Arduino
display sketch. It builds on the team's work: Josh K.'s original detection
code, Jonathan N.'s circuit and Arduino code, Leo L.'s break system design,
and Morgan M.'s Raspberry Pi setup (see [Credits](#credits)).

![Studying, session 2 of 4](docs/session.png)

| Distracted: alarm on | Break (shortened by distraction) |
|---|---|
| ![Alarm](docs/alarm.png) | ![Break](docs/break.png) |

## Features

- **Live webcam view** with YOLO boxes and a colored status bar
  (studying / phone overlap / distracted / uncertain)
- **Phone detection:** counts as distracted when a phone overlaps a person for
  5 seconds. The decision is smoothed over the last 3 seconds of frames, so one
  missed detection doesn't reset the timer.
- **Alarm** after 25 seconds of distraction. "Silence alarm" (or the A key)
  snoozes it for another 25 seconds.
- **Study sessions with breaks:** set the number of sessions (e.g. 4 × 25 min).
  After each session a break starts, then the next session starts
  automatically.
- **Break penalty:** break length = set break time − time spent distracted in
  that session (e.g. 5:00 − 1:20 = 3:40). Too distracted means no break.
- **Results** after every session, with totals for the whole run, also saved
  to `study_sessions.csv`
- **Arduino** found automatically over USB serial; shows the countdown,
  distraction time, alarm and an end-of-session tune
- **Touch-friendly** layout for an 800×480 Pi screen; fullscreen mode
- **Keeps working without hardware:** no camera → plain timer; no Arduino →
  GUI only. The same code runs on Windows for testing.

## Hardware

| Part | Notes |
|---|---|
| Raspberry Pi 5 | Runs `study_gui.py` |
| USB webcam | Any UVC webcam |
| Arduino (Uno or similar) | Connected to the Pi by USB |
| TM1637 4-digit display module | A bare 12-pin display also works (see the sketch) |
| Passive piezo buzzer | Active buzzers work too (`BUZZER_ACTIVE 1`) |
| LED + 220 Ω resistor | |

### Arduino wiring

| Arduino pin | Connects to |
|---|---|
| D2 | TM1637 CLK |
| D3 | TM1637 DIO |
| 5V / GND | TM1637 VCC / GND |
| D8 | Buzzer + (buzzer − to GND) |
| A1 | 220 Ω resistor → LED anode (cathode to GND) |

Install the **"TM1637" library by Avishay Orpaz** from the Arduino Library
Manager, then upload `arduino/study_display/study_display.ino`.

**Display:**
- `HI`: powered on, waiting for the Pi
- `MM:SS`: time remaining (`HH:MM` if an hour or more)
- `d 37`: distracted for 37 s
- `donE`: session finished
- `----`: no messages from the Pi for 3 s (buzzer and LED turn off for safety)

**LED:** solid while distracted, blinking during the alarm.

## Setup

### Windows (for testing)

```powershell
pip install opencv-python ultralytics pyserial
python study_gui.py
```

### Raspberry Pi 5

```bash
sudo apt update
sudo apt install -y python3-tk python3-serial python3-opencv python3-numpy
python3 -m venv --system-site-packages .venv
source .venv/bin/activate
pip install ultralytics
sudo usermod -aG dialout $USER   # serial port access; log out and back in
./run_auto_study.sh --fullscreen
```

The YOLO model (`yolo11n.pt`) downloads automatically on the first run.
`AutoStudySystem.desktop` adds a menu shortcut. It assumes the repo is in
`/home/pi/AutoStudySystem`, so edit the paths in it if yours is elsewhere.

## Usage

```
python study_gui.py [--minutes 25] [--break 5] [--sessions 4]
                    [--port COM8 | /dev/ttyACM0] [--camera 0]
                    [--model yolo11n.pt] [--no-camera] [--fullscreen]
```

| Key | Action |
|---|---|
| Space | Start / pause |
| A | Silence alarm |
| F11 / Esc | Fullscreen on / off |
| Ctrl+Q | Quit |

Phone grace time, alarm delay, break length, number of sessions and the camera
can all be changed on the **Settings** tab.

![Settings](docs/settings.png)
![Results](docs/results.png)

## How it works

```
 Background thread                 GUI (main thread)                  Arduino
 ─────────────────                 ─────────────────                  ───────
 webcam → YOLO → is the phone  ──► timer, breaks, sessions,  ──serial──► display,
 overlapping the person?           distraction & alarm logic            buzzer, LED
 (smoothed over the last 3 s)
```

- YOLO runs on its own thread so the GUI never freezes. The GUI only ever shows
  the newest frame.
- Every 0.25 s the Pi sends one line at 9600 baud:

  ```
  <alarm>,<distraction_seconds>,<remaining_seconds>\n      e.g.  0,12,1450
  ```

  The first two fields match the group's original Arduino sketch, which
  ignores the third, so both sketches work with this GUI.

Settings live at the top of `study_gui.py` (model, confidence threshold per
object, delays, smoothing, baud rate).

## Files

| File | What it is |
|---|---|
| `study_gui.py` | The GUI application |
| `arduino/study_display/study_display.ino` | Arduino sketch: display, buzzer, LED |
| `run_auto_study.sh` | Pi launcher (uses `.venv` if present) |
| `AutoStudySystem.desktop` | Pi menu shortcut |
| `requirements.txt` | Python packages |
| `docs/` | Screenshots |

## Known limitations

- The standard YOLO model has no "tablet" class, so tablets are never detected.
- The 4-digit display shows study and break countdowns the same way.
- Detection only checks whether the phone *overlaps* the person, so a phone
  lying on the desk in front of you can count. A pose model could check
  whether it's actually in your hand.
- Detection settings (confidence thresholds, smoothing, delays) may need
  tuning for a different camera angle or lighting.

## Credits

Auto Study System was a group effort by the IT 254 team: **Nathan P., Leo L.,
Josh K., Domnick T., Jonathan N. and Morgan M.** Everyone helped get the full
system up and running when we tested it on the Raspberry Pi.

| Team member | Main contributions |
|---|---|
| **Nathan P.** | Original study system idea (with Leo); implemented the GUI in this repository (study sessions, the break system, results and CSV log, Arduino port handling, detection smoothing, running YOLO in the background) and the display/LED version of the Arduino sketch |
| **Leo L.** | Original study system idea (with Nathan); came up with the break system and laid out how it should work |
| **Josh K.** | Wrote the original detection code before the GUI (`Raspberry_Compatible_Code.py`: phone/person overlap check, confidence threshold per object, distraction and alarm timing), plus tweaks along the way |
| **Jonathan N.** | Hardware: built the circuit and wrote the original Arduino code (`A.S.S_arduino.ino`, including the serial format), which the GUI and display sketch build on |
| **Morgan M.** | Raspberry Pi setup and troubleshooting; got the visual tracker and the YOLO model running on the Pi |
| **Domnick T.** | Team member; helped bring up and test the system on the Pi |

- **AI assistance:** the code and documentation in this repository were
  developed with help from Claude (Anthropic), an AI assistant.
- Libraries: [Ultralytics YOLO](https://github.com/ultralytics/ultralytics),
  [OpenCV](https://opencv.org/), [pySerial](https://github.com/pyserial/pyserial),
  [TM1637 Arduino library](https://github.com/avishorp/TM1637).
