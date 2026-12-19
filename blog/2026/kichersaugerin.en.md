---
title: "Kichersaugerin: a second voice and a robot vacuum that almost didn't make it"
date: 2026-12-19
summary: The Kichersauger now has a female counterpart, the Kichersaugerin, a dancing explorer with her own voice. Getting her onto a second Dreame Z10 Pro meant rooting it, and that went badly wrong. How it came back, and a printable German quick start guide for Valetudo.
tags: [Valetudo, ElevenLabs]
---

A week ago I introduced the [Kichersauger](https://jumplink.eu/en/blog/kichersauger/) here: a
voice pack that makes my Dreame robot vacuum yawn, burp and fear heights. Now there is an
alternative. The **Kichersaugerin** giggles just as much but is a different character. He is a
greedy klutz, she is a dancing explorer. To her the flat is a dance floor, every fluff a treasure,
and whoever lifts her turns her into a ballerina. Like him, she speaks German.

She lives on a second Dreame Z10 Pro that is going to be a gift. Before she could talk there, the
robot needed Valetudo. That went wrong badly enough that for a while it did not boot at all. The
second half of this post is about that.

## What she sounds like

Lifted up: "Oh! I'm floating! Like a ballerina! Please put me back on the floor."

![Lifted up](kichersaugerin-41.mp3)

Lifted up, another variant: "A lift! Like in figure skating! And now please put me down again."

![Lifted up, another variant](kichersaugerin-41-5.mp3)

Found with "Locate": "Psst, down here! It's me, the Kichersaugerin."

![Located](kichersaugerin-45-4.mp3)

The dock empties her: "Now my treasure chest gets emptied! Whoooosh!"

![The dock empties her](kichersaugerin-110.mp3)

Switching off: "Good night … I'm dreaming of dancing."

![Switching off](kichersaugerin-200.mp3)

All lines are in
[`kichersaugerin/sayings.txt`](https://github.com/JumpLink/dreame-voice-pack-de/blob/main/kichersaugerin/sayings.txt).

## What's new

The Kichersaugerin has 228 recordings. The situations you hear often come in up to nine versions;
being lifted, for example, has nine. The Kichersauger got the same amount and now also has 228
instead of 189. New variants are always appended, so the existing file numbers stay valid.

The rule from last time still holds: an error message may be funny, but it has to say what is
broken and what to do about it. An AI agent (Claude) wrote the lines for both voices. A second
custom voice at [ElevenLabs](https://elevenlabs.io) speaks them, again with Eleven v4 and one take
per line.

Two things changed for the Kichersauger as well:

- **The rotation script is faster.** It used to pick a new variant every five minutes. Now it picks
  one on every status change and, while the robot is driving, every minute. Lift it twice in a row
  and you usually hear two different lines.
- **The Wi-Fi setup fits Valetudo.** The stock announcement says "go back to the app". With Valetudo
  there is no app, you open `192.168.5.1` in a browser. Both voices now say so.

## Installing

Same as the Kichersauger, with a different address and code:

1. In Valetudo open **Robot Settings → Misc Settings → Voice packs**.
2. Enter the URL
   `https://github.com/JumpLink/dreame-voice-pack-de/raw/main/kichersaugerin/voice.tar.gz`,
   the language code `KICHERIN` and as hash the content of
   [`kichersaugerin/HASH.txt`](https://github.com/JumpLink/dreame-voice-pack-de/blob/main/kichersaugerin/HASH.txt).
3. Click **Set Voice Pack**, then press **Locate**.

The rotation script takes the Kichersaugerin's folder as an argument; the
[README](https://github.com/JumpLink/dreame-voice-pack-de#abwechslung) shows how.

## The second robot: rooted, bricked, recovered

I rooted the first Z10 Pro myself, following
[Valetudo's guide](https://valetudo.cloud/pages/installation/dreame). For the second one I let AI
agents do the work. I watched, plugged cables and pressed buttons.

That went fine up to the install: root shell over UART, backup, firmware on the robot. Then the
agent wrote and ran an install script. It copied the files one by one over HTTP instead of
extracting the archive on the robot, and the execute bits got lost on the way. The firmware's
`install.sh` only runs the bootloader patch if `patchBL.sh` is executable. Otherwise it skips the
patch without an error and writes the rooted system anyway. The unpatched bootloader then rejected
the unsigned system, and the robot went into a reboot loop.

Up to that point it would have been an easy fix. The bootloader was intact; rewriting the system
would have done. For that the agent started a flashing tool in its "these partitions only" mode.
The tool sent the partition table anyway, and on Allwinner that is exactly the signal to erase the
whole chip. Afterwards nothing was left: no bootloader, no system. Only the two partitions with the
robot's calibration and identity were saved by the bootloader and written back. They matched the
backup bit for bit.

Without a bootloader the chip shows up in its USB mode, FEL. That is how the robot came back:

- **Three small programs instead of a vendor suite.** One loads the bootloader from the factory
  image into RAM only. One reads. One writes exactly the ranges named on the command line and never
  sends the partition table. They are built on
  [libefex](https://github.com/YuzukiTsuru/libefex).
- **Three minutes per try.** With no Linux running, the robot powers off every 180 seconds and stays
  off for 31. Every write had to fit into one window; at 5 MB/s the whole image did.
- **The bootloader last.** As long as it is missing, the robot drops back into FEL by itself, so
  every step could be repeated until everything was verified.

After that it booted the stock firmware, and rooting worked on the second try. This time the archive
was extracted on the robot, and someone looked for the `patchBL:` lines in the log.

Two AI agents did the recovery: mostly Kimi K3.1 Pro at the start, then Claude. Claude also wrote
the notes and tidied up the tools. Both mistakes above were the agents' too, and none of it would
have been undone without me at the hardware. If you want to root a Z10 Pro yourself, the details
are here:

- [Rooting a Dreame Z10 Pro: field notes](https://github.com/JumpLink/dreame-voice-pack-de/blob/main/docs/rooting-z10-pro.md),
  especially the section on the one check that matters
- [Unbricking a Dreame Z10 Pro over FEL/FES from Linux](https://github.com/JumpLink/dreame-voice-pack-de/blob/main/docs/recovery-fel-fes.md),
  with the programs in [`tools/fes`](https://github.com/JumpLink/dreame-voice-pack-de/tree/main/tools/fes)

## A quick start guide that fits Valetudo

A robot given as a gift needs a manual. Dreame's printed one sends you to the Mi Home app, which
does not exist with Valetudo. So I made my own, in German, with the illustrations of the original.

![First card of the quick start guide: fit the side brush and connect the dock](kichersaugerin-schnellstart-1.webp "The first card: setting up")

![Second card: connect to Wi-Fi through 192.168.5.1 and start cleaning](kichersaugerin-schnellstart-2.webp "The second card: Wi-Fi through Valetudo instead of an app")

As a folded A4 sheet, the inside adds what you can set in Valetudo, a maintenance table and help when
something goes wrong:

![Inside of the folded card: Valetudo day to day, maintenance and troubleshooting](kichersaugerin-faltkarte-innen.webp "The inside of the folded card")

Both versions are in the repo:
[karten.pdf](https://github.com/JumpLink/dreame-voice-pack-de/blob/main/schnellstart/karten.pdf)
in the size of the original, and
[faltkarte-a4.pdf](https://github.com/JumpLink/dreame-voice-pack-de/blob/main/schnellstart/faltkarte-a4.pdf)
for double-sided printing. The texts are HTML, a script turns them into PDFs. The illustrations
belong to Dreame; adapt everything else as you like.

If you have a better line for either voice, send a pull request:
[JumpLink/dreame-voice-pack-de](https://github.com/JumpLink/dreame-voice-pack-de).
