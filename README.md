# Garage Fire Monitor

## Overview

This project provides a low-cost, Home Assistant-integrated garage fire monitoring system intended to provide early warning of abnormal heat rise within a detached garage. I went down this route because a standard domestic mains-linked fire detection system is not feasible in my situation and I wanted some extra peace of mind without having to either extensively change my house wiring and smoke alarms, run lots of additional cabling, or install complex and expensive industrial-grade equipment.

The system is built around a conventional Apollo heat detector, a Seeed Studio XIAO ESP32-C6 detector node, and a separate house sounder node. The design objective is not to provide a standards-compliant fire alarm system. Rather, it is intended to provide a practical and resilient means of alerting occupants to a developing fire in a detached garage before catastrophic damage occurs.

The system has deliberately been designed with multiple notification paths. The detector node reports into Home Assistant and also provides a direct radio path to an independent sounder located within the house.

This project is **not intended for use in safety-critical environments**, is **not standards-compliant**, and must **not** be relied upon as the sole means of fire detection or life protection.

## Disclaimer

This project:

- Is not BS 5839 compliant.
- Is not EN54 compliant.
- Has not been certified or tested as a fire alarm system.
- Is not intended for use in life-safety applications.
- Should not be relied upon to protect life or property.
- Should be considered an experimental home automation project.

If you require a compliant fire alarm system, use a professionally designed and installed fire alarm solution.

---

# Design Goals

The primary goals were:

- Detect rapid temperature rise in a detached garage.
- Alert occupants in the house independently of Home Assistant.
- Alert users of Home Assistant
- Continue operating after a garage power failure.
- Minimise cost.
- Minimise maintenance.
- Avoid introducing unnecessary complexity.

Non-goals:

- Compliance with fire alarm standards.
- Insurance approval.
- Monitoring of smoke, carbon monoxide or gas.
- Interfacing with emergency services.

---

# Hardware

## Detector Node

### Fire Detector & Relay Interface

- Apollo Series 65 A1R Heat Detector
  - Model: 55000-122APO
- Apollo Series 65 12V Relay Base
  - Model: 45681-508APO

### Microcontrollers

- Seeed Studio XIAO ESP32-C6

### Power

- 12V DIN-rail PSU
- 12V → 5V DC/DC converter
- Single-cell LiPo 1100mAh battery connected to BAT terminals

The 12V DIN-rail PSU is installed in the garage consumer unit, connected to the lighting 6A MCB.  This keeps the installation of the detector head neat and tidy, with only a single 2-core cable required to power the unit.

The ESP32-C6 is powered via the DC/DC converter, with power fed into the USB-C port.  The LiPo battery is connected to the ESP32's BAT +/- terminals and provides power for several days, although it does not power the heat detector head.  If fire detection is required in the event of a power failure, a 12V backup power system to power the whole unit will be required. 

A pair of 100k resistors forms a potential divider, connected to 3V3 and GND with the centre of the divider connected to GPIO20.  This allows the controller to determine if the 12V power has failed.

### Housing

The controller, DC/DC converter and battery are housed in a custom 3D printed housing which attaches directly to the rear of the relay base. *include STL file link in the final version*

### Monitoring

The detector node currently exposes:

- Heat detector state
- USB power status
- *list any other entities exposed in the final version*

The sounder node currently exposes:

- *list any entities exposed in the final version*

## Sounder Node

### Microcontrollers

- Seeed Studio XIAO ESP32-C3

The controller and piezo sounder are contained within a 3D 

### Power

The ESP32-C2 is powered by an ordinary USB power adapter, connected to the USB-C port. No battery backup is provided.  The thinking behind this is that if power in the house or to the sounder's mains circuit has failed, the occupants will be aware and will take steps to rectify the situation and would not welcome additional alarms.

### Output

- Piezo sounder (TBD)
- Optional status LED
- Optional silence button

### Power

- USB charger

### Housing 

The sounder controller and piezo buzzer are housed in a custom 3D printed housing which attaches directly to the power adapter to form a visually single unit. *include STL file link in the final version*

---

# Architecture

## Initial Concept

The original design used ESP-NOW as the primary alarm transport.

```text
Garage Detector
       |
    ESP-NOW
       |
House Sounder
```

The detector and sounder were both intended to connect to Wi-Fi and Home Assistant while also communicating via ESP-NOW.

This proved problematic because ESP-NOW and Wi-Fi share the same radio.

ESP-NOW is channel-dependent, meaning both devices effectively need to operate on the same Wi-Fi channel.

In practice:

- The garage device could only reliably reach the garage AP.
- The house sounder could only reliably reach the house AP.
- The garage AP RSSI at the sounder location was marginal.

Whilst ESP-NOW worked during proof-of-concept testing, the network design created an undesirable dependency on AP selection and channel allocation.

## Current Architecture

The current design uses BLE advertisements as the primary detector-to-sounder transport.

```text
         BLE
Detector -----> Sounder

Detector -----> Home Assistant
Sounder  -----> Home Assistant
```

This removes:

- ESP-NOW channel dependencies
- AP locking requirements
- Roaming concerns

Both nodes can connect to whichever Wi-Fi AP offers the strongest signal while still maintaining an independent detector-to-sounder communication path.

---

# Communication Model

## Normal State

The detector transmits a BLE advertisement approximately every 10 seconds. The advertisement indicates `NORMAL` and the sounder records the timestamp of the most recent valid advertisement. If advertisements continue to arrive, the system is considered healthy.

## Detector Fault State

If advertisements stop arriving (two consecutive advertisement windows are missed):

```text
NORMAL
NORMAL
NORMAL
<silence>
<silence>
```

the sounder raises a detector fault condition.

