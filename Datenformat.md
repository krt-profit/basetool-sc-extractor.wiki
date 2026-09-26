# Das JSON-Datenformat

Beide Workflows erzeugen eine **JSON-Datei**. Diese Seite beschreibt ihren Aufbau —
nützlich, wenn du die Daten weiterverarbeiten oder nachvollziehen möchtest, was
exportiert (bzw. gesendet) wird.

> Die JSON wird **lesbar formatiert** geschrieben. Zeitstempel sind in **UTC**.
> Numerische Konto-IDs (`geid`/`accountId`) sind absichtlich **nicht** enthalten.

---

## Blueprints — `blueprints.json` (`BlueprintExport`)

```jsonc
{
  "schemaVersion": 1,
  "tool": "Basetool SC Extractor",
  "toolVersion": "2.9.1",
  "generatedAt": "2026-05-30T21:39:45Z",   // wann der Export erzeugt wurde (UTC)
  "sourceFolder": "…\\StarCitizen\\LIVE",   // der gewählte Channel-Ordner
  "additionalSourceFolders": [               // zusätzlich gescannte Ordner (HOTFIX neben LIVE
    "…\\StarCitizen\\HOTFIX"                  //   bzw. LIVE neben HOTFIX); null, wenn nur der Hauptordner
  ],                                          //   gelesen wurde
  "logFilesScanned": 424,                    // erfolgreich gelesene Logs (übersprungene zählen nicht)
  "blueprintCount": 179,                     // Gesamtzahl nach Entdopplung
  "players": [
    { "handle": "DeinHandle", "blueprintCount": 179 }
  ],
  "blueprints": [
    {
      "productName": "Yubarev \"Mirage\" Pistol", // exakter Item-Name (inkl. Anführungszeichen)
      "category": "Weapon",                       // abgeleitete Kategorie (s. u.)
      "receivedAt": "2026-03-26T16:49:31.050Z",   // Zeitpunkt des Erhalts (UTC)
      "player": "DeinHandle",                     // Empfänger (oder null)
      "notificationId": 19,                       // In-Game-Notification-Index (oder null)
      "queueSize": 2,                             // gemeldete Queue-Größe (oder null)
      "gameBuild": "11518367",                    // SC-Build-Nr. aus Dateiname bzw. Log-Kopf (oder null)
      "sourceFile": "Game Build(11518367) 26 Mar 26 (17 24 58).log",
      "localizationKey": null                     // nur gesetzt, wenn das Spiel statt des Namens einen Schlüssel schrieb
    }
    // … chronologisch sortiert …
  ]
}
```

### Felder

| Feld | Bedeutung |
|---|---|
| `schemaVersion` | Version des Datenformats (aktuell `1`). |
| `tool` / `toolVersion` | Name und Version der App. |
| `generatedAt` | Erstellzeitpunkt des Exports (UTC). |
| `sourceFolder` | Der gewählte Channel-Ordner. |
| `additionalSourceFolders` | Zusätzlich ausgelesene Ordner (das benachbarte `HOTFIX` neben `LIVE` bzw. `LIVE` neben `HOTFIX`). `null`, wenn keine. |
| `logFilesScanned` | Zahl der erfolgreich gelesenen Logs. |
| `blueprintCount` | Gesamtzahl der Blueprints nach Entdopplung. |
| `players[]` | Erkannte Spieler mit Anzahl, nach Anzahl absteigend. |
| `blueprints[]` | Alle Blueprint-Ereignisse, chronologisch. |

**`productName`** und **`receivedAt`** sind immer vorhanden; **`player`**,
**`notificationId`**, **`queueSize`** und **`gameBuild`** können `null` sein, wenn
das Log sie nicht hergibt.

> **`productName` ist wortgetreu — mit einer Ausnahme.** Der Name steht so drin, wie
> dein Spiel ihn schreibt, samt eventueller Kürzel eines Sprachpakets. Fehlte dem Spiel
> aber die Übersetzung, schreibt es einen internen Schlüssel (`@Item_Name_…`). Dann
> trägt `productName` den Namen aus den Sprachdateien deiner Installation, und
> **`localizationKey`** hält den Schlüssel fest. Findet sich keiner, bleibt
> `productName` der `@…`-Schlüssel. Bei allen normalen Namen ist `localizationKey` `null`.

> **Woher `gameBuild` kommt.** Die gesicherten Logs tragen die Build-Nummer im
> Dateinamen (`Game Build(11518367) ….log`). Die **laufende** `Game.log` trägt sie
> dort nicht — für sie liest die App die Nummer aus der ersten Zeile des Logs, in der
> Star Citizen vermerkt, unter welchem Namen die Datei später gesichert wird. Dadurch
> haben auch die Blueprints aus deiner **letzten Sitzung** eine Build-Nummer. Steht
> die Nummer an beiden Stellen, gewinnt der Dateiname.

**Kategorien** (`category`) werden heuristisch aus dem Namen abgeleitet — das Log
nennt keine Kategorie:
`MiningTool` · `Ammo` (Magazine/Batterien) · `Armor` (Helm/Core/Arme/Beine/…) ·
`Weapon` (Pistol/Rifle/Shotgun/…) · `Other`.

