---
title: "Kichersauger: ein Saugroboter, der kichert, gähnt und um Hilfe ruft"
date: 2026-12-12
summary: Mein Dreame-Saugroboter spricht jetzt mit einer eigenen Comic-Stimme, auf Deutsch und für Kinder gemacht. 189 Sprüche, erzeugt mit ElevenLabs, dazu ein kleines Skript, das sie abwechseln lässt. Das Sprachpaket ist frei, und so installierst du es.
tags: [Valetudo, ElevenLabs]
---

Mein Saugroboter, ein Dreame Z10 Pro, läuft mit [Valetudo](https://valetudo.cloud), also ohne
Cloud des Herstellers. Er saugt gut, aber seine Ansagen klangen so sachlich wie eine
Bahnhofsdurchsage. Kinder lachen darüber nicht.

![Ein schwarzer Saugroboter mit aufgeklebten Comic-Augen und Augenbrauen, von oben fotografiert](kichersauger-augen.webp "Zwei Aufkleber, und er schaut. Das Foto hat eine KI aufgehellt.")

Ein Gesicht hatte er schon: zwei Augen und zwei Augenbrauen, aufgeklebt. Seine Station steht
versteckt im Küchenschrank, hinter der Tür. Wenn er losfährt, schlüpft er unten durch den Spalt.
Zu so einem frechen kleinen Kerl passte die Bahnhofsstimme nicht.

Jetzt gähnt er beim Einschalten und hat Hunger auf Krümel. Hebt man ihn hoch, ruft er panisch, dass
er Höhenangst hat. Und wenn die Station ihn leert, rülpst er und entschuldigt sich. Das Sprachpaket
heißt **Kichersauger**, steht frei auf GitHub und lässt sich in jeden Dreame-Roboter mit Valetudo
laden.

## So klingt er

Hochgehoben: „Hiiilfe, ich fliege! Lass mich runter, lass mich runter! Ich hab doch Höhenangst!“

![Hochgehoben](kichersauger-41.mp3)

Hochgehoben, eine andere Variante: „Hey! Ich bin doch kein Flugzeug!“

![Hochgehoben, andere Variante](kichersauger-41-3.mp3)

Gesucht über „Locate“: „Kuckuck! Hier bin ich! Du hast mich gefunden!“

![Gesucht](kichersauger-45-2.mp3)

Die Station leert ihn: „Achtung, jetzt wird abgesaugt!“, dann ein Rülpser.

![Die Station leert ihn](kichersauger-110-3.mp3)

Ausschalten: „Gute Nacht … schlaf schön …“, dann Schnarchen.

![Ausschalten](kichersauger-200.mp3)

Alle Texte stehen in
[`sayings.txt`](https://github.com/JumpLink/dreame-voice-pack-de/blob/main/sayings.txt).

![Ein Saugroboter mit Comic-Augen vor einem offenen Küchenschrank, darin seine Absaugstation](kichersauger-station.webp "Sein Zuhause: die Station im Küchenschrank. Er fährt unter der Tür durch. Auch dieses Foto hat eine KI aufgehellt.")

## Die Texte

Die Firmware spielt für jeden Anlass eine feste Datei ab, `41.ogg` etwa, wenn die Räder in der Luft
hängen. Welche Nummer wofür steht, haben andere schon herausgefunden. Die Listen von
[Findus23](https://github.com/Findus23/voice_pack_dreame) und
[ccoors](https://github.com/ccoors/dreame_voice_packs) kennen 155 Ansagen, vom Startton bis zu
Fehlern der Wischstation.

Für jede habe ich einen Text geschrieben, der zu dem passt, was gerade wirklich passiert. Bei den
Fehlermeldungen gab es eine Regel. Der Witz darf nicht verdecken, was kaputt ist. „Ich seh nix! Alles
verschwommen!“ geht also weiter mit „Bitte putz meinen Kamera-Sensor und starte mich neu.“ Wer den
Roboter befreien soll, muss wissen, wie.

Für die Anlässe, die man ständig hört, wie Start, fertig, laden, hochgehoben oder festgefahren, gibt
es je drei Sprüche. Zusammen sind es 189 Texte mit rund 12.000 Zeichen.

## Die Stimme

Gesprochen hat das alles eine eigene Stimme, die ich bei [ElevenLabs](https://elevenlabs.io)
angelegt habe, comichaft und ein bisschen Roboter. Das Modell Eleven v4 versteht
Regieanweisungen in eckigen Klammern. Steht im Text `[yawns]`, gähnt die Stimme, bei `[giggles]`
kichert sie, bei `[burps]` rülpst sie. So sieht eine Zeile in `sayings.txt` aus:

```
41|Wheels suspended (robot lifted up)|[panicked] Hiiilfe, ich fliege! [shouting] Lass mich runter, lass mich runter! [whimpers] Ich hab doch Höhenangst! Bitte stell mich wieder auf den Boden.
```

Die Anweisungen bleiben englisch, der Text ist deutsch, und das klappt erstaunlich gut. Von 189
Aufnahmen ist keine fehlgeschlagen, ich musste keine neu erzeugen.

Erzeugt hat die Dateien ein KI-Agent, der über den MCP-Server von ElevenLabs direkt auf mein Konto
zugreift. Er hat zuerst fünf Proben gemacht, je zwei Fassungen. Erst als die mir gefielen, kamen
die übrigen 184 dran, je eine Fassung. Ein Build-Skript macht daraus Ogg-Dateien in Mono mit 22 kHz.
Es gleicht die Lautstärke an und setzt 150 Millisekunden Stille davor, damit der Verstärker des
Roboters die erste Silbe nicht verschluckt. Am Ende packt es alles in eine `voice.tar.gz`, die
reproduzierbar gebaut wird. So bleibt die Prüfsumme gleich, solange sich keine Datei ändert.

## Abwechslung

Drei Sprüche pro Anlass bringen nichts, wenn die Firmware immer `41.ogg` abspielt. Deshalb liegen
die Varianten zusätzlich als `41-1.ogg`, `41-2.ogg` und `41-3.ogg` im Paket, und ein kleines
Shell-Skript auf dem Roboter lässt `41.ogg` alle fünf Minuten auf eine zufällige davon zeigen.

Zwei Dinge waren mir dabei wichtig. Das Skript tauscht nur einen Symlink, statt Dateien zu kopieren.
Das schreibt so gut wie nichts auf den Flash-Speicher, der in so einem Roboter nicht ewig hält. Und
es fragt vorher bei Valetudo nach, ob der Roboter unterwegs ist. Steht er in der Station, passiert
nichts.

Ob die Firmware einem Symlink überhaupt folgt, war offen. Der Test war einfach: In Valetudo auf
„Locate“ drücken. Statt der ersten Ansage kam „Kuckuck! Hier bin ich! Du hast mich gefunden!“, die
zweite Variante. Es klappt.

## Ein Stolperstein beim SSH-Zugang

Um das Skript auf den Roboter zu bekommen, braucht man SSH. Der Schlüssel vom Rooten lag nicht mehr
auf meinem Rechner, das Root-Passwort aber schon. Also `ssh-copy-id`, und es ging. Allerdings nur
bis zum nächsten Neustart.

Auf dem Roboter ist `$HOME` nämlich `/tmp`. `ssh-copy-id` legt den Schlüssel deshalb in einen Ordner,
der beim Neustart verschwindet. Beim Booten kopiert `/etc/rc.d/dropbear.sh` die Schlüssel aus
`/mnt/misc/authorized_keys` nach `/tmp/.ssh/`. Dauerhaft bleibt ein Schlüssel nur dort:

```sh
ssh-copy-id root@<roboter>
ssh root@<roboter> 'tail -n 1 /tmp/.ssh/authorized_keys >> /mnt/misc/authorized_keys'
```

## Selbst ausprobieren

Du brauchst einen Dreame-Roboter mit Valetudo. Getestet habe ich nur das Z10 Pro, andere Modelle
wie L10 Pro, W10 oder D9 nutzen aber dieselben Dateinummern.

1. In Valetudo **Robot Settings → Misc Settings → Voice packs** öffnen.
2. Als URL `https://github.com/JumpLink/dreame-voice-pack-de/raw/main/voice.tar.gz` eintragen, als
   Language code `KICHER` und als Hash den Inhalt von
   [`HASH.txt`](https://github.com/JumpLink/dreame-voice-pack-de/blob/main/HASH.txt).
3. **Set Voice Pack** klicken, dann **Locate** drücken.

Das Abwechslungs-Skript ist optional. Ohne es spricht der Roboter immer den ersten Spruch. Wie du es
einrichtest, steht im
[README](https://github.com/JumpLink/dreame-voice-pack-de#abwechslung).

Wer eine andere Stimme oder eigene Texte will, kann das Paket neu bauen. `scripts/generate.sh` holt
mit dem eigenen API-Schlüssel und der eigenen Stimme von ElevenLabs alle Dateien, `scripts/build.sh`
baut daraus das Paket.

Die Skripte stehen unter MIT, Texte und Audiodateien unter CC BY 4.0. Nimm sie gern als Grundlage für
ein eigenes Paket. Und wenn dir ein besserer Spruch für eine Ansage einfällt, schick mir einen Pull
Request: [JumpLink/dreame-voice-pack-de](https://github.com/JumpLink/dreame-voice-pack-de).
