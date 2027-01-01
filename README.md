[![AgroSmart nodes · KLE   /   WIFI   /   DEEP SLEEP](docs/portfolio/banner.svg)](https://afnanjhadwale.github.io/#note-6)

[![ESP32 build](https://github.com/afnanjhadwale/Hackathon_KLE_CKD/actions/workflows/firmware.yml/badge.svg?branch=main)](https://github.com/afnanjhadwale/Hackathon_KLE_CKD/actions/workflows/firmware.yml)

[Project notes](https://afnanjhadwale.github.io/#note-6) · [Virtual lab](https://afnanjhadwale.github.io/#lab) · [Portfolio](https://afnanjhadwale.github.io/) · [ESP32 build](.github/workflows/firmware.yml)

# AgroSmart · KLE Hackathon 2025

**Top 10 of 86 teams** · [Compare the three AgroSmart prototypes](https://afnanjhadwale.github.io/#note-6)

A field ESP32 wakes, samples sensors and sends a JSON report to a second ESP32 over local Wi-Fi. The home board hosts the dashboard and pump controller. The original concept explored LoRa. The published sketches use HTTP.

**Team Tech_Spark** · Afnan Jhadwale, team lead and embedded developer · Team contributions in IoT and software integration

```mermaid
sequenceDiagram
    participant F as Field node
    participant H as Home node
    participant D as Dashboard
    F->>F: Wake and sample sensors
    F->>H: POST /api/field_data
    H-->>F: HTTP response
    F->>F: Sleep for 600 seconds
    D->>H: GET /api/data
    H-->>D: Latest readings
```

## Two independent sketches

| Board | Arduino sketch path | Pins and configuration |
| --- | --- | --- |
| [Home](home_node.c) | `local-build/home/home.ino` | Active-high relay on GPIO 16. Configure network and optional services. |
| [Field](Field_node.c) | `local-build/field/field.ino` | DHT11 on 4, soil 34, rain 35, flow 27, vibration 32, ultrasonic trigger 12 and echo 13. Set `HOME_NODE_IP` to the home board’s LAN address. |

## Build with local settings

The files use Arduino C++ despite their historical `.c` extensions. Make a separate Arduino sketch folder for each board and copy the corresponding source into a matching `.ino` file. Keep the original files outside those build folders.

1. Copy [secrets.example.h](secrets.example.h) to `secrets.h` beside each sketch. Fill in only the values that board uses. Keep local sketch copies inside the ignored `local-build/` folder.
2. Select **ESP32 Dev Module** in the Arduino IDE. Install DHT sensor library, Adafruit Unified Sensor, ArduinoJson 6 and UniversalTelegramBot. See [the automated build](.github/workflows/firmware.yml) for the exact staging steps.
3. Compile with the load disconnected. Use a private test network. Check readings in the serial console before connecting any actuator.

The HTTP controls are a prototype. Keep network access restricted. The bot accepts incoming chat commands without an operator allowlist, so leave it unconfigured until you have added access checks. The automated build uses placeholders and does not exercise any hardware.

## Verify the data path

Start the home board first. Verify that its web page responds, then observe one [field transmission](Field_node.c#L255-L319). The [receiver](home_node.c#L484-L520) updates its record when a report arrives.

- A quiet field serial console is expected during the ten-minute deep sleep. The time between reports also includes startup, Wi-Fi and sampling.
- If the first packet never arrives, check the LAN address, port 80 and network connectivity. The timeout check requires a previous report.
- After a prior report, a gap longer than 30 minutes triggers the stale-node path. The home node sends an alert, stops an active run and disables automatic mode. Check communication before restarting.

[Compare the three prototypes](https://afnanjhadwale.github.io/#note-6) · [Explore the later irrigation controller](https://github.com/afnanjhadwale/Major_project)

MIT License · Team Tech_Spark
