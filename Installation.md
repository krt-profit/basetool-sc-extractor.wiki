# Installation

Der Basetool SC Extractor wird als **Windows-Installationsdatei (MSI)**
ausgeliefert und installiert sich wie jedes normale Windows-Programm.

---

## Voraussetzungen

- **Windows 10 oder 11.**
- **Kein separates Java/JRE nötig** — die passende Laufzeit ist im Installer
  enthalten. Du musst nichts zusätzlich installieren, um die App zu starten.
- **Keine Administratorrechte nötig** — die Installation erfolgt pro Benutzer.
- Etwa **350 MB freier Speicher**: die MSI ist ~125 MB, das installierte Programm
  belegt inkl. mitgelieferter Java-Laufzeit und der eingebauten OCR-Modelle ~200 MB.
  Die MSI selbst kannst du nach der Installation löschen.

> Der **Blueprints**-Workflow funktioniert sofort nach der Installation. Der
> **Refinery**-Workflow benötigt zusätzlich die kostenlose Software **Ollama** und
> ein KI-Modell — siehe **[Ollama & Hardware einrichten](Ollama-und-Hardware)**.
> Ollama installierst du erst, wenn du Refinery tatsächlich nutzen willst.

---

## Schritt für Schritt installieren

1. Die Datei **`Basetool.SC.Extractor-<version>.msi`** (z. B.
   `Basetool.SC.Extractor-2.9.1.msi`) **doppelklicken**. Du bekommst sie von der
   [Releases-Seite auf GitHub](https://github.com/krt-profit/basetool-sc-extractor/releases)
   — nimm immer die oberste, als **Latest** markierte Version. (GitHub ersetzt beim
   Hochladen die Leerzeichen im Dateinamen durch Punkte; das ist dieselbe Datei.)
2. Dem **Installations-Assistenten** folgen. Du kannst dabei einen
   **Installationsordner wählen**. Es wird **kein** Administrator-Passwort
   abgefragt — die Installation läuft komplett unter deinem Benutzerkonto.
3. Fertig. Danach hast du:
   - einen **Startmenü-Eintrag** in der Gruppe **„Basetool"**,
   - eine **Desktop-Verknüpfung**.

Die App startest du anschließend über die Desktop-Verknüpfung oder das Startmenü.

> **Warnung von Windows SmartScreen oder Defender?** Die MSI ist nicht signiert, also
> für Windows bei jeder Version eine unbekannte Datei — SmartScreen zeigt dann „Der
> Computer wurde durch Windows geschützt" (**„Weitere Informationen" → „Trotzdem
> ausführen"**), und Defender meldet gelegentlich einen Fehlalarm. Wie du deine Datei
> selbst überprüfst — VirusTotal-Bericht, Prüfsumme, Herkunftsnachweis —, steht unter
> **[Virenwarnung & Echtheit prüfen](Virenwarnung-und-Echtheit)**. Lade die MSI nur von
> der offiziellen
> [GitHub-Releases-Seite](https://github.com/krt-profit/basetool-sc-extractor/releases).

---

## Wohin wird installiert?

Das Programm landet im **Benutzerordner**, nicht in `C:\Program Files`:

```
%LOCALAPPDATA%\Basetool SC Extractor\
```

Das ist Absicht: Weil pro Benutzer und ohne Administratorrechte installiert wird,
kann **jeder** die App nutzen und später **restlos** wieder entfernen. Die App
schreibt bewusst **nichts** in ihren eigenen Programmordner — siehe
**[Deinstallation](Deinstallation)**.

---

## Neue Version installieren (Upgrade)

Du musst **nicht** erst die alte Version deinstallieren. Doppelklickst du eine
**neuere** MSI auf einem Rechner, auf dem die App schon installiert ist, wird die
vorhandene Installation **an Ort und Stelle ersetzt** (kein doppelter Eintrag in
„Apps & Features").

Noch bequemer: Die App **prüft beim Start selbst auf Updates** und bietet sie auf
der Start-Seite zum Herunterladen an — siehe **[Updates](Updates)**.

> Wer vorher die ältere App **„Basetool Blueprint Extractor"** installiert hatte:
> Diese wird durch „Basetool SC Extractor" **ersetzt**, nicht zusätzlich
> installiert. Du musst die alte Version nicht von Hand entfernen.

---

## Häufige Fragen zur Installation

**Brauche ich Java oder Python?**
Nein. Die Laufzeit ist mitgeliefert. Für Refinery brauchst du nur **Ollama** (das
ist kein Java/Python, sondern eine eigenständige KI-Laufzeit).

**Kann ich auf einen anderen Ordner installieren?**
Ja — der Assistent bietet einen Schritt zur Ordnerauswahl an. **Empfehlung:** Bleib beim
Systemlaufwerk **`C:`**. Auf einem anderen Laufwerk (z. B. `D:`/`E:`) kann ein späteres
**Update** mit dem Windows-Installer-Fehler „Could not set file security … Error: 5"
scheitern (siehe **[Updates](Updates)** und **[Fehlerbehebung](Fehlerbehebung)**); dann
hilft im Dialog **„Als Administrator erneut versuchen?"** ein Klick auf **Ja**.

**Funktioniert die App auf macOS oder Linux?**
Die App ist eine **Windows**-Anwendung und wird nur als Windows-MSI ausgeliefert.

**Wird beim Installieren etwas hochgeladen?**
Nein. Der Installer arbeitet komplett offline. Lediglich beim **Start** prüft die
App still auf GitHub, ob es eine neuere Version gibt (nur Versions-Infos, keine
Nutzungsdaten) — das lässt sich ignorieren und scheitert ohne Internet einfach
lautlos.

---

*Weiter:* **[Bedienung & Grundlagen](Bedienung)** · **[Workflow: Blueprints](Workflow-Blueprints)** · **[Updates](Updates)** · **[Virenwarnung & Echtheit](Virenwarnung-und-Echtheit)**
