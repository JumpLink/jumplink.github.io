---
title: "VibeOS auf dem OnePlus 6T: telefonieren, fotografieren, Mainline-Kernel"
date: 2026-12-02
summary: Mein OnePlus 6T läuft mit VibeOS auf einem aktuellen Mainline-Kernel. Der Akku hält deutlich länger, die Kamera ist brauchbar, und Telefonieren über 2G und 4G klappt. Was noch fehlt, wo die Patches liegen und wem ich danke.
tags: [VibeOS, GNOME, Linux]
---

Das OnePlus 6T habe ich mir vor einer Weile für [Nura](https://nura.eco) und
[postmarketOS](https://postmarketos.org) geholt und eine Zeit lang auch als Hauptgerät benutzt. Ganz
glücklich war ich damit nicht: Die Kamera war kaum zu gebrauchen, und Telefonieren klappte mal und mal
nicht. Inzwischen sieht das anders aus. Der Akku hält deutlich länger, die Kamera macht brauchbare
Bilder, und Anrufe über 2G und 4G funktionieren bei mir bisher ohne Probleme. Und das alles auf einem
aktuellen Mainline-Kernel. Den Rest habe ich von KI-Agenten portieren und patchen lassen.

Das System obendrauf ist [VibeOS](https://github.com/pulpoff/vibeos) von pulpoff, ein Handy-System auf
Basis von Debian und GNOME, das er selbst mit KI-Hilfe baut. Gemeinsam optimieren wir GNOME für die
Bedienung per Touch, mit dem Ziel, es auf das Niveau von iOS und Android zu heben. Dazu gehören ein
Startbildschirm, eine App-Übersicht, Gesten, ein Sperrbildschirm und eigene Apps für Telefon,
Nachrichten, Kamera und Browser. Darunter liegt das GNOME vom Desktop, normale GNOME-Apps laufen also
einfach mit.

Das 6T (Codename *fajita*, Snapdragon 845) ist dafür ein dankbares Gerät. Gebraucht kostet es wenig,
und obwohl es schon ein paar Jahre alt ist, hat meins 8 GB RAM. Das reicht für ein volles GNOME
locker. Und dank [sdm845-mainline](https://gitlab.com/sdm845-mainline/linux) läuft auf dem
Snapdragon 845 ein echter Mainline-Kernel, bei mir derzeit 7.4.

![Ein OnePlus 6T in der Hand, auf dem Bildschirm die Kamera-App von VibeOS mit dem Live-Bild der Tastatur dahinter](oneplus-6t-vibeos.webp "Die Kamera-App von VibeOS auf dem OnePlus 6T")

## Was funktioniert

Alles hier habe ich auf dem Handy selbst ausprobiert, nicht nur in einem Log gesehen:

- **Telefonieren mit Ton**, über 2G und über 4G (VoLTE), in beide Richtungen, mit Hörmuschel und
  Lautsprecher.
- **Mobile Daten** über LTE.
- **WLAN und Bluetooth.** Das 6T gibt dem Bluetooth-Chip keine Adresse, deshalb setzt ein Dienst beim
  Start eine.
- **Kameras.** Rück- und Frontkamera machen Fotos, Video läuft mit 1080p, und beide hinteren Objektive
  stellen scharf.
- **Ton.** Lautsprecher, Kopfhörer und Mikrofon.
- **Standby.** Mit eingelegter SIM fällt das Handy in den tiefen Schlaf, und ein Anruf weckt es auf.
  1 Stunde 40 Minuten kosteten etwa 3 % Akku.
- **Der Rest:** Display, Touch, Vibration, Akkuanzeige, GPU, Sensoren.

## Was noch nicht rund läuft

- **Starten.** Etwa jeder siebte bis neunte Start hängt nach ein paar Sekunden. Meist fängt ein
  Watchdog das ab. Manchmal landet das Handy aber in Qualcomms Crash-Dump-Modus, und dann muss ein PC es
  zurücksetzen.
- **Die Hauptkamera** (ein 48-MP-Sensor) liefert Bilder, aber ihre Belichtungsautomatik beginnt ganz
  unten. In einem dunklen Raum dauert es vier bis sechs Sekunden, bis man etwas sieht.
- **Farben.** Die Rückkamera hat noch einen gelbgrünen Stich, und die Abstimmung wartet auf einen Test
  bei Tageslicht. Der Hardware-Videoencoder scheitert, dann kodiert die Software.
- **VoLTE im fertigen Image.** Auf meinem Handy läuft es, im veröffentlichten Image ist es aber noch
  abgeschaltet. Wer es frisch installiert, telefoniert also erst einmal über den älteren Weg. Ein Anruf,
  der aus dem tiefen Schlaf angenommen wird, braucht ein paar Sekunden, bis sich beide hören. Aufwecken
  per SMS habe ich noch nicht getestet.
- **USB nach dem Standby.** Steckt beim Einschlafen das Kabel, bleibt USB danach tot, bis man die
  USB-Rolle von Hand umschaltet.
- **Kleinkram.** Mit automatischer Anmeldung bleibt der Schlüsselbund gesperrt, und seine
  Passwortabfrage hat die Shell schon zum Absturz gebracht. Einmal hat der Sperrbildschirm Touch
  ignoriert.

Ein fertiges Produkt ist das also noch nicht, eher ein Alltagshandy für Leute, die gern selbst Hand
anlegen. Die [Statusseite](https://github.com/pulpoff/vibeos/blob/main/image/nura/fajita-mainline.md)
im VibeOS-Repository führt dieselbe Liste und bleibt aktuell.

![Ein Foto, aufgenommen mit der Hauptkamera des OnePlus 6T: die Tastatur und die grüne Schneidematte mit gelbem Raster, scharf, mit leichtem Farbstich](oneplus-6t-vibeos-photo.webp "Mit dem 6T fotografiert: dieselbe Tastatur wie auf dem Bild oben, unbearbeitet")

## Wie es dazu kam

Die ersten Hürden lagen im Installer. Jede davon wurde ein Pull Request an VibeOS, ein Fix pro PR,
jeweils mit einem Test, der ohne Root läuft:

- Das Partitionswerkzeug stolperte über leere Einträge in der Partitionstabelle des 6T.
- Das System-Zip leert jetzt beide Enden der Root-Partition, damit alte Metadaten nichts durcheinander
  bringen.
- Die Geräte-Zips packen über vorhandene Symlinks aus, statt abzubrechen.
- Das Boot-Image startet Plymouth nicht mehr, das auf diesem Handy abstürzte.

Danach ging es ans laufende System: die Bluetooth-Adresse, die SIM-Sitzung, die das Modem nicht von
selbst öffnet, der Ton bei Anrufen (der Mainline-Sprachtreiber braucht einen Helfer, der den
Sprachstrom öffnet, und die Hörmuschel brauchte zwei weitere Korrekturen), die Kameraabstimmung in
libcamera und Änderungen an ModemManager und NetworkManager, damit mobile Daten das Handy nicht bei
jedem Standby wecken. Daher kommt auch der Akku.

Gemacht habe ich das mit KI-Agenten. Sie lesen Logs, schreiben Tests und entwerfen Patches, und ich
teste jede Änderung auf dem Handy. Der Ton bei Anrufen zeigt gut, warum das zweite nötig ist: Ein
früher Test nutzte einen gleichbleibenden Ton, den das Netz herausfiltert, und schloss damit die
falschen Ursachen aus. Erst das Hinhören mit echter Sprache fand die richtigen.

## Wo die Patches liegen

- **VibeOS:** Die Fixes für Installer, Modem, Anrufton und Kamera sind als Pull Requests in
  [pulpoff/vibeos](https://github.com/pulpoff/vibeos) eingeflossen, die libcamera-Patches samt
  Abstimmungsdateien inklusive.
- **Kernel:** Meine Patches auf sdm845-mainline, etwa für die Fokus-Aktoren, die Display-PLL und die
  Lautstärkegrenze bei Anrufen, liegen in
  [JumpLink/linux-fajita](https://github.com/JumpLink/linux-fajita), mit fertigen Builds unter
  Releases.

Bedient euch gern. Wer ein anderes SDM845-Gerät pflegt, eine andere Distribution baut oder einfach
dasselbe Problem hat, darf unsere Patches nehmen und weiterverwenden. Was davon upstream-tauglich ist,
wollen wir auch upstream bringen, sobald wir die Zeit dafür finden. Wenn ihr dabei helfen oder einen
Patch schneller upstream sehen wollt, meldet euch.

## Ausprobieren

Die vollständige Anleitung für das 6T steht auf der
[Release-Seite von VibeOS](https://vibeos.top/releases#oneplus-6t). Kurz gefasst:

1. Du brauchst ein 6T mit entsperrtem Bootloader und LineageOS samt Recovery. Lade vorher das
   `boot.img` deines LineageOS-Builds herunter. Auf dem 6T steckt darin auch das Recovery, und damit
   kommst du später zurück.
2. Lade das System-Zip `vibeos-system-0.1.6-arm64.zip` und das Geräte-Zip
   `vibeos-device-oneplus-6t-0.1.6.zip` herunter und prüfe beide gegen die signierten Prüfsummen auf
   der Seite.
3. Starte das Recovery und installiere mit `adb sideload` zuerst das System-Zip. Wähle dort
   **Whole device**. Danach kommt das Geräte-Zip, und als Boot-Partition nimmst du die, die es „this
   slot's boot“ nennt.
4. Neu starten. Beim ersten Start startet das Handy einmal von selbst neu. Angemeldet wird mit `user`
   und dem Passwort `147147`, das du danach mit `passwd` änderst.

Die Installation nimmt die ganze Datenpartition. Android und alle Daten darauf sind danach weg, also
vorher sichern.

Im Geräte-Zip steckt mein Kernel aus
[fajita-7.4.0-rc2-1](https://github.com/JumpLink/linux-fajita/releases/tag/fajita-7.4.0-rc2-1).
Neuer ist [fajita-7.4.0-rc2-2](https://github.com/JumpLink/linux-fajita/releases/tag/fajita-7.4.0-rc2-2).
Erst damit laufen alle drei Kameras, und es bringt das gepatchte libcamera mit den Abstimmungsdateien
und einen weiteren ModemManager-Fix mit. Wie du es über eine laufende Installation legst, steht in den
Release-Notizen. Alle Builds findest du unter
[linux-fajita/releases](https://github.com/JumpLink/linux-fajita/releases). Wer VibeOS schon hat,
bekommt neue Versionen über die Software-App oder `apt`. Was 0.1.6 mitbringt, steht im
[GitHub-Release](https://github.com/pulpoff/vibeos/releases/tag/v0.1.6).

Die Zips sind für Tester gedacht. Mein Handy läuft mit meinen eigenen Builds, das veröffentlichte
0.1.6-Zip selbst war laut VibeOS-Seite noch auf keinem 6T. Bleibt das Handy beim Logo hängen, startet
Lautstärke hoch und Power den Fastboot-Modus, und `fastboot flash boot_a boot.img` (oder `boot_b`)
holt das LineageOS-Recovery zurück. Für den schlimmsten Fall lässt sich das Handy über Qualcomms
EDL-Modus retten. Kümmere dich darum aber, bevor du es brauchst, und schalte auf diesem Handy nie die
Boot-Slots mit `qbootctl -s` um.

## Danke

Ohne die Arbeit anderer wäre davon nichts möglich gewesen:

- **pulpoff** für VibeOS und dafür, dass er unsere Fixes so schnell übernimmt.
- Die **[sdm845-mainline](https://gitlab.com/sdm845-mainline/linux)**-Gemeinschaft, auf deren Kernel
  alles steht.
- **[postmarketOS](https://postmarketos.org)** und **[Nura](https://nura.eco)**, von deren Wissen über
  das 6T und deren Kernel-Konfiguration ich gezehrt habe.
- **Lolren** für die [6T-Fixes](https://github.com/lolren/oneplus6t-pmos-fixes), deren
  Kamera-Patches die Grundlage unserer libcamera-Arbeit sind.
- **David Heidelberg** für seinen ath10k-Patch, mit dem das WLAN beim Einschlafen nicht mehr
  drei Sekunden wartet. Wir tragen ihn mit, bis er upstream ist.
- **[libcamera](https://libcamera.org)** und **[linux-msm](https://github.com/linux-msm)**, ohne die es
  auf diesen Handys weder Bild noch Sensoren gäbe.

## Was als Nächstes kommt

Als Nächstes sind die Boot-Hänger, die Kameraabstimmung bei Tageslicht und VoLTE im fertigen Image
dran. Parallel bringe ich gerade Priel aufs Handy, meine Touch-Widgets für GNOME-Apps, damit sich
Apps, die für den Desktop gebaut sind, auch unter dem Finger zu Hause fühlen. Dazu schreibe ich bald
mehr.
