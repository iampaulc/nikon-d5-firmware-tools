# Nikon D5 — Firmware Reverse Engineering & Ghidra 12.2 Decompilation

Complete Gen 2 container decryption (`0x20` digest + `0x20` spaces + 3-table XOR), CRC-16 (`0x1021`) verification, and **Ghidra 12.2 C decompilation (13620 functions)** for the **Nikon D5** (`D5__0150.bin`) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

## Highlights

- **Support Status**: **PARTIAL (READ-ONLY)** — Gen 2 (`0x00..0x20` header digest unverified for re-signing)
- **Processor**: `ARM:LE:32:v7`
- **Firmware Tested**: `D5__0150.bin` (45.94 MB)
- **SHA-256**: `1ee03f97a7a63eecf21af6cdcd944aa69dc2ed419f08e3a1ab9da43e1559d030`
- **Package CRC-16**: `0x479e` (OK)
- **Modules**: `a870_013000.bin`, `_wt5160_.bin`, `_tpcy_0009.bin`, `b870_150.bin`
- **Ghidra 12.2 Decompilation**: **13620 functions** exported (`decompiled/b870_150.c.gz`).

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (`b870_150.c.gz` + `functions_index.txt`) |
| `README.md` | Firmware summary, module map, and quick usage |

## Quick Usage

```bash
node open-camera-firmware.mjs info D5__0150.bin
node open-camera-firmware.mjs unpack D5__0150.bin unpacked/
```
