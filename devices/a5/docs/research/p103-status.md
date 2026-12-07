<!-- SPDX-License-Identifier: GPL-2.0 -->
<!-- Copyright (C) 2026 Danro / danrogit -->
# iPad 4 Wi-Fi + Cellular (iPad3,6 / P103AP, A6X): status

`./cascadia p103 ...` builds this board: `dts/p103ap.dts`, `config/p103ap.config`, and the P102's A6X loader
flags, early boot console and tools.  Measured on one P103 running iOS 8.4.1 (12H321), with Linux in RAM.

## How it differs from the P102 (iPad3,5)

Same SoC (S5L8955X), panel, D2018 PMU, Z2 digitizer on SPI3, BCM4334 Wi-Fi/Bluetooth, buttons and
framebuffer address.  What the P103 tree changes:

| | P102 (`p102ap.dts`) | P103 (`p103ap.dts`) |
|---|---|---|
| compatible | `apple,ipad3,5` | `apple,ipad3,6`, `apple,p103ap` |
| accelerometer | not described | ST LIS331DLH at i2c2 0x19, mount matrix `1,0,0; 0,-1,0; 0,0,1` |
| speakers | not described | MCA0 + 2x CS35L19, `apple,s5l8955x-audio` ([p103-audio.md](p103-audio.md)) |
| GPU | `apple,s5l8940x-sgx` + `apple,cores` | `apple,s5l8955x-sgx`, idle until `apple_sgx.stage=` ([p103-gpu.md](p103-gpu.md)) |
| NAND | 4 CAUs x 2088 blocks x 128 pages | 4 CAUs x 1056 blocks x 256 pages (16 KiB pages, page bits 8, block bits 11); node **disabled** |
| touch firmware | `P102.mtprops` | `P103.mtprops` (from the iPad's `/usr/share/firmware/multitouch/`) |
| Bluetooth address | a per-unit `local-bd-address` | none (per unit; leave it to the chip or set it yourself) |

Memory: System RAM ends at 0xBDAFFFFF and iBoot's framebuffer starts at 0xBDB00000, as on the P102.  The
DRAM below starts at 0x80000000 (Linux booted by another loader reported 0x80200000-0xBDAFFFFF with a small
hole it reserved for itself).

## What works (measured on a P103)

- Boot to a shell, framebuffer console, USB gadget (serial + network), both cores (PMGR core enable).
- Wi-Fi: BCM4334 on HSIC port 2 (USB 0a5c:bd1a).  The chip does not start without its NVRAM; over USB the
  NVRAM has to be inside the firmware image: `scripts/trx-add-nvram.py <fw.trx> <nvram.txt> <out>` with the
  firmware and NVRAM of the module iOS uses on that unit.  The 4-way handshake offload is unreliable: use
  `brcmfmac feature_disable=0x2000` (host supplicant).  Scans 2.4 and 5 GHz, joins WPA2.
- Touch: the Z2 digitizer through userspace `z2-boot` with the panel's own calibration (`mtcal`, from the
  iPad's iOS) and PMU GPIO0 as its 32 kHz clock.  Stage 2 starts it with the P102 preset (`-J`) and
  `P103.mtprops`; that exact path is new for the P103 and untested.
- Buttons: Home 0, Hold 1, Volume Up 3, Volume Down 12 (SoC GPIO, active low), as on the P102.
- Accelerometer: `iio:device*`, flat reads about (0, 0, -1 g) before the mount matrix.
- Battery gauge (HDQ), backlight (D2018 WLED: 11-bit value, 0xd8 bits 10:3 then 0xd9 bits 2:0; 0xdc = 0x3f).
- Speakers: both play; capped at -6 dB in the device tree.
- GPU: SGX554MP4, CORE_ID 0x011a4301, revision 1.2.5, 4 cores.  Stages A-C pass: power and init, the
  microkernel (core clock about 330 MHz by its heartbeat), 2D fills, copies, turns and zooms checked pixel
  for pixel.
- NAND (read-only, from a kernel with a P103 geometry): the VFL and SFTL of iOS read, the LwVM System
  partition mounts as HFS+.  Not in this tree's kernel yet (the node is disabled).
- CPU at 1392 MHz on both cores, from the PMGR performance rows iBoot leaves (600 / 1008 / 1200 / 1392 MHz),
  the ones the P102's `apple_cpufreq` node selects.

## What does not work yet

- **The boot chain.**  The P102's iBEC auto-go hook (`scripts/patch-ibec-autogo-p102.py`) does not carry
  over as is: the P103's iBEC (iBoot-2261.30.37, "iBEC for p103") has the same hook bytes at 0x25AA4, but the
  trampoline area at 0x45400 holds PMGR table data after 0x54 bytes, so the trampoline needs another home,
  and the NAND-init and cache-flush addresses it calls need checking.  The `upgrade`-path sites are in
  [p103-boot.md](p103-boot.md).  `./cascadia p103 firmware` refuses to run until this is done.
- **NAND in this kernel**: `mtd-apple-h2fmi`'s `apple,s5l8955x-fmi` geometry is the P102's; the P103 needs
  its own (above) before the node can be enabled.  The userspace tools are built with `-DPPN_P103` (read side
  only); the P102's NAND writers are not built for it.
- **Bluetooth**: the chip powers up (PMU GPIO 2) but answers nothing on UART3 ([p103-bluetooth.md](p103-bluetooth.md)).
- GPU stage D (the turned scanout copy on the 2D engine) needs a simpledrm with a rotation + accel hook,
  which this kernel does not have; Mesa / 3D not started on the 554.
- Cellular modem, cameras, headphone jack, microphones, poweroff (the A6X has no power-off handler; `reboot`
  works).
