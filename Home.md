# Basetool SC Extractor — Handbuch

Willkommen im Handbuch des **Basetool SC Extractor** — einer Windows-App, die
**Star-Citizen-Daten lokal auf deinem Rechner ausliest** und als JSON-Dateien für
das [Basetool](https://profit-base.online) aufbereitet.

Dieses Wiki erklärt **alle Funktionen**, wie du sie benutzt, wie du typische
Probleme löst, und wie du die App **installierst, aktualisierst und wieder
deinstallierst**. Für den Refinery-Workflow findest du außerdem eine vollständige
Anleitung, wie du die benötigte Software (**Ollama**) einrichtest.

> Die App ist ein **inoffizielles Star-Citizen-Fan-Tool** und steht in keiner
> Verbindung zur Cloud-Imperium-Unternehmensgruppe.

---

## Was die App kann

Die App bündelt **zwei Workflows** unter einer Oberfläche. Du wechselst oben über
die Reiter **Start · Blueprints · Refinery**; die Sprache schaltest du jederzeit
über den **DE / EN**-Schalter in der Titelleiste um (Deutsch ist Standard).

| Workflow | Liest … | Erzeugt … | Braucht KI? |
|---|---|---|---|
| **Blueprints** | die `Game.log`-Dateien | `blueprints.json` (welche Blueprints du erhalten hast) | nein |
| **Refinery** | SETUP-Screenshots eines Raffinerie-Auftrags | `RefineryExtract.json` (ein Auftrag) | ja — lokal über Ollama |

**Alles läuft lokal.** Es wird **nichts automatisch hochgeladen**. Der einzige
Versand ist der Knopf **„An Basetool senden"**, den du selbst auslöst — und auch
dann verlassen nur die fertigen JSON-Daten deinen Rechner, **niemals deine
Screenshots oder Log-Dateien**.

---

## Schnellstart

1. **[Installieren](Installation)** — die MSI-Datei doppelklicken, dem Assistenten
   folgen (keine Administratorrechte nötig, kein separates Java). Meldet sich dabei
   Windows Defender oder SmartScreen: **[Virenwarnung & Echtheit](Virenwarnung-und-Echtheit)**.
2. App starten → auf der Start-Seite einen Workflow wählen:
   - **[Blueprints](Workflow-Blueprints)** — Channel-Ordner wählen, *Blueprints
     extrahieren* klicken, fertig.
   - **[Refinery](Workflow-Refinery)** — einmalig **[Ollama einrichten](Ollama-und-Hardware)**,
     dann Screenshots laden und auslesen lassen.
3. Ergebnis **als JSON speichern** oder direkt **[An Basetool senden](An-Basetool-senden)**.

---

## Alle Seiten

### Installation & Wartung
- **[Installation](Installation)** — Installieren, Voraussetzungen, Upgrades.
- **[Updates](Updates)** — Automatische Update-Prüfung und wie sie funktioniert.
- **[Virenwarnung & Echtheit prüfen](Virenwarnung-und-Echtheit)** — Warum Defender
  manchmal warnt, und wie du deine Datei selbst überprüfst.
- **[Deinstallation](Deinstallation)** — Restlos entfernen; was bewusst erhalten bleibt.

### Bedienung
- **[Bedienung & Grundlagen](Bedienung)** — Fenster, Reiter, Schritt-Leiste,
  Datei-Auswahl, Tastenkürzel.
- **[Workflow: Blueprints](Workflow-Blueprints)** — Blueprints aus den Logs auslesen.
- **[Workflow: Refinery](Workflow-Refinery)** — Raffinerie-Aufträge aus Screenshots auslesen.

### Refinery im Detail
- **[Ollama & Hardware einrichten](Ollama-und-Hardware)** — Die einmalige Einrichtung
  der lokalen KI.
- **[Gute Screenshots aufnehmen](Screenshots-aufnehmen)** — So liest die App
  zuverlässig.
- **[Review & Auffälligkeiten verstehen](Review-und-Auffaelligkeiten)** — Die
  geprüften Werte und alle Warnhinweise.

### Daten & Konto
- **[An Basetool senden](An-Basetool-senden)** — Anmeldung, Versand, Verbindung trennen.
- **[Datenschutz & lokale Verarbeitung](Datenschutz)** — Was lokal bleibt, was
  gesendet wird, was gespeichert wird.
- **[Das JSON-Datenformat](Datenformat)** — Aufbau der erzeugten Dateien.

### Hilfe
- **[Fehlerbehebung & FAQ](Fehlerbehebung)** — Lösungen für alle bekannten
  Fehler- und Sonderfälle.

---

## Auf einen Blick

- **Betriebssystem:** Windows 10/11.
- **Installation:** pro Benutzer, **ohne Administratorrechte**; die Java-Laufzeit
  ist im Installer enthalten.
- **Für Refinery zusätzlich:** [Ollama](https://ollama.com) + ein lokales
  KI-Vision-Modell (die App hilft beim Herunterladen).
- **Zum Senden ans Basetool:** mindestens **Version 2.9.1** — ältere Versionen
  erreichen den Anmeldedienst seit dem 14.09.2026 nicht mehr (siehe **[Updates](Updates)**).
- **Lizenz:** GPL-3.0-or-later (freie Software).
