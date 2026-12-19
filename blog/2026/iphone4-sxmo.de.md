---
title: "Sxmo auf dem iPhone 4: Linux auf einem Telefon von 2010"
date: 2026-12-19
summary: Mein iPhone 4 bootet jetzt Linux über openiBoot und läuft mit Sxmo und Sway auf dem SGX535, mit Touch, WLAN und Tasten. Wie es dahin kam, was noch fehlt und wo der Code liegt.
tags: [iPhone, Linux, Sxmo, openiBoot]
---

Das iPhone 4 ist von 2010, und hier lag noch eins herum. Apples A4 ist ein ganz normaler
ARMv7-Kern (S5L8930, Cortex-A8, 512 MiB RAM, 640x960 Display), und wie man in ihn hineinkommt,
wusste die Open-Source-Welt schon lange: limera1n für die SecureROM, openiBoot als Bootloader.
Gefehlt hat ein Kernel und ein Userland, das sich wie ein Telefon anfühlt. Jetzt läuft darauf
[Sxmo](https://sxmo.org): Sway mit Swaybar, auf einem Alpine-Rootfs, das komplett im RAM liegt.

![Sxmo auf einem weißen iPhone 4](iphone4-front.webp "Sxmo auf dem iPhone 4 (N90AP, Apple A4)")

![Der Bildschirm des iPhone 4 mit dem Sxmo-Homescreen und der Swaybar](sxmo-iphone4.webp "Screenshot: Sxmo auf dem iPhone 4, Sway mit dem pixman-Renderer")

## Was funktioniert

Am Telefon selbst ausprobiert:

- **Display.** Ein DRM/KMS-Treiber auf dem SGX535, Sway rendert deshalb mit dem
  pixman-Renderer. Daneben gibt es eine Framebuffer-Konsole, die auf dem 2D-Kern der GPU
  scrollt und füllt.
- **Touch.** Apples N1-Controller, mit seiner Firmware aus einem IPSW extrahiert.
- **WLAN.** Der BCM4329 über SDIO, mit Apples Firmware aus einem IPSW und einem Treiber-Patch
  für die Firmware von 2013.
- **Tasten.** Home, Power, Lauter/Leiser und der Stummschalter, als ganz normale
  Eingabeereignisse.
- **Die PMU.** Hintergrundbeleuchtung, ein ADC (rohe Akkuspannung, Licht), Akku- und
  USB-Versorgungszustand, dazu der Beschleunigungssensor am I2C-Bus.
- **Sxmo.** Die volle Session: Menü auf Lauter, Systemmenü auf Home, Sperrbildschirm auf Power.

## Was noch nicht funktioniert

Für die Akku-Kalibrierung fehlt eine Messung mit dem Multimeter, der Akkustand ist also noch
nicht verlässlich. Es gibt keinen cpuidle und keine echte Energieverwaltung, im Leerlauf zieht
es also Strom. Und ein Telefon im klassischen Sinn ist es nicht: kein Modem, keine Anrufe,
keine Kamera, kein Ton. Es ist ein Taschencomputer mit Touchscreen, und genau dafür ist Sxmo
gemacht.

## Wie es bootet

SecureROM-DFU, dann limera1n, dann openiBoot, dann ein Kernel-Upload über die
openiBoot-Konsole und ein Sprung in den Kernel. Am kniffligsten war die zImage-Adresse: Der
Decompressor rundet seine eigene Adresse für `PHYS_OFFSET` auf 128 MiB ab, ein bei
`0x10000000` geladener Kernel sah also nur die Hälfte der 512 MiB. Bei `0x04000000` sieht er
alles.

Der Kernel ist die `apple-n90`-Arbeit aus archeYRs Linux-Tree mit Patches für die SDIO-, SPI-,
I2C- und GPIO-Controller, Touch, `brcmfmac` und die SGX-2D-Konsole. Die Initramfs ist ein
freistehendes statisches Init, das das USB-Ethernet-Gadget hochbringt und eine Shell anbietet,
erreichbar ist das Telefon also auch, bevor Sxmo startet.

## Wo es liegt

Quellcode und das erste Release gibt es unter
[github.com/atoll-os/iphone4-linux](https://github.com/atoll-os/iphone4-linux), mit den
Kernel-Patches, dem Device-Tree, der Initramfs und dem Sxmo-Image-Builder. Das Release enthält
den Kernel, die Device-Trees und openiBoot; Apples Firmware ist nicht dabei, der Extraktor im
Repository holt sie aus einem IPSW, das man selbst besitzt.

Danke an [kpoxo6op/iphone4-linux](https://github.com/kpoxo6op/iphone4-linux),
[archeYR](https://github.com/archeYR) für den Linux-Tree, openiBoot und syringe,
[Sxmo](https://sxmo.org) und [postmarketOS](https://postmarketos.org) für die Grundlage von
Mobile-Linux, und an alle, die diese Geräte von 2010 am Leben gehalten haben.

## Mit KI gemacht

Der größte Teil der Portierung stammt von KI-Agenten: die Kernel-Patches, die Treiber, die
Initramfs, das Boot-Werkzeug und die Skripte. Dafür habe ich mehrere Modelle benutzt. Claude
(Anthropic) hat das meiste gebaut und debuggt, Modelle anderer Anbieter, angesteuert über den
Coding-Agenten [OpenCode](https://opencode.ai), haben das Suchen, Lesen und kleinere Aufgaben
übernommen. Ich habe die Ziele gesetzt, die Handgriffe an der Hardware gemacht (DFU, Kabel,
Fotos) und jedes Ergebnis am Telefon selbst geprüft. Ein Treiber gilt erst als funktionierend,
wenn ich ihn auf dem Gerät habe laufen sehen.

Anders passt so ein Projekt nicht zwischen Kundenarbeit. Es heißt aber auch, dass der Code eine
menschliche Durchsicht braucht, bevor sich jemand darauf verlässt: lest die Patches, bevor ihr
ihnen vertraut.
