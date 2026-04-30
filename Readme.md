# Apartment Sensor Display Network

A distributed room temperature monitoring system with a centralized FPGA-based display controller.

## What This Is

Multiple wireless sensor nodes placed around an apartment report temperature, humidity,
and battery state to a central hub. The central board processes the temperature data over a home network and drives two 16×32 HUB75 LED matrix panels. The FPGA owns the display pipeline. The microcontroller handles the netowrk stack and data processing. 

## Why I Built This

Every air conditioning unit has some way to measure the temperature in an area, but it usually doesn't take into account the entire house or apartment. This could lead to erroneously turning off the unit when the hallway the thermostat is in is a nice 74 degrees, but meanwhile the master beadroom is a blistering 80. I wanted to actually compare the temperature in each room to confirm this hallway temperature bias, and then have a cool way to display that information. Maybe later I could hack together a way to send this information to my thermostat to batter control the average temperature of the entire apartment. I've had these 12v NiMH battery packs laying around, and figured it would be good to put them to use, and also need to do something with my 16x32 led matrix panels I bought recently. 

## System Overview

```
[Sensor Node] -> Wifi -> Hub board -> Led Panel Display 
[Sensor Node] |
[Sensor Node] |
.
.
.

```

### Hub Board
- **MCU:** STM32H7: Ethernet MAC, runs a RTOS (or bare metal?)
- **FPGA:** Xilinx Spartan-6 (Zynq?): HUB75 display controller
- **PHY:** LAN8742: 10/100 Ethernet
- **NOR Flash:** W25Q32: stores MCU firmware + FPGA bitstream
- **Interface:** MCU pushed FPGA bitstream data, then communicates over dedicated SPI peripheral. 

### Sensor Nodes
- **MCU:** ESP32 (WROOM module, castellated)
- **Sensor:** SHT31 — temperature + humidity over I2C
- **Power:** 10 AA NiMH pack (10–14.5V input), bucked to 3.3V
- **Battery monitoring:** TODO

## Repository Structure

```
docs/
  decisions/        # Architecture Decision Records (ADRs)
hardware/
  hub-board/        # Altium schematics and layout
  sensor-node/      # Altium schematics and layout
firmware/
  hub/              # RTOS firmware for STM32H7
  sensor-node/      # ESP-IDF firmware for ESP32
gateware/           # Xilinx ISE project, Verilog sources
notes/              # Scratch notes, calculations, datasheets
```

## Design Documentation

All significant design decisions are documented as Architecture Decision Records in
`docs/decisions/`. Read these before the schematics.

| ADR | Title |
|-----|-------|
| [ADR-001](docs/decisions/ADR-001-system-architecture.md) | System Architecture Overview |
| [ADR-002](docs/decisions/ADR-002-fpga-selection.md) | FPGA Selection |
| [ADR-003](docs/decisions/ADR-003-fpga-configuration.md) | FPGA Configuration Strategy |
| [ADR-004](docs/decisions/ADR-004-mcu-fpga-interface.md) | MCU to FPGA Runtime Interface |
| [ADR-005](docs/decisions/ADR-005-sensor-node-power.md) | Sensor Node Power Architecture |
| [ADR-006](docs/decisions/ADR-006-firmware-task-architecture.md) | Hub Firmware Task Architecture |
| [ADR-007](docs/decisions/ADR-007-hub75-timing.md) | HUB75 Timing and Grayscale Strategy |
