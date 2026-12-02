# Fujifilm X-E2S — Full Firmware Reverse Engineering & Decompilation

Reverse engineering, unpacking, and **Ghidra 12.2 C decompilation (2 functions)** for the **Fujifilm X-E2S** (Unknown, Type 4) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

> **No proprietary firmware binaries are hosted in this repository.** Bring your own official `.DAT` update file.

## Highlights

- **Support Status**: **CFW-FULL (`XOR 0xFF` + Method-4 LZSS)**
- **Firmware Tested**: `FWUP0009.DAT` (v1.17, 53.09 MB)
- **SHA-256**: `a34859b8e7ad2b915bcb77b337ddca4799cc29141a57de88909ee5746c62d424`
- **Ghidra 12.2 Decompilation**: **2 functions** exported across 2 executable code stream(s).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (2 compressed `.c.gz` stream(s)) |
| `README.md` | Firmware summary, stream map, and quick usage |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x16025c.bin` | `0x16025c` | 32-bit | `0x8a0400` | `0x93dca4` | 1 | `decompiled/stream_00_0x16025c.c.gz` |
| `stream_01_0x32025c.bin` | `0x32025c` | 32-bit | `0xf79620` | `0x10e8b6c` | 1 | `decompiled/stream_01_0x32025c.c.gz` |
---

## Quick Usage

```bash
node open-camera-firmware.mjs info FWUP0009.DAT
node open-camera-firmware.mjs unpack FWUP0009.DAT unpacked/
```
