# 2026-09-19 - Project Setup

## Goal

Set up the firmware development environment for the CH32V003
LED keychain project.

## What I did

- Created the MounRiver Studio project.
- Target MCU: CH32V003
- Added the initial firmware structure.
- Organized the repository into hardware, firmware, assets, and docs.

## Technical decisions

- MounRiver Studio is used for MCU development and debugging.
- Firmware is kept under `firmware/`.
- KiCad files are kept under `hardware/`.
- Project images are kept under `assets/`.

## Problems

- Initially created the Git repository in a different folder.
- Moved the working repository to `D:\MDC_KEYCHAIN`.
- Had to reorganize the existing logo files.

## Result

The repository now has a clean structure and the firmware
development environment is ready.

## Next

- Wait for the wch-linkE arrival
- Test GPIO output.
- Connect an LED.
