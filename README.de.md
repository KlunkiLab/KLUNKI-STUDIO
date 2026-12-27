<p align="center"><img src="images/klunki.svg" alt="KLUNKI" width="92" height="92"></p>

# KLUNKI Studio

<p align="center"><img src="images/klunki-hybrid.png" alt="KLUNKI Studio mit Entwickler, Prüfer und Tester im Hybrid Agent Team" width="100%"></p>

[English](README.md) · [Deutsch](README.de.md) · [Русский](README.ru.md)

**v0.9-beta** · Windows x64 · Private Vorschau

**[Windows Setup.exe](https://github.com/KlunkiLab/KLUNKI-STUDIO/releases/download/v0.9-beta/KLUNKI_STUDIO_V0.9_BETA_Setup.exe)** · **[Portable ZIP](https://github.com/KlunkiLab/KLUNKI-STUDIO/releases/download/v0.9-beta/KLUNKI_STUDIO_V0.9_BETA.zip)** · **[SHA-256](https://github.com/KlunkiLab/KLUNKI-STUDIO/releases/download/v0.9-beta/SHA256SUMS.txt)**

KLUNKI Studio öffnet eine lokale Arbeitsoberfläche für Codex und Gemini im Browser. Stellen Sie einem Anbieter eine Frage oder lassen Sie einen Vorschlag aus drei Blickwinkeln prüfen, bevor Sie ein Projekt ändern.

> KLUNKI Studio ist ein unabhängiges Projekt und steht in keiner offiziellen Verbindung zu OpenAI oder Google.

## Funktionen

- **Chat** mit Codex oder Gemini. Verfolgen Sie Antworten in Echtzeit, hängen Sie unterstützte Bilder an und stoppen Sie laufende Aufgaben. Jeder Anbieter hat einen eigenen Verlauf.
- **Hybrid Agent Team** für gemeinsame Prüfungen. Wählen Sie für Entwicklung, Review und Test jeweils einen Anbieter. Prüfen Sie die Freigabe zur Weitergabe von Texten. Der Abschlussbericht vergleicht die Empfehlungen.
- **LaTeX** funktioniert in Codex, Gemini und Hybrid Agent Team. Verwenden Sie `$x^2$` oder `\(x^2\)` im Satz und `$$\frac{a}{b}$$` oder `\[x^2\]` in einer eigenen Zeile. Studio lädt KaTeX und die Schriften lokal. Die Sprache der Oberfläche bestimmt die Sprache der Rollenanweisungen und des Abschlussberichts für neue Hybrid-Aufgaben.
- **Nutzung** im Blick behalten. Studio zeigt Antwortzeiten, verfügbare Modellinformationen und die Limits der Anbieter getrennt an. Es gibt drei Chatbreiten, zwei Farbschemata und eine deutsche, englische oder russische Oberfläche.

## Voraussetzungen

Sie benötigen Windows x64, einen aktuellen Browser, [Python 3.12+](https://www.python.org/downloads/windows/) (3.x) und mindestens ein angemeldetes CLI. Der grafische Installer benötigt auch `pythonw.exe`. Installieren Sie die Komponenten separat aus vertrauenswürdigen Quellen. Die automatische Suche führt gefundene Programme zur Versionsprüfung aus.

- **Codex** benötigt das [Codex CLI](https://github.com/openai/codex/releases/latest) mit lokalem App Server und Socket-Proxy. Studio startet den Server bei Bedarf. Er kann nach dem Schließen von Studio weiterlaufen.
- **Gemini** benötigt das Google [Antigravity CLI](https://antigravity.google/docs/getting-started/?app=antigravity&tab=cli) mit ACP über stdio, Sandbox und Nutzungsabfrage. Für gemischte Teams richten Sie beide CLIs ein.

## Paket auswählen

Wer Zugriff auf den [Release-Entwurf](https://github.com/KlunkiLab/KLUNKI-STUDIO/releases) hat, kann ein Paket und `SHA256SUMS.txt` herunterladen. Führen Sie im Downloadordner den passenden Befehl aus. Vergleichen Sie vor dem Öffnen die vollständige Prüfsumme. Brechen Sie bei einer Abweichung ab.

```powershell
Get-FileHash .\KLUNKI_STUDIO_V0.9_BETA_Setup.exe -Algorithm SHA256
Get-FileHash .\KLUNKI_STUDIO_V0.9_BETA.zip -Algorithm SHA256
```

### Windows-Installer

1. Starten Sie `KLUNKI_STUDIO_V0.9_BETA_Setup.exe` ohne Administratorrechte. Wählen Sie die Sprache und getrennte Ordner für Studio und Ihre Projekte.
2. Prüfen Sie die erkannten Versionen und Pfade. Wählen Sie die CLIs aus der Liste oder über die Dateiauswahl. Schließen Sie die Installation ab und melden Sie sich über das offizielle CLI und den Browser an.
3. Öffnen Sie KLUNKI Studio über den Desktop oder das Startmenü.

### Portable ZIP

1. Entpacken Sie `KLUNKI_STUDIO_V0.9_BETA.zip` in einen lokalen Ordner mit Schreibzugriff. Öffnen Sie `EXPORT-V0.9`.
2. Starten Sie `SETUP.bat`, wählen Sie Programme und Projektordner und führen Sie danach `CHECK_SYSTEM.bat` aus.
3. Öffnen Sie `START.bat` oder `START_SILENT.bat`. Wiederholen Sie die Einrichtung nach einem Ordnerwechsel.

## Einschränkungen und Datenschutz

- Der Installer ist unsigniert. Auch die portable Version braucht Python und das gewählte CLI. Modelle, Bildunterstützung und Kontingente hängen vom Konto und der CLI-Version ab.
- Gemini und Hybrid haben nur Lesezugriff. Halten Sie `Antigravity_Test` leer und frei von Verknüpfungen. Prüfen Sie Schreibanfragen von Codex vor der Freigabe.
- Anfragen gehen an die ausgewählten Anbieter. Geben Sie im Hybrid-Modus nur die gewünschten Aufgaben und Zusammenfassungen frei. Nutzen Sie beim ersten Start ein Beispielprojekt.
- Studio kann bestehende Codex-Chats anzeigen. Halten Sie die lokale URL, `.runtime`, Projektdateien und Anmeldedaten privat. Geben Sie nur die ursprünglichen Pakete weiter.
