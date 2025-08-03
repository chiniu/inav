# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

INAV is a navigation-capable flight controller firmware for multicopters, airplanes, and other aircraft. It's built in C/C++ and targets ARM microcontrollers (STM32 F4/F7/H7 and AT32).

## Build System and Common Commands

### Building the firmware
```bash
# Initial setup (first time only)
mkdir build && cd build
cmake ..

# Build specific target
make MATEKF405

# Build multiple targets in parallel
make -j $(($(nproc)-1)) MATEKF405 MATEKF722

# Build all targets (warning: takes a long time)
make

# Clean specific target
make clean_MATEKF405

# Clean all targets
make clean
```

### Alternative build with ninja (faster)
```bash
cd build
cmake -GNinja ..
ninja MATEKF405 MATEKF722
```

### Docker-based build
```bash
# Build using Docker (handles toolchain automatically)
./build.sh MATEKF405
```

### Testing
```bash
# Run unit tests from root directory
cd build
cmake -DTOOLCHAIN=none ..
make test
```

### Documentation generation
```bash
# Generate PDF documentation
./build_docs.sh
```

## High-Level Architecture

### Core Directory Structure
- `src/main/` - Main firmware source code
  - `fc/` - Flight controller core (settings, CLI, tasks, MSP protocol)
  - `flight/` - Flight control algorithms (PID, mixer, IMU, failsafe)
  - `navigation/` - Navigation and position control (GPS, waypoints, RTH)
  - `sensors/` - Sensor drivers and processing (gyro, accelerometer, compass, barometer)
  - `drivers/` - Hardware abstraction layer and peripheral drivers
  - `io/` - Input/output systems (OSD, GPS, telemetry, serial)
  - `rx/` - Radio receiver protocols (SBUS, CRSF, etc.)
  - `telemetry/` - Telemetry output protocols
  - `target/` - Board-specific configurations and pin mappings

### Key Components
- **Flight Controller Core** (`fc/`): Configuration management, CLI interface, task scheduling, and MSP communication protocol
- **Flight Control** (`flight/`): PID controllers, motor mixing, IMU processing, and safety systems
- **Navigation System** (`navigation/`): GPS-based navigation, waypoint missions, return-to-home, position hold
- **Sensor Framework** (`sensors/`): Sensor initialization, calibration, and data processing
- **Hardware Abstraction** (`drivers/`): Low-level drivers for timers, serial ports, SPI/I2C, and board-specific hardware

### Target System
Each flight controller board has its own target directory under `src/main/target/` containing:
- `target.h` - Pin definitions and hardware configuration
- `target.c` - Board initialization code
- `config.c` - Default settings for the board
- `CMakeLists.txt` - Build configuration

### Build Configuration
- Uses CMake as the primary build system
- Supports multiple toolchains (ARM cross-compiler, host compiler for tests)
- Automatic toolchain download from ARM if not present
- Supports both make and ninja build backends

### Key Features Implemented
- Multi-platform support (multicopter, fixed-wing, rovers, boats)
- Advanced navigation (waypoints, return-to-home, position hold)
- Multiple sensor support (GPS, compass, barometer, rangefinder, optical flow)
- Comprehensive OSD system with DJI compatibility
- Telemetry protocols (MAVLink, SmartPort, CRSF)
- Programming framework with logic conditions and global variables
- Blackbox flight data recording

## Important Notes
- F411-based targets are deprecated and not supported in INAV 8+
- The build system automatically downloads the ARM GCC toolchain if not present
- Use `COMPILER_VERSION_CHECK=OFF` cmake flag to use system compiler instead
- The firmware is designed for real-time operation with strict timing requirements
- Most configuration is done through the INAV Configurator GUI application