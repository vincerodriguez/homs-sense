# ADR-001: System Architecture Overview

**Date:** 2025-04  
**Status:** Ongoing

---

## Context

I always have been frustrated that my air conditioning system is only controlled by the temperature of where the 
thermostat is placed. You could blast the air in the hallway where it is placed and it will nice and happy thinking 
its acheived it goal of cooling down the entire place. I've always wondered if this was the original design 
intention of these systems, or if that placing a sensor in every area you want to be conditioned is too impractical, 
probably the latter. I had a lot of extra parts laying around that I need to get put tp use, and this would be a 
great way to keep my firmware/hardware co-design skills up to date. There would be no serious high speed design 
contraints, or high speed layout and routing in this project, only because I'm too broke to afford the software to 
do so correctly. This design brings together three domains: firmware, digital hardware and power/battery management.

## Decision

The system is split into two distinct hardware platforms with a clear boundary
between them:

**Sensor Nodes** are simple, battery-powered, single purpose devices. Their only job
is to measure temperature and possibly humidity, monitor their battery, and report
over UDP (WiFi). They have no display, no user interface, no complex local logic. The 
temptation is to design one functionality after another into the sensor nodes, until 
they gain sentience and take over the world. The simplicity is therefore 
intentional.

**The Hub** is a more complex board that owns the display pipeline and network stack.
Critically, the Hub is split into two domains:
- The **MCU domain** (STM32H7): owns the network, protocol state, fault detection, 
- sensor fault detection and mitigation in case one board fails. and application logic. 
- It decides what should be displayed on the led panels.    
- The **FPGA domain** (XC6SLX9): owns the HUB75 timing, framebuffer, and panel
  scanning. It displays what it's told. It has no network awareness.

## Consequences

- The MCU must push the FPGA bitstream at boot — the FPGA has no autonomous boot path.
  This is a deliberate choice. See ADR-003.
- The MCU to FPGA interface must be defined before either firmware or gateware is written.
  See ADR-004.
- Fault detection logic lives entirely in the MCU. The FPGA is not fault-aware — it
  renders whatever framebuffer the MCU writes, including fault indicator graphics.
- Sensor nodes are not trusted. The hub validates all incoming data against expected
  ranges before accepting it. An out-of-range value is treated as a node fault, not
  as a valid reading.

## Alternatives Considered

**Single-chip solution (ESP32 + external HUB75 driver IC):** Simpler, but eliminates a more intereseting solution. 
A single task stall could corrupt the display.
Rejected — the architectural split is the point.

**Raspberry Pi:** Would have been faster to implement but where's the fun in that?
What am I, still in college? 

**Wired sensor nodes:** More reliable but less interesting as well. Battery-powered WiFi nodes
add a real power architecture problem (ADR-005)a node going silent could mean a dead battery 
or a software crash, so the hub must distinguish between them using heuristics (battery level 
reported before silence, time of last contact, reboot counter).