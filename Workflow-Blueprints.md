# Workflow: Blueprints

Der **Blueprints**-Workflow liest aus deinen Star-Citizen-`Game.log`-Dateien aus,
**welche Blueprints du erhalten hast**, und schreibt das Ergebnis als JSON. Er
arbeitet **rein lesend**, braucht **keine KI** und keine Internetverbindung.

Der Workflow hat drei Schritte: **Konfiguration → Extraktion → Zusammenfassung**.

---

## Schritt 1 — Konfiguration

Hier wählst du die Quelle (den Log-Ordner) und optional das Ziel (die JSON-Datei).

### Quelle: der Star-Citizen-Channel-Ordner

Im Feld **„Star-Citizen-Channel-Ordner"** gibst du den Ordner deines Spiel-Channels
an, z. B.:

```
C:\Program Files\Roberts Space Industries\StarCitizen\LIVE
```

- Existiert dieser **Standard-LIVE-Pfad** auf deinem Rechner, ist das Feld bereits
  **vorausgefüllt**. Sonst tippst du den Pfad ein oder wählst ihn über
  **„Durchsuchen…"**.
- Ausgelesen werden die **`Game.log`** in diesem Ordner **und** alle Logs im
  Unterordner **`logbackups`** (die `Game Build(...).log`-Sicherungen vergangener
  Sitzungen).

Unter dem Feld zeigt ein **farbiger Punkt** sofort, ob der Ordner passt:

| Anzeige | Bedeutung |
|---|---|
| grau – „Liest die Game.log in diesem Ordner …" | Feld noch leer (Hinweistext). |
| 🔴 „Ordner existiert nicht." | Der Pfad ist kein vorhandener Ordner. |
| 🟠 „Ordner gefunden, aber keine Game.log/logbackups — evtl. der falsche Ordner." | Vermutlich der falsche Ordner (z. B. das Spiel-Stammverzeichnis statt `…\LIVE`). |
| 🟢 „Gültiger Channel-Ordner (… erkannt)." | Alles in Ordnung. |

> **HOTFIX wird automatisch mitgenommen.** Wählst du den `LIVE`-Ordner und es gibt
> daneben einen `HOTFIX`-Ordner mit Logs, erscheint zusätzlich der Hinweis
> *„HOTFIX-Ordner daneben gefunden — dessen Logs werden zusätzlich ausgelesen."* So
> gehen auf HOTFIX erhaltene Blueprints nicht verloren.

### Ziel: die Ausgabe-JSON (optional)

Im Feld **„Ausgabe-JSON (Ziel)"** steht standardmäßig schon
`…\Dokumente\blueprints.json`. Das ist nur der **Vorschlag**, wohin später
gespeichert wird.

> **Wichtig:** Du musst hier **nichts** ausfüllen, um die Extraktion zu starten.
> Das Speichern ist ein **eigener, späterer Schritt** in der Zusammenfassung — der
> Pfad dient dort nur als vorausgewählter Speicherort.

### Rechte Seite: „Was gelesen wird" / „Letzter Lauf"

Eine Infospalte fasst zusammen, was gelesen wird (Game.log, alle `logbackups\*.log`
plus HOTFIX, **nur** Blueprint-Meldungen — sonst nichts) und zeigt nach einem Lauf
den **letzten Lauf** dieser Sitzung (erkannte Spieler, Anzahl Blueprints,
gescannte Logs).

### Starten

Klicke unten auf den orangefarbenen Knopf **„Blueprints extrahieren"**.

- Nur der **Channel-Ordner** muss gültig sein. Ist das Feld leer oder der Pfad
  falsch, bleibt die App in Schritt 1, markiert das Feld rot und zeigt unten *„Bitte
  die markierten Felder korrigieren."*
- Der Knopf bleibt auch bei fehlerhafter Eingabe **klickbar** — er prüft beim Klick
  und weist dich auf das Problem hin.

---

## Schritt 2 — Extraktion (läuft automatisch)

Die App durchsucht den Ordner und verarbeitet die Logs. Du siehst eine
Fortschrittsanzeige und Statuszeilen wie *„Suche Log-Dateien…"* bzw. *„Verarbeite
Datei X/Y: …"*.

- Auch **sehr große** Logs (teils über 30 MB) werden **zeilenweise** verarbeitet —
  der Speicher läuft nicht voll, die App bleibt bedienbar.
- Die Verarbeitung läuft im Hintergrund; du kannst sie **nicht** über die
  Schritt-Leiste unterbrechen.

---

## Schritt 3 — Zusammenfassung

Nach dem Lauf zeigt die App eine Übersicht:

- oben eine grüne Erfolgsmeldung mit Gesamtzahl und Anzahl gescannter Logs,
- links die **Blueprints nach Kategorie** (als Balken) und die **Spieler** mit
  ihrer jeweiligen Anzahl,
