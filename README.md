# fujifilm-x-e2s-firmware-tools

Reverse-engineering & Ghidra 12.2 decompilation artifacts for **Fujifilm X-E2S** (`FWUP0009.DAT`, v1.17).

> Part of the **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** project.
> **No proprietary firmware binaries are hosted in this repository.**

## Firmware Summary

| Field | Value |
| :--- | :--- |
| **Camera Model** | Fujifilm **X-E2S** |
| **Processor** | Unknown |
| **Firmware File** | `FWUP0009.DAT` (v1.17, 53.09 MB) |
| **Container Type** | Type 4 |
| **Support Status** | **CFW-FULL (`XOR 0xFF` + Method-4 LZSS)** |
| **SHA-256** | `a34859b8e7ad2b915bcb77b337ddca4799cc29141a57de88909ee5746c62d424` |
| **Decompiled Functions** | **2** (Ghidra 12.2 Headless) |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x16025c.bin` | `0x16025c` | 32-bit | `0x8a0400` | `0x93dca4` | 1 | `decompiled/stream_00_0x16025c.c.gz` |
| `stream_01_0x32025c.bin` | `0x32025c` | 32-bit | `0xf79620` | `0x10e8b6c` | 1 | `decompiled/stream_01_0x32025c.c.gz` |

## Usage

Inspect or unpack your own official `FWUP0009.DAT` with [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware):

```bash
node open-camera-firmware.mjs info FWUP0009.DAT
node open-camera-firmware.mjs unpack FWUP0009.DAT unpacked/
```
