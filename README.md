# CANguru – Dateien für den Betrieb

Dieses **private** Repository enthält alles, was der Rechner an der Modellbahn braucht – ohne Quelltexte:

| Ordner | Inhalt |
|---|---|
| `firmware` | Firmware aller Decoder und der Bridge |
| `programme/CANguru-GUI` | die CANguru-GUI (`CANguru-Server.exe`) |
| `programme/Flasher` | der Flasher (`Flasher.exe`) mit `esptool.exe` |
| `programme/Sniffer` | der Sniffer (`CANguru-Sniffer.exe`) |
| `VERSIONEN.txt` | Firmwareversionen und Stand des Quelltexts |

> **Privat lassen!** Die Firmware enthält das Passwort des Update-WLANs der Bridge.

## Einmal einrichten

1. **.NET 10 Desktop Runtime** (Windows, x64) von Microsoft installieren – GUI, Flasher und Sniffer brauchen sie.
2. **Repository holen.** Am einfachsten mit *GitHub Desktop*: anmelden, »Clone repository« → `CANguru-System/8000-CANguru-Betrieb`, Ordner z. B. `C:\CANguru-Betrieb`. Mit Git auf der Kommandozeile:

   ```
   git clone https://github.com/CANguru-System/8000-CANguru-Betrieb.git C:\CANguru-Betrieb
   ```

   Ohne Git geht es auch im Browser (angemeldet): »Code« → »Download ZIP« und entpacken.
3. Die CANguru-GUI aus `programme\CANguru-GUI\CANguru-Server.exe` starten. Eine Verknüpfung auf dem Desktop ist praktisch.

## Aktualisieren

- **GitHub Desktop:** »Fetch origin« → »Pull origin«. Vorher **CANguru-GUI, Flasher und Sniffer schließen**, sonst sind ihre Dateien gesperrt.
- **Git:** im Ordner `git pull`.
- **ZIP:** neu herunterladen und über den alten Ordner entpacken.

Die Daten, die die GUI an der Bahn anlegt – `decoders.json` (Namen der Decoder), `mfx_loks.json` (Lokliste), `lokomotive.cs2` –, stehen nicht im Repository und bleiben beim Aktualisieren erhalten.

## Welche Datei wofür?

| Decoder | Update über Funk (GUI) | Aufspielen über USB (Flasher) |
|---|---|---|
| Weiche | `decoder-switch.bin` | `decoder-switch-komplett.bin` |
| Formsignal | `decoder-signal.bin` | `decoder-signal-komplett.bin` |
| LED-Signal | `decoder-ledsignal.bin` | `decoder-ledsignal-komplett.bin` |
| Rückmelder | `decoder-feedback.bin` | `decoder-feedback-komplett.bin` |
| Stromdecoder (Booster) | `decoder-power.bin` | `decoder-power-komplett.bin` |
| Gebäudebeleuchtung | `decoder-light.bin` | `decoder-light-komplett.bin` |
| Bridge | – | `bridge-komplett.bin` |

- **Über Funk:** In der CANguru-GUI den Decoder wählen, Update starten, die passende Datei **ohne** `-komplett` wählen. Erst die Decoder aktualisieren, zuletzt die Bridge.
- **Über USB:** Flasher starten, Anschluss wählen, die Datei **mit** `-komplett` wählen, »Flashen«. Die Einstellungen des Decoders bleiben erhalten.
- Welche Decoder eine ältere Firmware haben, zeigt die Decoderliste der GUI.
