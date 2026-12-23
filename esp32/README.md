# ESP32 nodes

Two ESP32s run on the tank. Both are built and working.

## 1. Temperature node

An ESP32 on a breadboard at the tank, powered from the Pi's USB port. Only the
probe goes in the water.

![ESP32 and DS18B20 adapter on the breadboard](../docs/photos/ae0df447-9535-4c87-97f3-e4fce5ff9c66.jpg)

| DS18B20 adapter | ESP32 pin | Carries |
|---|---|---|
| `VCC` | 3V3 | 3.3 V power |
| `GND` | GND | Ground |
| `DAT` | D4 | 1-Wire data |

The adapter board has the pull-up resistor that the 1-Wire bus needs. The sketch
reads the probe with the OneWire and DallasTemperature Arduino libraries.

### Data path

```
DS18B20 -> ESP32 (reads every 30 s) -> Wi-Fi -> HTTP POST /temp on the Pi
        -> range check (-10 to 60 °C) -> CSV log + latest value on the web page
```

If no reading arrives for 3 minutes, the page says when it last heard from the
node.

- **Why a separate ESP32:** the probe sits at the far corner of the tank by the
  filter. A small node there avoids running a wire across the open tank.
- **Why HTTP and not MQTT:** there is one sender and one receiver. The ESP32
  gets an answer for each reading, including an error if the Pi rejects it, and
  there is no broker to run.

Readings were 25.6 to 26.3 °C on the days checked, inside the tank's normal 23
to 27 °C. The probe hasn't been checked against a reference thermometer yet.

## 2. Camera pan node

A second ESP32 drives a 28BYJ-48 stepper that turns the post holding the camera.

![The pan mount holding the camera](../docs/photos/camera-pan-mount.jpg)

- The Pi sends a short command over USB serial. `M 5` turns the camera 5°.
- The limit is 90° each way. The ESP32 enforces it, so a bad command can't drive
  the camera into its stop.
- The ESP32 remembers the current angle.

The original plan was Wi-Fi. When Wi-Fi dropped, the temperature node lost its
connection, so I wired this one over USB to keep panning reliable.

## What changed from the plan

I planned pH and water level sensors and dropped both. A pH probe needs
recalibrating about once a month and wears out within a year in the water, which
doesn't fit a system meant to run unattended. Water level only drops slowly, and
someone tops the tank off every week.

The sketches are kept private.
