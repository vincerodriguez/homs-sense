# Apartment Sensor Display Network

A distributed environmental monitoring system with a custom FPGA-based display controller.

## What This Is

Multiple wireless sensor nodes placed around an apartment report temperature, humidity,
and battery state to a central hub. The hub runs on a custom board that drives two
16×32 HUB75 LED matrix panels. The FPGA owns the display pipeline. The MCU owns the
network stack, protocol, and fault detection. Neither can corrupt the other's domain.

## Why I Built This

I wanted a system that forced real hardware/software co-design decisions — where the
firmware architecture had to be thought through before a single schematic symbol was
placed. Every hardware decision in this project has a documented firmware reason behind it.

## System Overview

```
[Sensor Node]──WiFi──┐
[Sensor Node]──WiFi──┤
[Sensor Node]──WiFi──┴──[Hub Board]──HUB75──[16×32 Panel]
                                    └──HUB75──[16×32 Panel]
```

### Hub Board
- **MCU:** STM32H7 — Ethernet MAC, runs Hubris RTOS
- **FPGA:** Xilinx XC6SLX9 (Spartan-6, LQFP-144) — HUB75 display controller
- **PHY:** LAN8742 — 10/100 Ethernet
- **NOR Flash:** W25Q32 — stores MCU firmware + FPGA bitstream
- **Interface:** MCU pushes FPGA bitstream at boot via Slave Serial; runtime
  communication over dedicated SPI bus

### Sensor Nodes
- **MCU:** ESP32 (WROOM module, castellated)
- **Sensor:** SHT31 — temperature + humidity over I2C
- **Power:** 10× AA NiMH pack (10–14.5V input), buck converter to 3.3V
- **Battery monitoring:** Resistor divider → ESP32 ADC

## Repository Structure

```
docs/
  decisions/        # Architecture Decision Records (ADRs)
hardware/
  hub-board/        # Altium schematics and layout
  sensor-node/      # Altium schematics and layout
firmware/
  hub/              # Hubris RTOS firmware for STM32H7
  sensor-node/      # ESP-IDF firmware for ESP32
gateware/           # Xilinx ISE project, Verilog sources
notes/              # Scratch notes, calculations, datasheets
```

## Design Documentation

All significant design decisions are documented as Architecture Decision Records in
`docs/decisions/`. Read these before reading the schematics.

| ADR | Title |
|-----|-------|
| [ADR-001](docs/decisions/ADR-001-system-architecture.md) | System Architecture Overview |
| [ADR-002](docs/decisions/ADR-002-fpga-selection.md) | FPGA Selection |
| [ADR-003](docs/decisions/ADR-003-fpga-configuration.md) | FPGA Configuration Strategy |
| [ADR-004](docs/decisions/ADR-004-mcu-fpga-interface.md) | MCU↔FPGA Runtime Interface |
| [ADR-005](docs/decisions/ADR-005-sensor-node-power.md) | Sensor Node Power Architecture |
| [ADR-006](docs/decisions/ADR-006-firmware-task-architecture.md) | Hub Firmware Task Architecture |
| [ADR-007](docs/decisions/ADR-007-fault-model.md) | Fault Detection and Recovery Model |
| [ADR-008](docs/decisions/ADR-008-hub75-timing.md) | HUB75 Timing and Grayscale Strategy |
