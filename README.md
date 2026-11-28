# FlowScribe Releases

Offizielle Downloads und Updates für **FlowScribe**, die kostenlose Diktier-App für Windows 10 und 11 von [Manuel Landeck / Firmenflow](https://www.firmenflow.de/). Du sprichst, FlowScribe schreibt, direkt dort, wo dein Cursor steht. Spracherkennung und optionale KI laufen lokal auf deinem PC, ohne Konto und ohne Abo.

- **Produktseite (Deutsch):** [https://flowscribe.pro/](https://flowscribe.pro/)
- **Anleitung: In Word diktieren (DE):** [https://flowscribe.pro/word-diktieren](https://flowscribe.pro/word-diktieren)
- **Anleitung: Sprachnachricht in Text (DE):** [https://flowscribe.pro/sprachnachricht-in-text](https://flowscribe.pro/sprachnachricht-in-text)
- **English Product Page:** [https://flowscribe.pro/en](https://flowscribe.pro/en)
- **Guide: Dictate in Word on Windows (EN):** [https://flowscribe.pro/en/dictate-in-word](https://flowscribe.pro/en/dictate-in-word)
- **Guide: Voice Message to Text (EN):** [https://flowscribe.pro/en/voice-message-to-text](https://flowscribe.pro/en/voice-message-to-text)

Dieses Repository enthält nur die fertigen Installationspakete (Setup, Portable, `latest.json` für automatische Updates). Der Quellcode liegt privat.

## Download (aktuell Beta v0.9.7)

| Variante | Datei | Für wen? |
| --- | --- | --- |
| **Setup** | `FlowScribe_<Version>_x64-setup.exe` | Installiert pro Benutzer ohne Admin-Rechte, Updates kommen automatisch |
| **Portable** | `FlowScribe_<Version>_x64-portable.zip` | Entpacken und starten, gut für USB-Sticks und PCs ohne Installationsrechte |

- Direkt laden: [Setup (.exe)](https://flowscribe.pro/download) · [Portable (.zip)](https://flowscribe.pro/download?typ=portable)
- Alle Versionen & Release-Notes: [Releases](https://github.com/Firmenflow/flowscribe-releases/releases)

## Prüfen

Zu jeder Version stehen im Release-Text die SHA-256-Hashes und die VirusTotal-Berichte. Selbst prüfen in PowerShell:

```powershell
Get-FileHash ~/Downloads/FlowScribe_<Version>_x64-setup.exe -Algorithm SHA256
```

Exakt gleich heißt: unverändertes Original.

## Windows SmartScreen

FlowScribe ist noch nicht code-signiert. Beim ersten Start kann Windows „Der Computer wurde durch Windows geschützt“ anzeigen. Klicke auf **Weitere Informationen** und dann auf **Trotzdem ausführen**.

## Updates

Die installierte FlowScribe fragt höchstens einmal am Tag hier nach einer neuen Version und bietet sie mit „Jetzt installieren“, „Später“ oder „Überspringen“ an. Jedes Update ist signiert, FlowScribe installiert nur Pakete mit gültiger Signatur. Abschaltbar in den Einstellungen unter Allgemein → Updates.

## Anbieter und Datenschutz

FlowScribe kommt von Manuel Landeck, [Firmenflow](https://www.firmenflow.de/), Wesel. [Impressum](https://www.firmenflow.de/impressum) · [Datenschutzerklärung](https://www.firmenflow.de/datenschutz)
