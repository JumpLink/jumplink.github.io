---
title: "Kichersauger: a robot vacuum that giggles, yawns and calls for help"
date: 2026-12-12
summary: My Dreame robot vacuum now talks in its own cartoon voice, in German and made for kids. 189 lines, generated with ElevenLabs, plus a small script that rotates them. The voice pack is free, and here is how to install it.
tags: [Valetudo, ElevenLabs]
---

My robot vacuum, a Dreame Z10 Pro, runs [Valetudo](https://valetudo.cloud), so it works without
the manufacturer's cloud. It cleans well, but its announcements sounded like a train station
loudspeaker. Kids don't laugh at that.

![A black robot vacuum with cartoon eyes and eyebrows stuck on, photographed from above](kichersauger-augen.webp "Two stickers, and it looks at you. An AI brightened this photo.")

It already had a face: two eyes and two eyebrows, stuck on. Its dock hides in a kitchen cabinet,
behind the door. When it sets off, it slips out through the gap under the door. A cheeky little
fellow like that deserved better than the train station voice.

Now it yawns when it powers on and is hungry for crumbs. Pick it up and it panics about being afraid
of heights. And when the dock empties it, it burps and says sorry. The voice pack is called
**Kichersauger** (German for "giggle sucker"), it is free on GitHub, and it loads into any Dreame
robot running Valetudo.

## What it sounds like

The lines are German. Here is what it says, translated.

Picked up: "Heeelp, I'm flying! Put me down, put me down! I'm scared of heights!"

![Picked up](kichersauger-41.mp3)

Picked up, another variant: "Hey! I'm not an airplane!"

![Picked up, another variant](kichersauger-41-3.mp3)

Found with "Locate": "Peekaboo! Here I am! You found me!"

![Found](kichersauger-45-2.mp3)

The dock empties it: "Attention, emptying now!", then a burp.

![The dock empties it](kichersauger-110-3.mp3)

Powering off: "Good night … sleep well …", then snoring.

![Powering off](kichersauger-200.mp3)

All lines are in
[`sayings.txt`](https://github.com/JumpLink/dreame-voice-pack-de/blob/main/sayings.txt).

![A robot vacuum with cartoon eyes in front of an open kitchen cabinet that holds its auto-empty dock](kichersauger-station.webp "Its home: the dock in the kitchen cabinet. It drives out under the door. An AI brightened this photo too.")

## The lines

The firmware plays a fixed file for each event, `41.ogg` for example when the wheels leave the
floor. Others already worked out which number means what. The lists by
[Findus23](https://github.com/Findus23/voice_pack_dreame) and
[ccoors](https://github.com/ccoors/dreame_voice_packs) cover 155 announcements, from the startup
sound to errors of the mopping dock.

For each one I wrote a line that fits what is actually happening. Error messages had one rule: the
joke must not hide what is broken. "I can't see a thing! Everything's blurry!" therefore goes on
with "Please clean my camera sensor and restart me." Whoever has to rescue the robot needs to know
how.

The events you hear all the time, like start, done, charging, picked up or stuck, get three lines
each. That makes 189 lines with about 12,000 characters.

## The voice

All of it is spoken by a voice of my own that I set up at [ElevenLabs](https://elevenlabs.io),
cartoonish and a bit robotic. The Eleven v4 model understands stage directions in square brackets.
With `[yawns]` in the text the voice yawns, with `[giggles]` it giggles, with `[burps]` it burps.
This is what a line in `sayings.txt` looks like:

```
41|Wheels suspended (robot lifted up)|[panicked] Hiiilfe, ich fliege! [shouting] Lass mich runter, lass mich runter! [whimpers] Ich hab doch Höhenangst! Bitte stell mich wieder auf den Boden.
```

The directions stay in English, the text is German, and that works surprisingly well. None of the
189 recordings failed, and I did not have to regenerate any.

An AI agent created the files, using the ElevenLabs MCP server to work directly with my account. It
made five samples first, two takes each. Only once I liked those did it do the other 184, one take
each. A build script turns them into mono Ogg files at 22 kHz. It evens out the loudness and puts
150 milliseconds of silence in front, so the robot's amplifier doesn't swallow the first syllable.
Finally it packs everything into a `voice.tar.gz` built reproducibly, so the checksum stays the same
as long as no file changes.

## Variety

Three lines per event are no use if the firmware always plays `41.ogg`. So the pack also ships the
variants as `41-1.ogg`, `41-2.ogg` and `41-3.ogg`, and a small shell script on the robot points
`41.ogg` at a random one of them every five minutes.

Two things mattered to me. The script only swaps a symlink instead of copying files. That writes
next to nothing to the flash storage, which doesn't last forever in a device like this. And it first
asks Valetudo whether the robot is on the move. While it sits in the dock, nothing happens.

Whether the firmware follows a symlink at all was an open question. The test was simple: press
"Locate" in Valetudo. Instead of the first line it said "Peekaboo! Here I am! You found me!", the
second variant. It works.

## A snag with SSH access

To get the script onto the robot you need SSH. The key from rooting was no longer on my computer,
but the root password was. So `ssh-copy-id`, and it worked. Only until the next reboot, though.

On the robot `$HOME` is `/tmp`. That is why `ssh-copy-id` puts the key into a folder that vanishes
on reboot. At boot, `/etc/rc.d/dropbear.sh` copies the keys from `/mnt/misc/authorized_keys` to
`/tmp/.ssh/`. A key only stays if it is there:

```sh
ssh-copy-id root@<robot>
ssh root@<robot> 'tail -n 1 /tmp/.ssh/authorized_keys >> /mnt/misc/authorized_keys'
```

## Try it yourself

You need a Dreame robot with Valetudo. I only tested the Z10 Pro, but other models like the L10 Pro,
W10 or D9 use the same file numbers.

1. In Valetudo, open **Robot Settings → Misc Settings → Voice packs**.
2. Enter `https://github.com/JumpLink/dreame-voice-pack-de/raw/main/voice.tar.gz` as the URL,
   `KICHER` as the language code and the content of
   [`HASH.txt`](https://github.com/JumpLink/dreame-voice-pack-de/blob/main/HASH.txt) as the hash.
3. Click **Set Voice Pack**, then press **Locate**.

The variety script is optional. Without it the robot always says the first line. How to set it up
is in the [README](https://github.com/JumpLink/dreame-voice-pack-de#abwechslung).

If you want a different voice or your own lines, you can rebuild the pack. `scripts/generate.sh`
fetches all files from ElevenLabs with your own API key and voice, `scripts/build.sh` builds the pack
from them.

The scripts are MIT licensed, the lines and audio files CC BY 4.0. Feel free to use them as the base
for a pack of your own, in any language. And if you come up with a better line for an announcement,
send me a pull request:
[JumpLink/dreame-voice-pack-de](https://github.com/JumpLink/dreame-voice-pack-de).
