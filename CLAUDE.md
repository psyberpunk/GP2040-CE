# CLAUDE.md - GP2040-CE

## Project Overview

GP2040-CE (Community Edition) is a multi-platform gamepad firmware for RP2040-based microcontrollers (Raspberry Pi Pico, etc.). It supports PC, PS3, PS4, PS5, Nintendo Switch, Xbox One, Xbox 360, Steam Deck, MiSTer, and Android with sub-1ms input latency.

The project has two main components:
- **Firmware**: C/C++17 embedded code targeting RP2040
- **Web Configurator**: React 18 + TypeScript web UI for device configuration

## Repository Structure

```
src/              C++ firmware source (main.cpp, gp2040.cpp, gamepad.cpp)
  addons/         Optional features (turbo, SOCD, macros, etc.)
  drivers/        Protocol drivers (XInput, PS4, PS5, Switch, etc.)
  display/        Display/UI rendering
headers/          C/C++ header files (mirrors src/ structure)
www/              React web configurator (TypeScript, Vite, Bootstrap)
  src/            React components, pages, services, store (Zustand)
  server/         Express.js mock API server for development
lib/              Third-party libraries (TinyUSB, nanopb, NeoPico, etc.)
configs/          Board-specific configurations (55+ boards)
proto/            Protocol buffer definitions (enums.proto, config.proto)
```

## Build Commands

### Firmware (C/C++)

Requires: Pico SDK 2.2.0, arm-none-eabi-gcc, CMake 3.10+

```bash
export PICO_SDK_PATH=/path/to/pico-sdk
export GP2040_BOARDCONFIG=Pico   # default board; 55+ configs available in configs/

cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
# Output: build/GP2040-CE_<version>_<BoardConfig>.uf2
```

### Web Configurator

Requires: Node.js 20.x

```bash
cd www
npm ci                  # Install dependencies (use ci, not install)
npm run build           # Full build: proto generation + Vite build + fsdata
npm run dev             # Dev server with Express mock backend
npm run dev-board       # Dev against physical board at 192.168.7.1
```

### Lint and Format

```bash
cd www
npm run lint            # ESLint (TypeScript/React) - must pass with 0 warnings
npm run format          # Prettier formatting
npm run check-locale    # Verify translation completeness
npm run analyze         # Bundle size analysis
```

### Protobuf

```bash
cd www
npm run build-proto     # Regenerate TypeScript bindings from proto/ files
```

Proto definitions live in `proto/enums.proto` and `proto/config.proto`. After modifying these, you must regenerate both the nanopb C code and TypeScript bindings.

## CI Pipeline

- **cmake.yml**: Builds firmware for all 55+ board configs on push/PR to main
- **node.js.yml**: Builds web UI (`npm ci` + `npm run build`), uploads `fsdata.c` artifact

The web build runs first; its `fsdata.c` output is consumed by the firmware build.

## Code Style

### General
- `.editorconfig` enforced: tabs for indentation (size 2), LF line endings, UTF-8
- Markdown/YAML: spaces (2-space indent)
- All source files must include SPDX license headers:
  ```c
  /*
   * SPDX-License-Identifier: MIT
   * SPDX-FileCopyrightText: Copyright (c) 2024 OpenStickCommunity
   */
  ```

### C/C++
- C++17 standard
- Compiled with `-Wall -Wtype-limits`
- Descriptive naming, class-based design
- Respect existing file style conventions

### TypeScript/React
- Single quotes enforced (Prettier + EditorConfig)
- ESLint with TypeScript parser, React 18, i18next plugin
- All user-facing strings must use i18next for localization (11+ languages supported)
- Zustand for state management
- Formik + Yup for forms and validation

## Testing

There are no unit test suites. Validation is done through CI builds (firmware compiles for all board configs) and ESLint/Prettier checks on the web UI. Always verify:
1. `npm run lint` passes with 0 warnings in `www/`
2. `npm run build` succeeds in `www/`
3. Firmware builds with CMake for the target board config

## Key Architectural Notes

- **Board configs** (`configs/<BoardName>/`): Each board has its own pin mappings and feature flags. Default is `Pico`.
- **Addons** (`src/addons/`): Optional features are implemented as addon modules that can be enabled/disabled per board.
- **Drivers** (`src/drivers/`): Each console/platform protocol is a separate driver.
- **Web API**: All endpoints live under `/api`. The web UI is embedded into firmware as `lib/httpd/fsdata.c`.
- **Protobuf config**: Device configuration is serialized via nanopb (C) and protobufjs (TypeScript). Proto files in `proto/` are the source of truth.
- **Git submodules**: `lib/tinyusb` and `lib/pico_pio_usb` are submodules from OpenStickCommunity forks.
