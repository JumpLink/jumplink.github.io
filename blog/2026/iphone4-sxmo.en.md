---
title: "Sxmo on the iPhone 4: Linux on a 2010 phone"
date: 2026-12-19
summary: My iPhone 4 now boots Linux through openiBoot and runs Sxmo with Sway on the SGX535, with touch, Wi-Fi and the buttons working. How it got there, what still does not work, and where the code is.
tags: [iPhone, Linux, Sxmo, openiBoot]
---

The iPhone 4 is from 2010, and I had one lying around. Apple's A4 is a plain ARMv7 core
(S5L8930, Cortex-A8, 512 MiB of RAM, 640x960 display), and open-source boots already knew how
to get into it: limera1n for SecureROM, openiBoot as the bootloader. What was missing was a
kernel and a userland that feel like a phone. Now it runs
[Sxmo](https://sxmo.org): Sway with Swaybar, on an Alpine rootfs that lives in RAM.

![Sxmo running on a white iPhone 4](iphone4-front.webp "Sxmo on the iPhone 4 (N90AP, Apple A4)")

![The iPhone 4 screen showing the Sxmo home screen with Swaybar](sxmo-iphone4.webp "Screenshot: Sxmo on the iPhone 4, Sway with the pixman renderer")

## What works

Tried on the phone itself:

- **Display.** A DRM/KMS driver on the SGX535, so Sway renders with the pixman renderer. There is
  also a framebuffer console that scrolls and fills on the GPU's 2D core.
- **Touch.** Apple's N1 controller, with its firmware extracted from an IPSW.
- **Wi-Fi.** The BCM4329 over SDIO, with Apple's firmware from an IPSW and a driver patch for
  the 2013 firmware.
- **Buttons.** Home, power, volume up/down and the ringer switch, as ordinary input events.
- **The PMU.** Backlight, an ADC (raw battery voltage, light), battery and USB power state, plus
  the accelerometer on the I2C bus.
- **Sxmo.** The full session: the menu on volume up, the system menu on home, lock screen on power.

## What does not work yet

Battery calibration needs a multimeter reading, so the battery percentage is not trusted yet.
There is no cpuidle or proper power management, so it drains while idle. And this is not a phone
in the telephony sense: no modem, calls, camera or sound yet. It is a pocket computer with a
touchscreen, which is exactly what Sxmo is good at.

## How it boots

SecureROM DFU, then limera1n, then openiBoot, then a kernel upload over the openiBoot console,
then a jump into the kernel. The trickiest part was the zImage address: the decompressor rounds
its own address down to 128 MiB for `PHYS_OFFSET`, so a kernel loaded at `0x10000000` only saw
half of the 512 MiB. At `0x04000000` it sees all of it.

The kernel is the `apple-n90` work of archeYR's Linux tree with patches for the SDIO, SPI, I2C and
GPIO controllers, touch, `brcmfmac` and the SGX 2D console. The initramfs is a freestanding
static init that brings up the USB Ethernet gadget and serves a shell, so the phone is reachable
even before Sxmo starts.

## Where it is

The source and the first release are at
[github.com/atoll-os/iphone4-linux](https://github.com/atoll-os/iphone4-linux), including the
kernel patches, the device tree, the initramfs and the Sxmo image builder. The release has the
kernel, the device trees and openiBoot; Apple's firmware is not included, the extractor in the
repository takes it out of an IPSW you own.

Thanks to [kpoxo6op/iphone4-linux](https://github.com/kpoxo6op/iphone4-linux),
[archeYR](https://github.com/archeYR) for the Linux tree, openiBoot and syringe,
[Sxmo](https://sxmo.org) and [postmarketOS](https://postmarketos.org) for the mobile Linux
groundwork, and to everyone who kept these 2010 devices alive.

## Made with AI

Most of the porting work was done by AI agents: the kernel patches, the drivers, the initramfs,
the boot tooling and the scripts. I used several models for it. Claude (Anthropic) did most of the
building and debugging, and models from other providers, run through the coding agent
[OpenCode](https://opencode.ai), took over searching, reading and smaller tasks. I set the goals,
did the hardware steps (DFU, cables, photos) and checked every result on the phone itself. A
driver counts as working only when I have seen it work on the device.

That is the only way a project like this fits between client work. It also means the code needs
a human review before anyone relies on it, so read the patches before you trust them.
