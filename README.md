# Project Cascadia — iPad 4 (Apple A6X)

A fork of [Project Cascadia](https://github.com/rzxvx/Project-Cascadia)
narrowed to one device: the **iPad 4** (iPad3,6 / p103ap), Apple A6X
(S5L8955X). The iPad 4 work lives on branch `ipad4-p103`, as the P103 board of
Cascadia's A5 tree.

Cascadia runs native, mainline Linux on Apple's own tablets and phones. This
fork keeps only the iPad 4 board and the shared A5/A6X plumbing it needs; for
every other device (iPad mini 1, iPad 2, iPad 7, the A12/A13 phones, …) see
the upstream project.

## iPad 4 (iPad3,6 / p103ap) — Apple A6X (S5L8955X)

Experimental; bring-up in RAM. Working today:

- both cores, up to 1392 MHz, with CPU-frequency scaling and suspend/resume
- the display and backlight, multi-touch
- Wi-Fi (2.4 + 5 GHz) and Bluetooth
- speakers, the microphone and headphones
- accelerometer, compass, light sensor
- battery and charging
- the SGX554MP4 GPU (basic acceleration)

Still open: a fully stable 3D GPU, hardware video decode, a stand-alone boot
chain, and a permanent install on the iPad's own flash.

Status and notes: [BRINGUP-STATUS.md](BRINGUP-STATUS.md) ·
[devices/a5/docs/research/p103-status.md](devices/a5/docs/research/p103-status.md).

## Building

From the repository's top, through Cascadia's own entry point, using the A5
tree's P103 board. The exact invocation and host requirements are in the
status and research notes above; build products and Apple's files stay out of
git (each tree builds into its own `build/`, and the boot chain is derived
from an IPSW, or Apple's CDN, on your machine). No Apple binaries are
committed here.

## Credits

Built entirely on Project Cascadia by **rzxvx** and its contributors, which
in turn builds on Corellium's Project Sandcastle (the Z2 multi-touch driver
and protocol), axi0mX's checkm8 BootROM exploit, and the wider Apple-on-Linux
community. See the upstream
[README](https://github.com/rzxvx/Project-Cascadia#credits) for the full
list.

## License

GPL-2.0 ([LICENSE](LICENSE)) for every file that does not name a licence of
its own; a file's `SPDX-License-Identifier` header takes precedence. The Mesa
GPU drivers are MIT, like Mesa itself.