---

## Refinery — `RefineryExtract.json` (`RefineryExtract`)

Enthält genau **einen** Auftrag (das Basetool importiert einen Auftrag pro Datei).
Erprobt ist der **englische** Spiel-Client. Läuft deine Installation laut `user.cfg`
auf Deutsch, nennt die App dem Modell zusätzlich die deutschen Beschriftungen des
Sprachpakets; Material- und Methodennamen bleiben dort englisch, deshalb steht
`clientLanguage` immer auf `"en"`. Mit deutschen Aufnahmen gemessen ist das noch
nicht — schick uns gern eine.

```jsonc
{
  "schemaVersion": 1,
  "tool": "basetool-sc-extractor",
  "toolVersion": "2.9.1",
  "model": "qwen3-vl:8b-instruct",          // welches KI-Modell die Werte gelesen hat
  "generatedAt": "2026-06-06T18:12:00Z",    // UTC
  "clientLanguage": "en",
  "orders": [
    {
      "panelType": "SETUP",                 // ausgelesen wird die SETUP-Ansicht
      "quoted": true,                       // false = vor „GET QUOTE" aufgenommen
      "layoutConfidence": 0.95,             // Gesamt-Konfidenz (0..1)
      "rawLocationName": "ARC-L1 …",        // Stations-/Outpost-Name (null bei vorgecroppt)
      "rawMethodName": "FERRON EXCHANGE",   // Raffinations-Methode
      "rawInManifestTotal": 12345,          // „IN MANIFEST"-Gesamtwert (Prüfsumme)
      "rawToRefineTotal": 11890,            // „TO REFINE"-Gesamtwert (zentraler Anker)
      "expenses": 5421.0,                   // Gesamtkosten in aUEC (null ohne Quote)
      "durationMinutes": 1258,              // Dauer in Minuten (aus z. B. „20H 58M")
      "totalYieldScu": null,                // nur in der PROCESSING-Ansicht relevant
      "sourceImages": [
        {
          "name": "Screenshot 2026-06-06 181200.png",
          "width": 3840, "height": 2160,
          "cropMode": "vlm",                // "vlm" | "precropped" | "manual"
          "capturedAt": "2026-06-06T18:12:00Z" // Aufnahmezeit (null, wenn unbekannt)
        }
      ],
      "goods": [
        {
          "rowIndex": 0,                    // Reihenfolge auf dem Bildschirm (oben = 0)
          "rawMaterialName": "QUANTANIUM (ORE)",
          "quality": 820,                   // 0..1000 (null möglich)
          "inputQuantity": 185,             // Eingesetzte Menge (null möglich)
          "outputQuantity": 142,            // Ausbeute (null ohne Quote / bei OFF)
          "refine": true,                   // true = ON, false = OFF/inert
          "confidence": 0.95,               // Konfidenz dieser Zeile (0..1)
          "sourceImage": "Screenshot 2026-06-06 181200.png"
        }
        // … weitere Materialzeilen …
      ]
    }
  ]
}
```

### Felder (Auftrag)

| Feld | Bedeutung |
|---|---|
| `panelType` | Immer `SETUP` (die geplante Auftrags-Ansicht). |
| `quoted` | `false`, wenn vor *GET QUOTE* aufgenommen (dann fehlen Ausbeute/Kosten/Dauer). |
| `layoutConfidence` | Gesamt-Konfidenz (Mittel der Zeilen), 0..1 — entspricht „Layout … %". |
| `rawLocationName` | Stations-/Outpost-Name; `null` bei vorgeschnittenen Panel-Bildern. |
| `rawMethodName` | Raffinations-Methode (z. B. `FERRON EXCHANGE`). |
| `rawInManifestTotal` / `rawToRefineTotal` | Gesamtwerte aus der Kopfzeile (Prüfsummen). |
| `expenses` | Gesamtkosten in aUEC; `null` ohne Quote. |
| `durationMinutes` | Bearbeitungsdauer in Minuten. |
| `sourceImages[]` | Die verwendeten Screenshots inkl. Aufnahmezeit. |
| `goods[]` | Die Materialzeilen in Bildschirm-Reihenfolge. |

### Felder (Materialzeile)

| Feld | Bedeutung |
|---|---|
| `rawMaterialName` | Materialname wortgetreu (evtl. mit `(ORE)`/`(RAW)`; auch eine vom Spiel abgeschnittene Schreibweise bleibt erhalten). |
| `quality` | Qualität 0..1000 (`null` möglich; `0` ist gültig). |
| `inputQuantity` | Eingesetzte Menge. |
| `outputQuantity` | Ausbeute; `null` ohne Quote oder bei OFF-Zeilen. |
| `refine` | `true` = ON, `false` = OFF. |
| `confidence` | Konfidenz dieser Zeile (0..1) — steuert die Markierung im Review. |

Mehr zur Bedeutung dieser Werte und der Konfidenz:
**[Review & Auffälligkeiten verstehen](Review-und-Auffaelligkeiten)**.

---

*Siehe auch:* **[Workflow: Blueprints](Workflow-Blueprints)** · **[Workflow: Refinery](Workflow-Refinery)** · **[Datenschutz](Datenschutz)**