- rechts die **zuletzt erhaltenen Blueprints** (neueste zuerst, mit Kategorie und
  Zeitpunkt).

### Ergebnis sichern — du hast die Wahl

Unten stehen zwei Aktionen:

- **„Als JSON exportieren"** — speichert das Ergebnis als JSON-Datei (Speicherort
  vorausgefüllt mit deinem Ziel-Pfad). Danach erscheinen **„Im Ordner anzeigen"**
  und **„JSON öffnen"**.
- **„An Basetool senden"** — schickt die Daten direkt an dein Basetool-Konto, ohne
  vorher eine Datei zu speichern (siehe **[An Basetool senden](An-Basetool-senden)**).

Mit **„Erneut"** kehrst du zu Schritt 1 zurück (deine Eingaben bleiben erhalten).

> **Hinweis zur Wortwahl:** Die Erfolgsmeldung *„Export erfolgreich geschrieben"*
> und der kurze Hinweis *„… Blueprint(s) gespeichert."* erscheinen schon nach der
> **erfolgreichen Auslesung** — es ist aber noch **keine Datei** geschrieben, bis du
> auf **„Als JSON exportieren"** klickst (oder „An Basetool senden" nutzt). Auslesen
> heißt also noch nicht: Datei gespeichert.

---

## Was genau ausgelesen wird (Hintergrund)

Star Citizen schreibt beim Erhalt eines Blueprints eine Meldung wie:

```
Added notification "Received Blueprint: Yubarev "Mirage" Pistol: " [19] …
```

Die App liest **ausschließlich** solche Zeilen — keine Missionen, kein Geld, keine
sonstigen Spieldaten.

- **Jedes Blueprint wird genau einmal gezählt.** Im Log taucht jede Meldung
  mehrfach auf; die App zählt nur die eine maßgebliche Zeile. Selbst wenn du eine
  Log-Datei aus Versehen doppelt in den Ordner kopiert hast, wird nicht
  doppelt gezählt.
- **Namen mit Sonderzeichen** (Anführungszeichen, Klammern, Schrägstriche,
  Bindestriche) werden korrekt erfasst.
- Der **Spielername** stammt aus den Login-Zeilen derselben Datei. Wird keiner
  gefunden, steht in der Übersicht *„(keiner erkannt)"*.
- Die **Kategorie** (Weapon, Armor, Ammo, MiningTool, Other) ist **nicht** im Log
  enthalten — sie wird aus dem Namen abgeleitet und ist daher eine bestmögliche
  Schätzung.

Den genauen Aufbau der Datei findest du unter **[Das JSON-Datenformat](Datenformat)**.

---

## Probleme & Lösungen (Blueprints)

| Meldung / Situation | Ursache | Lösung |
|---|---|---|
| **„Bitte einen Channel-Ordner auswählen."** | Das Ordnerfeld war leer beim Klick. | Channel-Ordner eintippen oder über „Durchsuchen…" wählen. |
| **„Ordner nicht gefunden: …"** | Der eingetippte Pfad existiert nicht. | Pfad korrigieren oder gültigen Ordner wählen. |
| **„Keine Game.log und kein ‚logbackups'-Ordner im Channel-Ordner gefunden."** (auch als Hinweis „Keine Logs gefunden") | Falscher Ordner gewählt. | Auf den Channel-Ordner zeigen (z. B. `…\StarCitizen\LIVE`), nicht auf das Spiel-Stammverzeichnis. |
| **„… Log(s) übersprungen (nicht lesbar): …"** (orange, in der Zusammenfassung) | Einzelne Logs ließen sich nicht lesen (gesperrt, beschädigt). Das Ergebnis ist **trotzdem gültig**, nur unvollständig. | Star Citizen schließen (es kann Logs offen halten) und erneut ausführen, wenn du die fehlenden Logs brauchst. |
| **„Keine Log-Datei lesbar — … Datei(en) übersprungen."** | Es wurden Logs gefunden, aber **keine** war lesbar (alle gesperrt/beschädigt). | Star Citizen schließen, Dateirechte prüfen, dann erneut versuchen. |
| **„Fehler: …"** | Unerwarteter Fehler beim Lesen. | Die Meldung lesen; meist hilft das Schließen sperrender Programme und ein erneuter Lauf. |
| **„Konnte ‚…' nicht öffnen: …"** | „Im Ordner anzeigen"/„JSON öffnen" hat kein passendes Standardprogramm gefunden. | Die Datei von Hand über ihren Pfad öffnen. |

Eine gesammelte Übersicht aller Meldungen findest du unter
**[Fehlerbehebung & FAQ](Fehlerbehebung)**.

---

*Siehe auch:* **[Das JSON-Datenformat](Datenformat)** · **[An Basetool senden](An-Basetool-senden)** · **[Workflow: Refinery](Workflow-Refinery)**
