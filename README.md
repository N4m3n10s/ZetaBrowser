# ZetaBrowser

Ein Webbrowser für Windows. Vibecoded – heißt: Den Großteil hat eine KI geschrieben, während ich daneben saß und gesagt habe, was ich will. Ob du das gut findest, ist mir ehrlich gesagt scheißegal.

## Was das hier ist

- **Ein Hobbyding.** Kein Produkt, keine Firma, keine Roadmap, keine Versprechen.
- **Dieses Repo ist ein Update-Server, sonst nichts.** Der Browser holt sich hier seine Updates ab. Deshalb gibt es hier auch keinen Quellcode, nur Releases.
- **Ich baue rein, worauf ich Lust habe.** Wünsche kannst du dir trotzdem gern wünschen. Passieren wird deshalb trotzdem nichts.

## Was drin ist

Stand 2.3.0, grob:

- eigener Werbe- und Tracker-Blocker (EasyList, uBlock-Listen und Co.), Fingerprinting-Schutz, Safe Browsing
- Tor-Tabs, private Tabs, verschlüsseltes DNS, Proxy/VPN
- Passwort-Tresor mit Master-Passwort, Windows Hello und Passkeys; dazu Prüfung gegen bekannte Datenlecks
- Container (Tab-Gruppen mit eigenen Cookies), automatisches Aufräumen alter Cookies
- Cookie-Banner werden automatisch abgelehnt
- Downloads werden mit Microsoft Defender geprüft
- Leseansicht, Tab-Suche, Screenshots, Video-Werkzeuge (Bild-im-Bild, Tempo)
- YouTube-Dislikes wieder sichtbar
- Claude-Anbindung

Ob alles davon immer funktioniert? Meistens.

## Installieren

1. [**ZetaBrowser-Setup.exe**](https://github.com/N4m3n10s/ZetaBrowser/releases/latest/download/ZetaBrowser-Setup.exe) laden. Das ist ein Online-Installer mit ein paar hundert kB.
2. Ausführen. Installieren oder als portable Version entpacken – deine Entscheidung. Der Installer holt sich dabei immer die **neueste** Version (etwa 160 MB, Internet nötig) und prüft jede Datei, bevor er sie anfasst.

Derselbe Link funktioniert für immer – es gibt keinen „alten“ Installer, der eine alte Version installiert.

Windows SmartScreen wird meckern, weil der Installer kein gekauftes Code-Signing-Zertifikat hat. Dafür zahle ich für ein Hobbyprojekt kein Geld. „Weitere Informationen“ → „Trotzdem ausführen“, oder halt nicht.

Nur Windows (x64). Mac und Linux gibt es nicht.

## Updates

Der Browser prüft beim Start selbst, ob hier ein neues Release liegt, und bietet es an. Das ist der einzige Grund, warum es dieses Repo gibt.

Ein Release ist dabei winzig: nur Zetas eigener Code (ein paar hundert kB). Der dicke Brocken – Electron/Chromium und Tor – liegt einmal in einem eigenen `runtime-…`-Release und wird nur neu geladen, wenn sich Electron ändert.

Damit niemand hier Mist unterschieben kann:

- Die Update-Infos (`zeta-update.json`) sind doppelt signiert: Ed25519 (prüft der Browser) und ECDSA P-256 (prüft der Installer). Die öffentlichen Schlüssel stecken im Programm, die privaten nicht hier.
- Jede Datei wird vor der Installation per SHA-256 geprüft.
- Passt Signatur oder Prüfsumme nicht, wird nichts installiert. Ende.

Versionsnummern: Hotfix `+0.0.1`, mittleres Update `+0.1.0`, großes Update `+1.0.0`.

## Support

Gibt es nicht. Issues sind aus, Pull Requests ergeben ohne Quellcode keinen Sinn. Wenn etwas kaputt ist: nächstes Update abwarten oder einen anderen Browser nehmen.

## Datenschutz

Zeta schickt mir nichts. Keine Telemetrie, kein Konto, keine Cloud. Alles bleibt auf deinem PC. Ins Netz gehen nur die Sachen, die ein Browser eben braucht (Filterlisten, Updates von hier, die Seiten, die du aufrufst) und die Dienste, die du selbst einschaltest.

## Haftung

Benutzung auf eigene Gefahr. Keine Garantie für irgendwas. Wenn dir der Browser deine Tabs, deine Passwörter oder deinen Nachmittag frisst, ist das dein Problem, nicht meins.

## Lizenz

Keine Open-Source-Lizenz. Die Releases darfst du benutzen; weiterverteilen, umbenennen und als dein eigenes verkaufen nicht.

Mitgelieferte Fremdsoftware (Electron/Chromium, Tor, Filterlisten) läuft unter ihren eigenen Lizenzen. Die Chromium-Lizenzen liegen im Programmordner (`LICENSES.chromium.html`).
