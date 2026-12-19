---
title: "Kichersaugerin: eine zweite Stimme und ein Saugroboter, der fast hinüber war"
date: 2026-12-19
summary: Zum Kichersauger gibt es jetzt eine Kichersaugerin, eine tanzende Entdeckerin mit eigener Stimme. Dafür musste ein zweiter Dreame Z10 Pro gerootet werden, und das ging gründlich schief. Wie er zurückkam, und eine deutsche Schnellstart-Anleitung für Valetudo zum Ausdrucken.
tags: [Valetudo, ElevenLabs]
---

Vor einer Woche habe ich hier den [Kichersauger](https://jumplink.eu/de/blog/kichersauger/) vorgestellt: ein Sprachpaket,
mit dem mein Dreame-Saugroboter gähnt, rülpst und Höhenangst hat. Jetzt gibt es eine Alternative.
Die **Kichersaugerin** kichert genauso viel, ist aber ein anderer Charakter. Er ist ein
verfressener Tollpatsch, sie eine tanzende Entdeckerin. Für sie ist die Wohnung eine Tanzfläche,
jeder Fussel ein Schatz, und wer sie hochhebt, macht sie zur Ballerina.

Sie spricht auf einem zweiten Dreame Z10 Pro, der verschenkt wird. Bevor sie dort sprechen
konnte, musste der Roboter Valetudo bekommen. Dabei ging so viel schief, dass er eine Weile gar
nicht mehr startete. Davon handelt der zweite Teil.

## So klingt sie

Hochgehoben: „Oh! Ich schwebe! Wie eine Ballerina! Bitte stell mich wieder auf den Boden.“

![Hochgehoben](kichersaugerin-41.mp3)

Hochgehoben, eine andere Variante: „Hebefigur! Wie beim Eiskunstlauf! Und jetzt bitte wieder runter.“

![Hochgehoben, andere Variante](kichersaugerin-41-5.mp3)

Gesucht über „Locate“: „Psst, hier unten! Ich bin's, die Kichersaugerin.“

![Gesucht](kichersaugerin-45-4.mp3)

Die Station leert sie: „Jetzt wird meine Schatzkiste geleert! Wuuusch!“

![Die Station leert sie](kichersaugerin-110.mp3)

Ausschalten: „Gute Nacht … ich träume vom Tanzen.“

![Ausschalten](kichersaugerin-200.mp3)

Alle Texte stehen in
[`kichersaugerin/sayings.txt`](https://github.com/JumpLink/dreame-voice-pack-de/blob/main/kichersaugerin/sayings.txt).

## Was neu ist

Die Kichersaugerin hat 228 Aufnahmen. Die Anlässe, die man oft hört, gibt es in bis zu neun
Fassungen. Hochgehoben wird sie zum Beispiel neun Mal anders. Der Kichersauger hat dieselbe Menge
bekommen, auch er hat jetzt 228 statt 189 Aufnahmen. Neue Varianten kommen immer hinten dazu, so
bleiben die alten Dateinummern gültig.

Die Regel von damals gilt weiter: Eine Fehlermeldung darf witzig sein, muss aber sagen, was kaputt
ist und was zu tun ist. Die Texte für beide Stimmen hat ein KI-Agent (Claude) geschrieben. Gesprochen hat sie eine zweite eigene Stimme bei
[ElevenLabs](https://elevenlabs.io), wieder mit Eleven v4 und einer Aufnahme pro Zeile.

Zwei Dinge haben sich auch beim Kichersauger geändert:

- **Das Abwechslungs-Skript ist schneller.** Bisher wählte es alle fünf Minuten eine neue Variante.
  Jetzt wählt es bei jedem Wechsel des Status und, solange der Roboter fährt, jede Minute. Wer ihn
  zweimal hintereinander hochhebt, hört meist zwei verschiedene Sätze.
- **Die WLAN-Einrichtung passt zu Valetudo.** Die Original-Ansage sagt „Zurück zur App“. Mit
  Valetudo gibt es keine App, man öffnet im Browser `192.168.5.1`. Das sagen beide Stimmen jetzt
  auch so.

## Installieren

Wie beim Kichersauger, nur mit anderer Adresse und anderem Kürzel:

1. In Valetudo **Robot Settings → Misc Settings → Voice packs** öffnen.
2. Als URL
   `https://github.com/JumpLink/dreame-voice-pack-de/raw/main/kichersaugerin/voice.tar.gz`
   eintragen, als Language code `KICHERIN` und als Hash den Inhalt von
   [`kichersaugerin/HASH.txt`](https://github.com/JumpLink/dreame-voice-pack-de/blob/main/kichersaugerin/HASH.txt).
3. **Set Voice Pack** klicken, dann **Locate** drücken.

Das Abwechslungs-Skript bekommt den Ordner der Kichersaugerin als Argument, das
[README](https://github.com/JumpLink/dreame-voice-pack-de#abwechslung) zeigt, wie.

## Der zweite Roboter: gerootet, gebrickt, gerettet

Den ersten Z10 Pro habe ich selbst gerootet, nach der
[Anleitung von Valetudo](https://valetudo.cloud/pages/installation/dreame). Beim zweiten habe ich
KI-Agenten die Arbeit machen lassen. Ich habe zugesehen, Kabel gesteckt und Tasten gedrückt.

Das ging bis zur Installation gut: Root-Konsole über UART, Backup, Firmware auf dem Roboter. Dann
hat der Agent ein Installationsskript geschrieben und laufen lassen. Es hat die Dateien einzeln über HTTP
übertragen, statt das Archiv auf dem Roboter zu entpacken. Dabei gingen die Ausführungsrechte
verloren. Das `install.sh` der Firmware führt den Patch für den Bootloader aber nur aus, wenn
`patchBL.sh` ausführbar ist. Sonst überspringt es ihn ohne Fehlermeldung und schreibt das gerootete
System trotzdem. Der unveränderte Bootloader hat das unsignierte System danach abgelehnt, und der
Roboter startete im Kreis neu.

Bis dahin wäre das gut zu reparieren gewesen. Der Bootloader war heil, man hätte nur das System
neu schreiben müssen. Dazu hat der Agent ein Flash-Werkzeug im Modus „nur diese Partitionen“
gestartet. Das Werkzeug schickte trotzdem die Partitionstabelle mit, und bei Allwinner ist genau
das das Signal, den ganzen Speicher zu löschen. Danach war nichts mehr da: kein Bootloader, kein
System. Nur die beiden Partitionen mit der Kalibrierung und der Identität des Roboters hat der
Bootloader vorher gesichert und wieder zurückgeschrieben. Sie waren Bit für Bit gleich mit dem
Backup.

Ohne Bootloader meldet sich der Chip im USB-Modus FEL. Darüber kam der Roboter zurück:

- **Drei kleine Programme statt einer Hersteller-Suite.** Eines lädt den Bootloader aus dem
  Werksimage nur in den Arbeitsspeicher. Eines liest. Eines schreibt genau die Bereiche, die auf der
  Kommandozeile stehen, und schickt nie die Partitionstabelle. Sie bauen auf
  [libefex](https://github.com/YuzukiTsuru/libefex) auf.
- **Drei Minuten Zeit.** Läuft kein Linux, schaltet sich der Roboter alle 180 Sekunden aus und
  bleibt 31 Sekunden aus. Jeder Schreibvorgang musste in so ein Fenster passen, und bei 5 MB/s
  passte das ganze Image hinein.
- **Den Bootloader zuletzt.** Solange er fehlt, landet der Roboter von selbst wieder im FEL-Modus.
  So ließ sich jeder Schritt wiederholen, bis alles geprüft war.

Danach startete er mit der Werksfirmware, und das Rooten klappte beim zweiten Versuch. Diesmal mit
dem Archiv auf dem Roboter entpackt und mit einem Blick auf die `patchBL:`-Zeilen im Log.

Die Rettung haben zwei KI-Agenten gemacht: anfangs vor allem Kimi K3.1 Pro, danach Claude. Claude
hat auch die Notizen geschrieben und die Werkzeuge aufgeräumt. Beide Fehler oben stammen von den
Agenten, und ohne mich an der Hardware wäre keiner davon wieder gutgemacht worden. Wer selbst einen
Z10 Pro rooten will, findet die Einzelheiten hier (auf Englisch):

- [Rooting a Dreame Z10 Pro: field notes](https://github.com/JumpLink/dreame-voice-pack-de/blob/main/docs/rooting-z10-pro.md),
  vor allem der Abschnitt über die eine Prüfung, auf die es ankommt
- [Unbricking a Dreame Z10 Pro over FEL/FES from Linux](https://github.com/JumpLink/dreame-voice-pack-de/blob/main/docs/recovery-fel-fes.md),
  mit den Programmen in [`tools/fes`](https://github.com/JumpLink/dreame-voice-pack-de/tree/main/tools/fes)

## Eine Schnellstart-Anleitung, die zu Valetudo passt

Ein verschenkter Roboter braucht eine Anleitung. Die gedruckte von Dreame schickt einen aber in die
Mi-Home-App, und die gibt es mit Valetudo nicht. Also habe ich eine eigene gemacht, auf Deutsch und
mit den Abbildungen des Originals.

![Erste Karte der Schnellstart-Anleitung: Seitenbürste montieren und Station anschließen](kichersaugerin-schnellstart-1.webp "Die erste Karte: aufbauen")

![Zweite Karte: mit dem WLAN verbinden über 192.168.5.1 und Reinigung starten](kichersaugerin-schnellstart-2.webp "Die zweite Karte: WLAN über Valetudo statt App")

Als A4-Blatt zum Falten kommt innen noch dazu, was man in Valetudo einstellen kann, eine
Pflegetabelle und Hilfe, wenn etwas hakt:

![Innenseite der Faltkarte: Valetudo im Alltag, Pflege und Hilfe bei Problemen](kichersaugerin-faltkarte-innen.webp "Die Innenseite der Faltkarte")

Beide Fassungen liegen im Repo:
[karten.pdf](https://github.com/JumpLink/dreame-voice-pack-de/blob/main/schnellstart/karten.pdf)
im Format des Originals und
[faltkarte-a4.pdf](https://github.com/JumpLink/dreame-voice-pack-de/blob/main/schnellstart/faltkarte-a4.pdf)
zum beidseitigen Drucken. Die Texte sind HTML, ein Skript macht daraus die PDFs. Die Abbildungen
gehören Dreame, alles andere darfst du anpassen.

Wenn dir für eine der beiden Stimmen ein besserer Satz einfällt, schick einen Pull Request:
[JumpLink/dreame-voice-pack-de](https://github.com/JumpLink/dreame-voice-pack-de).