This provides detection of:

- Detector controller failure
- Power failure
- Communication failure
- Flat battery
- Device disappearance

without needing a dedicated heartbeat protocol.

## Fire State

If the Apollo detector trips, `FIRE` is advertised continuously.

The advertisement interval is significantly reduced while in alarm state, with advertisements being broadcast every 250ms - 500ms.  The sounder latches immediately on receipt of a FIRE advertisement and once triggered, remains latched until manually reset. The design assumption is that once a fire alarm has occurred, broadcasting frequently is preferable to preserving battery life.

# Home Assistant Integration

Home Assistant is not part of the primary alarm path.

Its role is:

- Visualisation
- Logging
- Telemetry
- Mobile notifications
- Fault reporting
- Secondary fire alerts

The system should continue functioning as an alarm even if Home Assistant is unavailable.

---

# Detector Script

The detector firmware currently performs four functions.

## Heat Detection

The detector controller monitors the Apollo relay output.  For this purpose, `GPIO18` is connected to the relay's normally-closed (`NC`) contact using the GPIO internal pullup resistor.  If the relay opens, or the connection is faulty, the script will trigger the alarm state.   This is fail-safe (albeit noisily!) This will:

- Send `FIRE` as a BLE advertisement every 250ms
- Set the `alarm_triggered` entitiy to `true`


## Power Monitoring

The XIAO ESP32-C6 is powered from USB via a 12V→5V converter.  A resistor divider allows USB power presence to be detected.  The `USB Power` entity will be `on` when the controller is powered via the USB-C input, and `off` when running on battery power.

## Home Assistant Telemetry

Publishes:

- Detector state
- Power state
- *list any other entities exposed in the final version*

---

# Sounder Script

The sounder firmware currently serves as a BLE receiver.

## BLE Listener

Listens for detector advertisements.

Processes:

```text
NORMAL
FIRE
```

messages.

## Detector Health Logic

Tracks the age of the most recent valid advertisement.  Raises a fault condition if advertisements stop arriving.

## Alarm Latching

On receipt of `FIRE`, the sounder:

- Latches alarm state
- Activates sounder
- Maintains alarm until manually cleared

The sounder does not automatically clear.

## Home Assistant Integration

Exposes:

- Sounder state
- Detector availability
- Alarm state
- Silence/reset controls
- *list any other entities exposed in the final version*

---

# Development Journey

## First Design

The original idea was:

```text
Apollo
   |
ESP32-C6
   |
Wi-Fi
   |
Home Assistant
```

This was rejected because it created a dependency on:

- Wi-Fi
- MQTT
- Home Assistant
- Cluster availability

to generate a local alarm. A pair of ESP32s communicating via ESP-NOW was the next idea.

---

## ESP-NOW Investigation

ESP-NOW worked successfully.

Proof-of-concept testing demonstrated:

- State transmission
- State reception
- Home Assistant entity updates

However:

- Devices needed to share Wi-Fi channel.
- Infrastructure constraints became awkward.
- AP placement drove architectural decisions.

This was considered undesirable.

---

## BLE Investigation

BLE was considered because:

- Both ESP32-C3 and ESP32-C6 support BLE.
- Existing Monimoto tracker testing had already demonstrated excellent BLE propagation between garage and house.
- BLE is independent of Wi-Fi channel selection.

BLE is being pursued as the transport layer because BLE advertisements can be received without establishing a connection and BLE operation is independent of Wi-Fi AP selection.  Further testing is underway to confirm it is a suitable approach.

---

# Known Limitations

## Single Detector

Current design contains only one detector. There is no redundancy.

## No Smoke Detection

Current design detects heat only. Smoke detection may occur earlier in some failure modes.  This is an intentional trade-off to minimise nuisance alarms as garages can be dusty environments where smoke detectors can cause problems.

## Non-Compliant

The design does not meet any recognised fire alarm standard.

## DIY Construction

Reliability depends entirely upon:

- Build quality
- Firmware quality
- Radio environment
- Battery condition

---

# Implementation Playbook

## Current State

Detector:

- Bench assembled
- Apollo relay working
- Battery backup working
- USB power detection working
- Home Assistant integration working

Sounder:

- Prototype assembled
- BLE architecture selected
- Hardware not finalised

## Phase 1 - Detector Installation

Mount:

- Apollo detector
- Relay base
- PSU
- ESP32 enclosure

Install wiring.

Use orange low-voltage cable.

Validate:

- Heat detector operation
- Power fail detection
- Battery switchover

## Phase 2 - Sounder Completion

Build:

- ESP32-C3 sounder
- Piezo driver
- Enclosure
- Power supply

Validate:

- BLE reception
- Sounder output
- Alarm latching

## Phase 3 - BLE Protocol

Implement advertisement payloads.

Required states:

- `NORMAL`
- `FIRE`

Implement timeout logic.

Implement alarm latching.

## Phase 4 - Home Assistant

Create entities:

- Garage Fire Alarm
- Detector Fault
- Detector Power State
- Sounder State

Create dashboards.

Create notification automations.

Suggested notifications:

### Detector Fault

Single notification.

### Power Failure

Single notification.

### Fire Alarm

Repeated critical notification until acknowledged.

## Phase 5 - Soak Testing

Run unattended for at least one week.

Monitor:

- BLE stability
- Power consumption
- Detector uptime
- Sounder uptime
- Alarm reliability

Only move to permanent installation after successful soak testing.

---

# Future Enhancements

Potential future work:

- Additional sounders
- Additional detectors
- Battery voltage monitoring
- Tamper detection
- Remote silence/reset
- Historical event logging
- Detector self-test automation

These are explicitly out of scope for the first release.
