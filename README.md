# Smart Fish Tank

An IoT system that lets me feed the fish, watch them live and check the water
temperature from my phone. It runs on the tank in the University of Rhode
Island's CYPHER Lab: one **Raspberry Pi 5** is the hub, a **3D-printed feeder**
drops a fixed dose of food, one **ESP32** reads the water temperature, and a
second **ESP32** pans the camera. Everything is on one web page, reached over
Tailscale with no port open on the lab router.

Final project for ELE 594 Internet of Things (Fall 2026). The Pi ran for
**31 days without a restart** while feeding once a day on its own.

![Platform](https://img.shields.io/badge/platform-Raspberry%20Pi%205-c7254e)
![Language](https://img.shields.io/badge/python-3.11-3572A5)
![Feeder](https://img.shields.io/badge/feeder-working-2d6a4f)
![ESP32](https://img.shields.io/badge/ESP32%20nodes-working-2d6a4f)

![The tank with the feeder mounted on the back](docs/photos/tank-feeder-mounted.jpg)

*The real thing: LANDEN 60P rimless tank, printed rear cover plate, feeder drum
and 28BYJ-48 motor on the back, Pi power supply on the shelf.*

## Status at a glance

| Piece | State |
|---|---|
| Auto feeder (drum, hopper, ramp inserts, lid, plate, saddle) | **Built and running** on the tank |
| 8 AM automatic feed, daily limit, feed log | **Running**, no double feeds in the log |
| Web page: Feed button, auto-feed switch, temperature, live video | **Running** as a systemd service over Tailscale |
| Temperature node (ESP32 + DS18B20 on a breadboard) | **Built and running**, a reading every 30 s |
| Camera pan mount (ESP32 + second stepper, 3D-printed) | **Built and running**, 5° per tap, ±90° |
| pH and water level sensing | Dropped, see [`esp32/`](esp32/README.md) |
| Dose weight and probe accuracy | Still to be measured, see [Results](#results) |
| Fish-health classifier (ELE 588 project) | Separate course project |

## System overview

```mermaid
flowchart LR
    You["Phone or laptop"] <-->|"Tailscale VPN: web page"| Pi["Raspberry Pi 5 (hub)<br/>web page, 8 AM feed,<br/>live video, temperature log"]
    Pi -->|"GPIO: feed command"| Feeder["Feeder<br/>28BYJ-48 + ULN2003"]
    Camera["Arducam 12 MP camera"] -->|"USB: live video"| Pi
    Pi -->|"USB serial: turn command"| Pan["Pan mount<br/>ESP32 + 28BYJ-48"]
    Temp["Temperature node<br/>ESP32 + DS18B20"] -->|"Wi-Fi, HTTP POST: temperature"| Pi
```

This is IoT Level 5: several nodes report to one coordinator, the Pi. All
decisions are made at the tank and all data stays on the Pi, so there is no
cloud service in the loop. The Pi enforces the feeding limits and checks every
temperature reading, and the pan ESP32 refuses to turn past ±90°.

### 3D layout (early plan)

[![3D layout of the tank, feeder, Pi saddle and ESP32 water node](docs/images/esp32-node-3d.png)](https://mubarizsaeed.github.io/smart-fish-tank/docs/esp32_node_3d.html)

**[Open the interactive version](https://mubarizsaeed.github.io/smart-fish-tank/docs/esp32_node_3d.html)**
(three.js; drag to orbit, toggle water and labels) or open
[`docs/esp32_node_3d.html`](docs/esp32_node_3d.html) locally. I drew this before
building the ESP32 nodes, so it still shows the pH and water level sensors I
later dropped and the older camera mount.

## What it does today

The tank is a LANDEN 60P rimless aquarium (600 × 300 × 360 mm, 6 mm glass,
roughly 16 gallons) stocked with eight cherry barbs. Nobody is in the lab on
weekends and breaks, so I needed to feed the fish, see them and check the water
from anywhere.

- **The hub.** A Raspberry Pi 5 in a printed saddle on the back of the tank
  serves the web page, drives the feeder, streams the camera and stores the
  latest temperature.
- **The feeder.** A drum with a fixed-volume pocket, turned by a 28BYJ-48 geared
  stepper through a ULN2003 driver board. It feeds at 8 AM on its own or when I
  press **Feed**, which asks for a password first.
- **The temperature node.** An ESP32 on a breadboard reads a waterproof DS18B20
  probe and POSTs the temperature to the Pi over Wi-Fi every 30 seconds.
- **The camera.** An Arducam 12 MP USB camera streams at 960 × 540, 12 fps. I
  tap an arrow on the page, the Pi sends a command such as `M 5` over USB
  serial, and a second ESP32 steps the motor that turns the camera.

**About the code here:** this repo has the November version of the feeder and
web page. The final `app.py` (temperature, password, auto-feed switch, pan
control) and the two ESP32 sketches are kept private.

## Hardware

| Item | Detail |
|---|---|
| Tank | LANDEN 60P, 600 × 300 × 360 mm, 6 mm glass, Seachem Tidal 35 filter |
| Fish | 8 cherry barbs (*Puntius titteya*) |
| Water testing | DS18B20 probe for temperature, API freshwater liquid test kit for the rest |
| Hub | Raspberry Pi 5, Raspberry Pi OS Lite 64-bit, booting from a 64 GB USB stick |
| Temperature node | ESP32, waterproof DS18B20 probe, adapter board with pull-up resistor, breadboard |
| Camera | Arducam 12 MP autofocus USB camera (IMX708) |
| Pan mount | ESP32 and a second 28BYJ-48 in a 3D-printed tower that clamps to the desk |
| Feeder motor | 28BYJ-48 5 V geared stepper |
| Driver | ULN2003 breakout board, 6 female-to-female jumpers to the Pi header |
| Printed parts | Cover plate, feeder housing with hopper, drum, end cap, axle pin, saddle, ramp inserts, hopper lid |
| Fasteners | M3 × 12 self-tapping (8), M4 × 10 or M3 × 12 with shim (motor ears, 2), M2.5 × 10 with 5 mm nylon spacers (Pi, 4), M2.5 × 8 (driver, 2) |
| Remote access | SSH and Tailscale (double NAT behind the university network, so only outbound tunnels work) |

### The feeder mechanism

![Section through the feeder: pellets in the hopper, pocket on the drum, drop into the water](docs/images/renders/01-feeder-section-dose-drop.png)

A horizontal cylinder (the drum) sits in a bore inside a printed housing with
one small square pocket cut into its surface. At rest the pocket faces up,
directly under a slot in the hopper, so it stays full of pellets. One feed is
one full rotation: the pocket turns down, dumps its pellets through a chute in
the housing floor and a matching 15 mm hole in the rear cover plate straight
into the water, then continues around and comes back to the top already
refilled. Dose size is set by the pocket volume, so every feed is the same
amount.

![Looking down the hopper: pellets funnelled by the ramp inserts](docs/photos/hopper-pellets-ramps.jpg)

*Looking down the hopper. The two black wedges are the ramp inserts that funnel
pellets onto the 6 × 6 mm pocket instead of letting them get crushed in the
unused part of the slot.*

Key dimensions:

- Drum: 31.2 mm diameter, 48 mm long, 0.4 mm running clearance in the bore.
- Dose pocket: 6 × 6 mm, roughly **0.09 g** of micro pellets per feed. Target
  intake for eight small barbs is 0.15 to 0.3 g per day, so two feeds a day.
- Drop hole in the plate: 15 mm.
- Motor to drum: the 28BYJ-48 shaft plugs directly into a D-shaped slot in the
  drum. The shaft is offset 8 mm from the motor body centre, so the bore sits at
  Z = 26 mm to keep the motor body clear of the plate.
- Cover plate: 420 × 68 × 4 mm PETG, with a step underneath that sits on the
  rear glass and a slot for the heater cord. The whole assembly lifts off the
  tank as a single unit by the plate.

### Mounting

![Pi 5 in the printed saddle with the ULN2003 wired on top](docs/photos/pi-saddle-driver.jpg)

*The feeder Pi in its saddle with the ULN2003 driver screwed to the bridge,
before the saddle went onto the plate.*

![The saddle on the tank with the Pi, driver board and jumper wires labelled](docs/photos/pi-saddle-installed.jpg)

![The cover plate on the tank with the feeder and Pi saddle labelled](docs/photos/feeder-on-tank-labeled.jpg)

*Installed on the tank.*

The rear cover plate closes the open back strip of the rimless tank and doubles
as the feeder mount. The saddle's flat bridge sits on the plate and its tall leg
hangs past the back edge, so the Pi stays behind the glass, out of the water and
the humidity, while the drum sits over open water.

![Assembly on the tank: plate step on the glass, saddle leg hanging behind](docs/images/renders/step9-on-the-tank.png)

### Wiring

![Six jumpers from the driver to the Pi header](docs/images/renders/03-wiring-jumpers.png)

The 28BYJ-48 plugs into the ULN2003 with its own 5-pin JST connector (it only
fits one way). Six jumpers run from the driver to the Pi's 40-pin header:

| Driver pin | Pi physical pin | Signal |
|---|---|---|
| `-` | 6 | GND |
| `+` | 2 | 5 V |
| `IN1` | 11 | GPIO 17 |
| `IN2` | 12 | GPIO 18 |
| `IN3` | 13 | GPIO 27 |
| `IN4` | 15 | GPIO 22 |

Pin 1 is the corner pin at the end of the header away from the USB ports. Even
pins run down the outer row nearest the board edge, odd pins down the inner row.
Swapping `+` and `-` can destroy the driver, so check twice before power. Keep
the Pi off while wiring, then run `feeder/test.py`: it lights each driver
channel in turn, so a wrong wire is obvious before the motor ever moves. If it
buzzes but does not turn, two IN wires are swapped. If nothing happens, check
`+` and `-`.

### 3D-printed parts

![Exploded view of every printed part](docs/images/renders/00-exploded-parts.png)

Drum, housing with fused hopper, end cap, axle pin, saddle, rear cover plate,
two hopper ramp inserts and a hopper lid, all PETG at 0.20 mm. Designed as code
in Zoo KCL, collision-checked with `manifold3d` + `trimesh` before printing
(which caught four real problems before any plastic was used), and printed on
Bambu P1S/H2D and, for the 420 mm plate, an Elegoo Orange Storm Giga.
Dimensions, print orientation, design history and the dose-sizing story are in
[`cad/README.md`](cad/README.md).

## Software

### Feeder control (`feeder/feeder.py`)

Pure `gpiozero`, no extra packages. Runs interactively over SSH on the feeder
Pi:

```bash
python3 feeder.py
```

At the `>` prompt:

| Command | Action |
|---|---|
| `Enter` | feed one dose (refuses past the daily limit) |
| `n` / `b` | nudge the drum forward / back by 1/64 turn |
| `home` | mark the current position as the top (pocket under the hopper) |
| `force` | feed, ignoring the daily limit |
| `q` / Ctrl+C | quit (motor off, position saved) |

How it works:

- **Half-step drive.** 8-step sequence, 4076 half-steps per drum turn. The
  28BYJ-48's real gear ratio is 63.68:1, not the 64:1 in most tutorials; using
  4096 would drift a few degrees every feed.
- **Speed.** 2.5 ms per step with a slow start ramp. The first version ran at
  1.5 ms and skipped steps under load, so the drum came back short of home. A
  feed takes about 12 seconds.
- **Position tracking.** Every step is counted and the phase and position are
  saved to `~/.feeder_state.json`, so the drum returns to its saved home after
  quits, reboots and power cuts. Before every feed it homes first: if the pocket
  had not yet reached the drop it backs up (food stays in the pocket); if it was
  past the drop it continues forward and refills.
- **Daily limit.** 2 feeds a day, at least 4 hours apart, read from
  `~/feed.log` (one line per feed). `force` overrides it. The log doubles as
  labelled feeding events for the vision work.
- **LED animations.** Scanner sweep, heartbeat at the drop, breathing glow on
  the driver's four LEDs, plus a fish swimming across the terminal.

**Calibration:** run the script, look down the hopper, nudge until the pocket is
centred under the slot, type `home`. Put a tape flag on the pin head, `force`
three feeds and confirm the flag returns to the same spot. Short by a few
degrees means skipped steps (slow the delay down). Off by a quarter turn or more
means the drum is slipping on the shaft (use the counterbored drum). Delete
`feed.log` afterwards so test feeds do not count against the fish.

### Phone feed page (`feeder/app.py`)

The November version of the web page: a small Flask app with a single **FEED** button wired to a
`/feed` route. It runs `feed_once.py`, which drives `feeder.py` non-interactively
so the stepper logic lives in one place, and streams the vision Pi's camera
underneath so you can watch the fish eat. It runs as the `feederweb` systemd
service (unit file in `feeder/`) so it survives reboots, and is reached over
Tailscale from any phone on the lab tailnet. `feeder/feed.timer.example` shows
the systemd timer for scheduled feeds.

```bash
STREAM_URL=http://<vision-pi>:5000/video_feed python3 app.py   # serves on :8080
```

### Earlier vision build (`vision/`)

This ran on a second Pi 5 before the final build moved the camera to the hub.
It is kept here for the YOLOv8 detection work.

| File | What it does |
|---|---|
| `main.py` | Flask + Waitress MJPEG stream with YOLOv8 boxes drawn on every frame, plus an `/analyze-tank` route that sends three frames to GPT-4o-mini and returns a Markdown description of what each fish is doing |
| `stream.py` | Lighter stream-only server with camera reconnects, a 2-frame buffer, per-viewer quality scaling and a 5-viewer cap |
| `train.py` | Fine-tunes `yolov8n` on the tank's own frames (`config/dataset.yaml`, three classes, one per fish) |
| `fish_description.py` | One-off script: samples frames from a tank video and asks GPT-4o-mini about the decorations |
| `templates/`, `static/` | The lab-styled stream page and an "about the residents" page |

```bash
cd vision
pip install -r requirements.txt
export OPENAI_API_KEY=...        # only needed for /analyze-tank
python3 main.py                  # serves on :5000
```

On the Pi, capture runs at 640 × 480 with YOLOv8 inference on a 320 × 240 copy
every third frame to keep the Pi 5 responsive. Manual focus is locked with
`v4l2-ctl` so autofocus does not hunt through the glass; a black foam collar
pressed to the glass and a slight off-square camera angle kill reflections.
Laplacian-variance blur filtering drops soft fish crops before they go anywhere
near a classifier. Model weights and the training frames are git-ignored.

## Assembly guide

Every screw self-taps into plastic. Drive each one in, back it out, then drive
it in for real and stop at snug.

<details>
<summary>Ten steps with renders (click to expand)</summary>

1. **Slide the drum into the housing.** Pocket facing up. It should spin freely
   with a small gap all round; if it rubs, sand the drum, not the bore.
   ![step 1](docs/images/renders/step1-drum-into-housing.png)
2. **Mount the motor on the left end.** Turn the drum until its slot lines up
   with the flats on the motor shaft, push the shaft in with the wire box on
   top, and screw the ears to the housing. Left means the end away from the
   saddle; on the other end the motor body would hit it.
   ![step 2](docs/images/renders/step2-mount-motor.png)
3. **Screw on the end cap.** Two M3 × 12 into the small holes near the top. The
   round centre hole is for the pin, not a screw.
   ![step 3](docs/images/renders/step3-end-cap.png)
4. **Push in the pin.** Through the cap's round hole into the drum's slot until
   the head touches the cap. Drum and pin should turn together. Too loose: one
   drop of CA glue on the part inside the drum.
   ![step 4](docs/images/renders/step4-axle-pin.png)
5. **Mount the feeder on the plate.** With the plate off the tank and over a
   table edge, set the chute over the plate's square hole and drive four M3 × 12
   up from underneath. Snug only; these heads hang under the plate over the
   water.
   ![step 5](docs/images/renders/step5-feeder-on-plate.png)
6. **Mount the saddle.** Flat bridge on the plate, tall leg hanging past the
   back edge, two M3 × 12 up from below.
   ![step 6](docs/images/renders/step6-saddle-on-plate.png)
7. **Mount the Pi 5.** USB and Ethernet face down out the open bottom; USB-C and
   HDMI face the side window. A 5 mm spacer on each of the four M2.5 × 10
   screws. Anything longer than 10 mm pokes through the leg and touches the
   glass.
   ![step 7](docs/images/renders/step7-mount-pi.png)
8. **Wire it up.** Driver on the back half of the saddle, motor cable behind the
   housing, six jumpers down the open back onto the Pi header. Pi off while
   wiring.
   ![step 8](docs/images/renders/step8-wiring.png)
9. **Set it on the tank.** Lower it straight down onto the back of the tank. The
   step under the plate sits on the rear glass; the saddle leg and Pi hang
   behind. Lift by the plate, never by the hopper or the saddle.
   ![step 9](docs/images/renders/step9-on-the-tank.png)
10. **Test a feed.** Fill the hopper with micro pellets or granules, not flakes
    (flakes jam the drum). Keep the hopper dry; damp pellets clump.

</details>

## Camera pan mount

![The Arducam on its 3D-printed pan mount](docs/photos/camera-pan-mount.jpg)

An Arducam sits on a 3D-printed tower that clamps to the desk. A 28BYJ-48 in the
base turns the post that carries the camera, and a printed thumbscrew and jaw
hold the camera in its tray with no glue or tape. Each tap on the page is 5°, up
to 90° each way. The ESP32 holds the limit and remembers the angle.

The link to the Pi is USB serial instead of Wi-Fi, so panning keeps working when
Wi-Fi drops. I reprinted the tower once because the first version had no room for
the wiring plugs. The second has an open wiring deck closed by two lids.

## Temperature node

![ESP32 and DS18B20 adapter wired on a breadboard next to the tank](docs/photos/ae0df447-9535-4c87-97f3-e4fce5ff9c66.jpg)

An ESP32 on a breadboard at the tank, with only the probe in the water:

| DS18B20 adapter | ESP32 pin | Carries |
|---|---|---|
| `VCC` | 3V3 | 3.3 V power |
| `GND` | GND | Ground |
| `DAT` | D4 | 1-Wire data, pulled up on the adapter |

Every 30 seconds it sends an HTTP POST to `/temp` on the Pi. The Pi throws away
anything outside −10 to 60 °C and saves the rest with a timestamp. The page asks
for the latest value every 15 seconds, and if the node goes quiet for 3 minutes
it says when it last heard from it. Details are in
[`esp32/README.md`](esp32/README.md).

## Results

| What I checked | Result |
|---|---|
| Uptime | 31 days with no manual restart |
| Automatic feeding | Ran once a day at 8 AM, no double feeds in the log |
| Remote feeding, video and panning | Worked from outside the lab network, no ports opened |
| Water temperature | 25.6 to 26.3 °C on the days checked |
| Dose | About 0.09 g, calculated from the 144 mm³ pocket. Not weighed yet |
| Probe accuracy | Not checked against a reference thermometer yet |

## Machine learning

The tank is the deployment target for an ELE 588 (Applied Machine Learning)
course project on detecting unhealthy fish from appearance:

- Classical image features (colour histograms, LBP texture) from fish crops.
- Decision tree, kNN, SVM (RBF) and MLP classifiers in scikit-learn, trained on
  the public MatsyaDx-BD freshwater fish disease dataset, with ADASYN
  oversampling for the rare diseased classes.
- Three-tier evaluation: held-out dataset test set, healthy cherry barb crops
  from this tank for false-alarm rate, and barb crops with real lesion patches
  composited on as a sensitivity check.

YOLO on the Pi handles detection and cropping; the classifier runs on
full-resolution stills so each fish crop stays above the roughly 100 px minimum
the features need. The feeder's `feed.log` doubles as labelled feeding events
for a future behaviour classifier (dark / fed / normal) trained on the tank's
own logs.

## What went wrong and what fixed it

Almost every real problem came from the gap between the datasheet and the part
in hand.

| Problem | Fix |
|---|---|
| Zoo union unsupported for bodies that share only flat faces | Draw one closed multi-segment outline and extrude once |
| Zoo boolean subtract fails when a cutter face lands flush with an existing face | Overshoot into air or offset by 0.1 mm, use one L-shaped cutter, chain cuts one per step so the error points at a single cut |
| Motor ear holes too small for M4 screws | M3 × 12 with a filament shim (the print lab only stocks metric) |
| Drum D-slot did not account for the stepper's stepped shaft | Counterbore and collar relief in `drum.kcl`, verified against the real shaft |
| Driver board had no mount | Screw-mounted to the saddle back with 2 × M2.5 × 8 into plastic |
| Dose pocket (6 × 10 mm) held too much for eight small fish | Resized to 6 × 6 mm, confirmed by volume calculation |
| Pellets crushed in the unused part of the feed slot | Two ramp inserts funnel pellets into the pocket |
| Axle pin printed loose | Tape for now; CA glue or reprint at corrected diameter |
| Camera view looked zoomed in | 1280 × 720 is a centre crop of the sensor; capturing at 2304 × 1296 gave the full view |
| First pan tower had no room for the wiring plugs | Reprinted with an open wiring deck closed by two lids |
| Temperature node lost its connection when Wi-Fi dropped | Pan control moved from Wi-Fi to USB serial so it does not depend on Wi-Fi |
| Drum returned short of home | Step delay slowed from 1.5 ms to 2.5 ms; no PWM on coils while stepping |
| microSD card stalled ("card stuck being busy", I/O errors) | Boot the feeder Pi from a USB stick, boot order set to USB first |
| Hopper separate from housing kept coming loose | Fused into one body in v2 |

## Roadmap

- Commit the CAD sources and `.stl` files to `cad/`.
- Weigh several doses on a 0.01 g scale.
- Check the probe against a reference thermometer and store any offset.
- Add a magnet and Hall-effect sensor so the Pi can confirm the drum got home
  and catch a jam.
- Add a non-contact water level sensor on the outside of the glass.

## Repository layout

```
smart-fish-tank/
├── README.md
├── feeder/
│   ├── feeder.py              # interactive stepper control (the working core)
│   ├── feed_once.py           # one non-interactive feed (used by app.py and timers)
│   ├── app.py                 # phone feed page with embedded stream
│   ├── feederweb.service      # systemd unit for the feed page
│   ├── feed.timer.example     # scheduled feeds
│   ├── test.py                # wiring self-test
│   └── requirements.txt
├── vision/
│   ├── main.py                # MJPEG stream + YOLOv8 overlay + /analyze-tank
│   ├── stream.py              # stream-only server
│   ├── train.py               # YOLOv8 fine-tune on tank frames
│   ├── fish_description.py    # frame sampling + GPT description
│   ├── config/dataset.yaml
│   ├── templates/, static/
│   └── requirements.txt
├── esp32/
│   └── README.md              # temperature node + camera pan node
├── cad/
│   └── README.md              # parts, dimensions, print settings, design history
└── docs/
    ├── Smart_Aquarium_Feeder_Overview.pdf   # the full project handoff
    ├── esp32_node_3d.html     # interactive three.js layout
    ├── make_architecture.py   # regenerates the architecture diagram
    ├── images/                # architecture, 3D still, build-guide renders
    └── photos/                # photos of the real build
```

## Security note

This repository contains **no credentials**. Pi passwords, Wi-Fi keys, router
logins, API tokens and Tailscale addresses are kept out of version control on
purpose; the OpenAI key for `/analyze-tank` comes from the `OPENAI_API_KEY`
environment variable only. If a secret is ever pushed, rotate it; scrapers find
tokens in public repos within minutes.

## Credits

Built by Mubariz Saeed in Dr. Yan Sun's CYPHER Lab at the University of Rhode
Island. Parts printed by the i² Studio at the Fascitelli Center for Advanced
Engineering. Cherry barbs, two nerite snails and a LANDEN 60P supplied the
requirements.
