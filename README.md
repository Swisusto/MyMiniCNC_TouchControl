# MyMiniCNC Touch Control

### Standalone ESP32-S3 Touchscreen Pendant for FluidNC

[![Website](https://img.shields.io/badge/Website-MyMiniCNC.it-orange?style=for-the-badge)](https://myminicnc.it/touch-control.php?lang=en)
[![Discord](https://img.shields.io/badge/Discord-Join%20our%20community-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/A4Mjbaq4F)
[![Firmware](https://img.shields.io/badge/Firmware-Releases-green?style=for-the-badge)](https://github.com/Swisusto/MyMiniCNC_TouchControl/releases)

![MyMiniCNC Touch Control v1.1.0-rc.4 — CNC control screen](assets/touch-control-v1.1.0-rc.4.png)

## Overview

MyMiniCNC Touch Control is a standalone touchscreen CNC pendant designed for FluidNC-powered machines.

Based on an ESP32-S3 with a 7-inch capacitive touchscreen, it aims to deliver a complete CNC control experience without requiring a dedicated computer, smartphone or tablet during machine operation.

More than a traditional CNC pendant, it combines machine control, integrated CAM, probing, G-code analysis, diagnostics and toolpath simulation.

## Hardware

- ESP32-S3 microcontroller
- 7-inch capacitive touchscreen
- 800 × 480 display resolution
- Waveshare ESP32-S3-Touch-LCD-7 reference hardware
- Wi-Fi connectivity
- MicroSD storage
- XYZ and optional rotary A-axis
- Spindle, laser and hybrid machine profiles

## CNC Machine Control

- Real-time machine status
- Machine and work coordinates
- XYZ and optional A-axis jogging
- Selectable jogging increments
- Homing and workpiece zeroing
- Spindle and laser control
- Feed rate and spindle overrides

## MiniCAM – Spindle

![MiniCAM Spindle](https://myminicnc.it/assets/touch-control/cam.webp)

Integrated parametric CAM designed to generate common machining operations directly from the touchscreen.

- Surface facing
- Rectangular pockets
- Circular pockets
- Rectangular contours
- Circular contours
- Single-hole drilling
- Hole arrays
- Slot machining

## MiniCAM – Laser

![MiniCAM Laser](https://myminicnc.it/assets/touch-control/laser.webp)

- Rectangular paths
- Circular paths
- Raster filling
- Material testing patterns
- Adjustable laser power, speed and passes

## SmartProbe

![SmartProbe](https://myminicnc.it/assets/touch-control/probe.webp)

A dedicated interface for guided probing, measurements and workpiece setup.

- Z-axis zeroing
- Hole center detection
- External X and Y measurements
- Internal diameter measurement
- Workpiece center detection
- X and Y edge detection
- Tool length measurement
- Workpiece alignment
- Surface flatness measurement

## Digital Twin

![Digital Twin](https://myminicnc.it/assets/touch-control/twin.webp)

Integrated G-code toolpath visualization and simulation designed to help review machining programs before execution.

- Animated toolpath visualization
- Virtual XYZ coordinates
- Machining pass information
- Progress monitoring
- Adjustable simulation speed

## SmartCheck

A dedicated diagnostic and G-code analysis module.

Planned enhancements include:

- G-code validation
- FluidNC pin configuration inspection
- Input and output status monitoring
- Limit switch and probe monitoring
- FluidNC communication console
- Error and alarm log visualization

## Tool Library

![Tool Library](https://myminicnc.it/assets/touch-control/tools.webp)

Integrated library designed to support up to 24 tool profiles, including end mills, V-bits, tapered cutters and drilling tools.

Tool parameters can be selected directly from MiniCAM.

## Workpiece Origin

![Workpiece Origin](https://myminicnc.it/assets/touch-control/origin.webp)

Graphical workpiece origin selection simplifies machine setup and machining preparation.

## Network and Machine Management

![Network Configuration](https://myminicnc.it/assets/touch-control/network.webp)

- Wi-Fi network scanning
- Manual network configuration
- FluidNC connection settings
- Up to six machine profiles
- XYZ or XYZA configuration
- Spindle, laser and hybrid operating modes

MyMiniCNC Touch Control is intended for different FluidNC-powered CNC machines, not exclusively MyMiniCNC hardware.

## Languages

Italian and English language support is planned for the upcoming firmware release, with an integrated language selector.

## Firmware Download

The firmware will be available free of charge as a precompiled binary.

Visit the Releases section for available firmware versions and installation instructions.

**[Download Firmware](https://github.com/Swisusto/MyMiniCNC_TouchControl/releases)**

This repository is intended for firmware distribution and documentation.

## Development Status

MyMiniCNC Touch Control is currently under active development and hardware testing.

The images illustrate the project's user interface. Individual functions are undergoing validation.

The touchscreen STOP function is not a substitute for a physical emergency stop. Toolpath simulation does not guarantee collision-free machining.

## FluidNC

MyMiniCNC Touch Control is an independent project designed for compatibility with FluidNC.

- [FluidNC Official Wiki](https://wiki.fluidnc.com/)
- [FluidNC GitHub Repository](https://github.com/bdring/FluidNC)
- [MyMiniCNC Doctor](https://github.com/Swisusto/MyMiniCNC_Doctor)

## Join Our Community

Join the official MyMiniCNC Discord server to:

- Follow project development
- Receive firmware update announcements
- Report bugs
- Request new features
- Share your CNC projects
- Exchange ideas with other CNC enthusiasts

[![Join Discord](https://img.shields.io/badge/Discord-Join%20our%20community-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/A4Mjbaq4F)

## Official Website

**[https://myminicnc.it](https://myminicnc.it)**

## CHANGELOG

- Redesigned CNC control interface.
- Individual axis zeroing buttons and vertical Zero All button.
- Jog increments: 0.01, 0.1, 1, 10 and 100.
- Improved HOME, UNLOCK, HOLD and PLAY controls.
- Dedicated yellow CNC soft reset button.
- Direct G-code file loading from the control screen.
- Improved alarm messages and machining diagnostics.
- Dual SD File Manager
- Local pendant and remote FluidNC microSD management.
- Browse, copy, move, rename and delete files.
- Direct G-code selection from either SD card.
- Save and transfer MiniCAM-generated toolpaths.
- Improved compatibility with FluidNC 4.1.1.
- SmartCheck Diagnostics
- Graphical GPIO configuration overview.
- Organized axis, spindle, probe and limit switch sections.
- Real-time status of reported probe and limit inputs.
- Improved error and alarm reporting.
- Digital Twin & MiniCAM
- Improved G-code preview and simulation.
- Enhanced compatibility with Fusion 360 and FlatCAM toolpaths.
- Support for G-code preview and transfer up to 512 KiB.
---

Developed by MyMiniCNC for the FluidNC community.

Copyright © 2026 MyMiniCNC.
