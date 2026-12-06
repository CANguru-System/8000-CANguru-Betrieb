# CANguru – Dateien für den Betrieb

Dieses Repository enthält alles, was der Rechner an der Modellbahn braucht – ohne Quelltexte. Die Quelltexte stehen im Repository `1000-CANguru-Aktuelle-Version`.

| Ordner | Inhalt |
|---|---|
| `firmware` | Firmware aller Decoder und der Bridge |
| `programme/CANguru-GUI` | die CANguru-GUI (`CANguru-Server.exe`) |
| `programme/Flasher` | der Flasher (`Flasher.exe`) mit `esptool.exe` |
| `programme/Sniffer` | der Sniffer (`CANguru-Sniffer.exe`) |
| `VERSIONEN.txt` | Firmwareversionen und Stand des Quelltexts |

> **Hinweis:** Die Firmware in diesem Repository verwendet für das Update-WLAN der Bridge ein festes Passwort, das für alle gleich ist. Wer die Firmware selbst baut, legt ein eigenes Passwort fest – dann müssen aber Bridge und alle Decoder mit der selbst gebauten Firmware laufen; Dateien von hier und eigene Dateien passen nicht zusammen.

## Einmal einrichten

1. **.NET 10 Desktop Runtime** (Windows, x64) von Microsoft installieren – GUI, Flasher und Sniffer brauchen sie.
2. **Repository holen.** Am einfachsten mit *GitHub Desktop*: »Clone repository« → `CANguru-System/8000-CANguru-Betrieb`, Ordner z. B. `C:\CANguru-Betrieb`. Mit Git auf der Kommandozeile:

   ```
   git clone https://github.com/CANguru-System/8000-CANguru-Betrieb.git C:\CANguru-Betrieb
   ```

   Ohne Git geht es auch im Browser: »Code« → »Download ZIP« und entpacken.
3. Die CANguru-GUI aus `programme\CANguru-GUI\CANguru-Server.exe` starten. Eine Verknüpfung auf dem Desktop ist praktisch.

> **Netzwerk des PCs:** PC und Bridge müssen im selben Heimnetz hängen, der PC am besten über **nur eine** Verbindung (Kabel *oder* WLAN). Findet die GUI die Bridge nicht oder nur manchmal, prüfen Sie in einer PowerShell mit `Get-NetConnectionProfile` und `ipconfig /all`, ob der PC eine Adresse aus demselben Netz wie die Bridge hat (die ersten drei Zahlen gleich, z. B. 192.168.178.…). Typische Stolpersteine: Kabel **und** WLAN gleichzeitig, eine fest eingetragene Adresse am PC (»DHCP aktiviert: Nein«) oder die eingeschaltete Windows-Internetverbindungsfreigabe (Adresse 192.168.137.1). Ausführlich im Buch, Kapitel 6.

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
| Hausbeleuchtung | `decoder-light.bin` | `decoder-light-komplett.bin` |
| Bridge | – | `bridge-komplett.bin` |

- **Über Funk:** In der CANguru-GUI den Decoder oder Decodertyp wählen und auf »OTA« klicken. Die GUI öffnet den Ordner `firmware` und markiert die passende Datei **ohne** `-komplett` schon; nur noch »Öffnen« klicken. Erst die Decoder aktualisieren, zuletzt die Bridge (über USB).
- **Über USB:** Flasher starten, Anschluss wählen, die Datei **mit** `-komplett` wählen, »Flashen«. Im Protokoll steht nach der Auswahl in Klartext, für welches Gerät die Datei ist. Die Einstellungen des Decoders bleiben erhalten.
- Welche Decoder eine ältere Firmware haben, zeigt die Decoderliste der GUI.
