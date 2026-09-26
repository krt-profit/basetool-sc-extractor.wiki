# Gute Screenshots aufnehmen

Die Lesegenauigkeit des Refinery-Workflows hängt **direkt** von der Qualität deiner
Screenshots ab. Diese Seite fasst zusammen, wie du Aufnahmen machst, die das
KI-Modell zuverlässig liest. Ein paar Minuten Vorbereitung sparen dir später viel
Nachkorrigieren im **[Review](Review-und-Auffaelligkeiten)**.

---

## Die wichtigsten Regeln

### 1. Erst „GET QUOTE", dann der Screenshot

Drücke im Spiel **GET QUOTE**, **bevor** du den Screenshot machst. Vorher zeigt das
SETUP-Panel keine **Ausbeute**, **Kosten** und **Dauer** (überall `--`). Solche
Aufnahmen erkennt die App und markiert sie als **unvollständig** (*„ohne Quote"*).
Wenn du diese Werte brauchst, drücke GET QUOTE und nimm erneut auf.

### 2. Chromatische Aberration ausschalten

Stelle in den **Star-Citizen-Grafikeinstellungen** den Regler für **chromatische
Aberration auf 0**, bevor du Screenshots machst. Die bunten Farbsäume an Kanten
machen **Ziffern mehrdeutig** für das Modell — und sie lassen sich **nachträglich
nicht** entfernen. Das ist die häufigste Ursache für falsch gelesene Zahlen.

### 3. Frontal und hochauflösend aufnehmen

- **Frontal:** Blicke im Spiel **gerade** auf den Bildschirm/das Terminal, nicht
  schräg oder von der Seite. Verzerrte Ziffern liest das Modell unzuverlässig.
- **Hohe Auflösung:** Nimm in der **höchstmöglichen** Auflösung deines Monitors auf.
  **4K ist nicht nötig**, aber je höher die Auflösung, desto sicherer die Ziffern.
  Unterstützt werden **1080p bis 8K** (auch Ultrawide / 21:9 / 32:9).
- Nimm das Panel als **Vollbild** auf — möglichst groß im Bild. Zu kleine Aufnahmen
  meldet die App mit *„… Bild(er) niedrig aufgelöst …"*.

### 4. Ein Ordner = ein Auftrag

Lege **alle** Screenshots **eines** Auftrags in **einen** Ordner — auch wenn du die
Materialliste **scrollst** und mehrere Teilbilder machst. Die App setzt die Zeilen
selbst korrekt zusammen.

- Du musst die Dateien **nicht** umbenennen oder ordnen — die App erkennt die
  Reihenfolge aus den überlappenden Zeilen.
- Beim Scrollen sorgt eine **kleine Überlappung** (etwa eine Zeile) dafür, dass
  nichts verloren geht und keine Zeile doppelt gezählt wird.

---

## Mehrere Auftrags-Panels im Bild?

Stehen mehrere SETUP-Panels nebeneinander, liest die App das **linkeste** aus — das
ist der **neueste** Auftrag. Willst du einen bestimmten anderen Auftrag auslesen,
sorge dafür, dass er links steht, oder schneide das Panel vorab selbst zu (siehe
unten).

---

## Bilder in die App bekommen

Im Schritt **Bilder** hast du drei Wege:

- **Ordner wählen** — den Screenshot-Ordner auswählen.
- **Strg+V** — ein Bild aus der Zwischenablage einfügen (z. B. direkt aus dem
  Windows **Snipping Tool**).
- **Drag & Drop** — Bilddateien ins Fenster ziehen.

Am bequemsten: **„Zwischenablage beobachten"** anhaken und im Spiel nur die
**Druck**-Taste drücken. Jede neue Aufnahme landet von selbst in der App, verlustfrei
als PNG in voller Auflösung — ohne Fensterwechsel.

> Ohne gewählten Ordner landen eingefügte/gezogene Bilder in einem **temporären
> Ordner**, der beim Beenden gelöscht wird. Willst du sie behalten, wähle zuerst
> einen Ordner.

---

## Vorgeschnittene Panel-Bilder

Du kannst auch ein bereits **manuell zugeschnittenes** Panel-Bild verwenden (nur das
Auftrags-Panel, ohne Umgebung). Die App erkennt das automatisch und kennzeichnet die
Kachel mit **„vorgecroppt"** — die automatische Panel-Suche entfällt dann.

> **Achtung bei vorgeschnittenen Bildern:** Der **Standort** (Stations-/Outpost-Name)
> steht in der **Kopfzeile des Terminals**, also **außerhalb** des Panels. Schneidest
> du nur das Panel aus, **fehlt der Standort** im Ergebnis und du musst ihn im Review
> oder im Basetool nachtragen.

---

## Aufnahmezeit nicht „kaputt machen"

Pro Screenshot wird die **Aufnahmezeit** mit exportiert — das Basetool nutzt den
**jüngsten** Screenshot als **Startzeit** des Auftrags. Die Zeit kommt:

1. aus einem **Zeitstempel im Dateinamen**, falls vorhanden — z. B.
   `Screenshot 2026-06-01 213823.png` (Windows Snipping Tool) oder
   `ScreenShot-2026-06-06_15-50-53-C28.jpg` (Star-Citizen-Client),
2. sonst aus dem **Änderungsdatum** der Datei.

**Damit die Startzeit stimmt:** Verwende **Original**-Screenshots (mit ihrem
ursprünglichen Dateinamen) oder frisch über **Strg+V** eingefügte Bilder. Stark
weiterverarbeitete Kopien (mehrfach über Chat/Download gelaufen) können sowohl
Dateiname als auch Änderungsdatum verloren haben — dann fehlt die echte Aufnahmezeit.

---

## Kurze Checkliste vor dem Auslesen

- [ ] Star Citizen **geschlossen** (oder bewusst „Trotzdem fortfahren").
- [ ] Chromatische Aberration **auf 0**.
- [ ] Im Spiel **GET QUOTE** gedrückt.
- [ ] **Frontal**, in **hoher Auflösung**, Panel groß im Bild.
- [ ] Alle Screenshots **dieses einen Auftrags** in **einem** Ordner.

---

*Weiter:* **[Workflow: Refinery](Workflow-Refinery)** · **[Review & Auffälligkeiten](Review-und-Auffaelligkeiten)**
