# Deinstallation

Die App lässt sich **wie jedes normale Windows-Programm** wieder entfernen — und
zwar **restlos**. Diese Seite zeigt, wie du sie deinstallierst und was bewusst
**nicht** mitgelöscht wird (nämlich deine eigenen Daten).

---

## So deinstallierst du

Zwei gleichwertige Wege:

- **Windows-Einstellungen:** *Einstellungen → Apps → Installierte Apps →
  „Basetool SC Extractor" → Deinstallieren.*
- **Klassisch:** *Systemsteuerung → Programme und Features →
  „Basetool SC Extractor" → Deinstallieren.*

---

## Was vollständig entfernt wird

Ein Install-→-Deinstall-Testzyklus bestätigt, dass die Deinstallation **alles**
entfernt:

| Artefakt | Nach der Deinstallation |
|---|---|
| Programmordner `%LOCALAPPDATA%\Basetool SC Extractor\` (inkl. mitgelieferter Java-Laufzeit und OCR-Modellen, ~220 Dateien / ~200 MB) | **entfernt** |
| Startmenü-Gruppe „Basetool" inkl. Verknüpfung | **entfernt** |
| Desktop-Verknüpfung | **entfernt** |
| Eintrag in „Apps & Features" / Registry | **entfernt** |

Das funktioniert **restlos**, weil die App **nichts** in ihren eigenen
Programmordner schreibt — keine `config.json`, keine Log-Dateien daneben. Genau
solche zur Laufzeit erzeugten Fremddateien sind sonst der übliche Grund, warum
ein leerer Programmordner zurückbleibt.

---

## Was bewusst **erhalten** bleibt

### 1. Deine exportierten JSON-Dateien

Die Dateien, die du selbst über *Als JSON exportieren* gespeichert hast (Standard
für Blueprints: `Dokumente\blueprints.json`), liegen am von dir gewählten Ort und
werden bei der Deinstallation **absichtlich nicht** gelöscht. **Das sind deine
Daten, kein Programm-Rest.** Du kannst sie behalten oder selbst löschen.

### 2. Was die App sich gemerkt hat

Nach einem erfolgreichen Blueprint-Lauf bzw. sobald du **„An Basetool senden"**
verwendet hast, legt die App bis zu zwei benutzerbezogene Dinge **außerhalb** des
Programmordners ab. Der Programmordner bleibt dadurch weiterhin restlos entfernbar —
diese beiden Dinge werden aber von der Deinstallation **nicht** angefasst:

| Übrig bleibt | Wo es liegt | Was es ist |
|---|---|---|
| **`config.json`** | `%APPDATA%\Basetool SC Extractor\config.json` | Kein Geheimnis — der zuletzt genutzte Channel-Ordner, die Ziel-Adresse und ob du dem Senden zugestimmt hast. |
| **Auffrischungs-Token** (Refresh Token) | Windows-**Anmeldeinformations-Manager**, Eintrag „Basetool SC Extractor" | Die gemerkte Anmeldung (DPAPI-geschützt, pro Benutzer), damit du nicht jedes Mal neu bestätigen musst. |

> Den **Token** gibt es nur, wenn du „An Basetool senden" genutzt hast — sonst
> entsteht er gar nicht erst. Die **`config.json`** entsteht, sobald ein Lauf
> erfolgreich war (sie merkt sich den Ordner fürs nächste Mal).

#### So entfernst du auch diese beiden Reste

| Rest | So wirst du ihn los |
|---|---|
| **Auffrischungs-Token** | **Empfohlen:** In der noch laufenden App auf der **Start**-Seite **„Vom Basetool trennen"** klicken — das zieht die Anmeldung serverseitig zurück **und** löscht sie lokal; dabei löscht „Vom Basetool trennen" auch den zugehörigen Schlüssel aus dem Windows-Schlüsselspeicher. Alternativ: den Eintrag **„Basetool SC Extractor"** direkt im Windows-Anmeldeinformations-Manager löschen. |
| **`config.json`** | Den Ordner `%APPDATA%\Basetool SC Extractor\` manuell löschen. (Harmlos, kann auch liegen bleiben — enthält aber den zuletzt genutzten Ordnerpfad, der deinen Windows-Benutzernamen tragen kann.) |

Mehr dazu: **[An Basetool senden](An-Basetool-senden)** und
**[Datenschutz & lokale Verarbeitung](Datenschutz)**.

---

## Hinweis: Upgrade ≠ Deinstallation

Für ein **Update** musst du **nicht** deinstallieren. Eine neuere Version
**ersetzt** die alte an Ort und Stelle (siehe **[Updates](Updates)**). Eine
Deinstallation brauchst du nur, wenn du die App wirklich vollständig entfernen
willst.

---

*Siehe auch:* **[Installation](Installation)** · **[Datenschutz](Datenschutz)**
