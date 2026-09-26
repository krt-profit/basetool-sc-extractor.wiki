# Review & Auffälligkeiten verstehen

Im **Review**-Schritt (Schritt 4 des Refinery-Workflows) prüfst du, was die App aus
deinen Screenshots gelesen hat, und korrigierst bei Bedarf. **Gespeichert wird hier
noch nichts** — das passiert erst beim Import im Basetool.

Diese Seite erklärt, was du siehst, was die **Konfidenz** und die **Auffälligkeiten**
bedeuten und wie du Werte korrigierst.

---

## Was du siehst

Oben im Kopf:

- die vier Auftrags-Werte als Karten: **Standort**, **Methode**, **Gesamtkosten**,
  **Dauer**. Eine grüne Markierung bedeutet „gelesen", eine orange „fehlt".
- ein Abzeichen **„Layout … %"** — wie sicher die App das Panel insgesamt gelesen
  hat (Durchschnitt der Zeilen-Konfidenzen).

Darunter die **Materialtabelle** mit den Spalten:

| Spalte | Bedeutung |
|---|---|
| **Material** | Name des Materials (genau wie im Spiel, evtl. mit `(ORE)`/`(RAW)`). |
| **Qualität** | Qualitätswert (0–1000). |
| **Input** | Eingesetzte Menge (QTY). |
| **Ausbeute** | Erwartete Ausgabe (YIELD); `—` bei OFF-Zeilen oder ohne Quote. |
| **Refine** | Schalter **ON** (wird raffiniert) / **OFF**. |
| **Konfidenz** | Wie sicher diese Zeile gelesen wurde (in %). |

---

## Das Auffälligkeiten-Banner

Oben fasst ein Banner zusammen, was du prüfen solltest:

- 🟢 **„Keine Auffälligkeiten."** — alles sauber gelesen.
- 🟠 **„… Auffälligkeit(en) — bitte prüfen."** — eine Liste von Hinweisen. Behebst du
  die zugrunde liegenden Werte durch Korrektur, verschwindet der Hinweis (er wird
  grün als *„durch Korrektur behoben"* markiert); sind alle erledigt, steht dort
  *„Alle Auffälligkeiten durch Korrekturen behoben."*

Bleiben offene Punkte, schlägt die App als saubersten Weg vor, den Auftrag
**näher/größer und frontal erneut aufzunehmen** (neue Screenshots werden im Schritt
*Bilder* automatisch eingelesen) und neu zu extrahieren.

---

## Die Konfidenz: was die Farben bedeuten

Die Konfidenz ist **kein** Selbsturteil der KI, sondern wird **nachvollziehbar**
aus Plausibilitäts- und Quervergleichen abgeleitet:

| Konfidenz | Farbe | Bedeutung |
|---|---|---|
| **≥ 90 %** | grün | Sauber gelesen, keine Auffälligkeit. |
| **75–90 %** | gelb | Ein Wert wurde **automatisch korrigiert** — kurz draufschauen. |
| **< 75 %** | rot | **Strittig** — etwas ist unsicher und nichts konnte es zweifelsfrei klären. **Bitte prüfen.** |

Zeilen unter 90 % bekommen zusätzlich einen farbigen Rand links. Je niedriger die
Konfidenz, desto eher solltest du den Wert anhand deines Screenshots gegenprüfen.

> **Wie die App gegenprüft:** Sie liest jedes Panel mit dem KI-Modell und gleicht
> Zahlen mit fest verankerten Summen ab (die **TO REFINE**-Gesamtmenge), mit dem
> Verhältnis von Ausbeute zu Menge und — sofern verfügbar — mit einem **zweiten
> KI-Modell** und einer **klassischen Texterkennung (OCR)**. Korrigiert wird nur,
> wenn es eine **eindeutige** Lösung gibt; sonst wird **nur markiert** — die App
> „rät" nie eine Ziffer.

---

## Werte korrigieren

### Kopf-Werte (Standort, Methode, Kosten, Dauer)

Klicke das **✎** an der jeweiligen Karte. Es öffnet sich ein Eingabefeld:

- **Standort** und **Methode**: freier Text (leer = nicht gesetzt).
- **Gesamtkosten** und **Dauer**: Zahlen. Tippst du etwas Ungültiges ein, bleibt das
  Feld mit rotem Rand offen, statt den Wert stillschweigend zu verwerfen.

**Enter** übernimmt, **Esc** bricht ab; alternativ der grüne **✓**- bzw. der
**✕**-Knopf.

### Tabellen-Zeilen

Über das **✎** rechts in der Zeile öffnest du die Zeilen-Bearbeitung. Du kannst
Material, Qualität, Input, Ausbeute und den **Refine-Schalter** (ON/OFF zum
Umschalten) ändern. Der **Übernehmen**-Knopf bleibt gesperrt, solange eine Zahl
ungültig ist.

- Eine geänderte Zeile bekommt das Kennzeichen **„manuell"** und gilt als **sicher
  bestätigt** (100 % Konfidenz).
- Mit dem **↺** stellst du den ursprünglich gelesenen Wert wieder her.
- Korrigierst du eine Zeile zurück auf exakt die gelesenen Werte, verliert sie das
  „manuell"-Kennzeichen automatisch wieder.

> **Ungespeicherte Korrektur:** Verlässt du den Review, während noch eine Bearbeitung
> offen ist, fragt die App nach (*„Ungespeicherte Korrektur"*). Du kannst **„Verwerfen
> & weiter"** oder **„Zurück zum Bearbeiten"** wählen. Bereits übernommene Korrekturen
> sind davon nicht betroffen.

---

## Die Auffälligkeiten im Klartext

Jeder Hinweis sagt dir, **was** unsicher ist und meist auch, **wie** die App damit
umgegangen ist. „… korrigiert" heißt: die App hat den Wert bereits angepasst (bitte
nur gegenprüfen). „… prüfen / bestritten / widersprechen" heißt: **du** solltest
entscheiden.

| Hinweis in der App | Was er bedeutet & was du tun solltest |
|---|---|
| **„Auftrag ohne Quote (vor GET QUOTE aufgenommen)"** | Der Auftrag wurde aufgenommen, bevor *GET QUOTE* gedrückt wurde — Ausbeute/Kosten/Dauer fehlen. Für vollständige Werte im Spiel *GET QUOTE* drücken und neu aufnehmen. |
| **„Sichtbare Mengen übersteigen den TO-REFINE-Gesamtwert"** | Die Summe der sichtbaren ON-Mengen ist größer als der Gesamtwert — das ist unmöglich, also wurde eine Menge falsch gelesen. Mengen prüfen. |
| **„Mindestens eine Zelle ist unplausibel (nicht numerisch)"** | Eine Zelle, die eine Zahl sein müsste, ist es nicht (oft ein eingeblendetes AR-Markierungselement, das ins Panel ragt), oder eine Qualität liegt außerhalb 0–1000, oder die Ausbeute ist größer als die Menge. Zelle korrigieren. |
| **„Refine-Schalter anhand der YIELD-Spalte korrigiert"** | Der ON/OFF-Schalter wurde anhand der Ausbeute-Spalte richtiggestellt (der Knopf sieht in beiden Zuständen orange aus — die Ausbeute ist verlässlicher). Meist korrekt; kurz prüfen. |
| **„Zweitmodell-Abgleich: Menge per TO-REFINE-Checksumme korrigiert"** | Zwei Modelle waren bei einer Menge uneins; die Gesamtsumme hat die richtige bestätigt. Geprüft — kurz draufschauen. |
| **„Zweitmodell-Abgleich: Modelle widersprechen sich — markierte Zeilen prüfen"** | Die beiden Modelle sind uneins und nichts klärt es. Markierte Zeilen prüfen. |
| **„Button-Beschriftung widerspricht dem Quote-Status — Kopfzeile prüfen"** | Die Knopf-Beschriftung (`CONFIRM`/`GET QUOTE`) passt nicht zum Quote-Zustand. Kopfzeile prüfen. |
| **„Ausbeute/Menge passt nicht zu den anderen Zeilen dieses Materials — Ziffern prüfen"** | Das Verhältnis Ausbeute/Menge weicht von anderen Zeilen desselben Materials ab — wahrscheinlich ein Ziffernfehler. Ziffern prüfen. |
| **„Zeile in mehreren Screenshots unterschiedlich gelesen — Wert prüfen"** | Dieselbe Zeile wurde in überlappenden Aufnahmen verschieden gelesen. Wert prüfen. |
| **„QTY-Ziffer automatisch über die TO-REFINE-Summe korrigiert — bitte prüfen"** | Eine Mengen-Ziffer wurde eindeutig über die Gesamtsumme richtiggestellt. Gegenprüfen. |
| **„Ausbeute-Ziffer automatisch über die Materialrate korrigiert — bitte prüfen"** | Eine Ausbeute-Ziffer wurde über die typische Rate des Materials richtiggestellt. Gegenprüfen. |
| **„Ausbeute-Ziffer per OCR-Abgleich (durch die Materialrate bestätigt) korrigiert — bitte prüfen"** | Eine knappe Ausbeute-Abweichung wurde per Texterkennung korrigiert und durch die Materialrate bestätigt. Gegenprüfen. |
| **„Qualität per 8b/4b/OCR-Mehrheit korrigiert — bitte prüfen"** | Die Qualität wurde per Mehrheitsentscheid (zwei Modelle + OCR) richtiggestellt. Gegenprüfen. |
| **„Qualität: Modelle/OCR widersprechen sich ohne Mehrheit — markierte Zeile prüfen"** | Bei der Qualität gibt es keine Mehrheit. Markierte Zeile prüfen. |
| **„Menge einer Refine-OFF-Zeile: OCR liest sie anders als das Modell — markierte Zeile prüfen"** | Bei einer OFF-Zeile (die in keiner Summe steckt) widerspricht die OCR. Der Wert wurde **nicht** geändert. Markierte Zeile prüfen. |
| **„TO-REFINE-Gesamtwert (Checksummen-Anker) von OCR/Zweitmodell bestritten — Kopfzeile prüfen"** | Der zentrale Summen-Anker selbst ist unsicher — die App verzichtet dann auf automatische Mengen-Korrekturen. Kopfzeile prüfen. |
| **„Ziffern-Korrektur zurückgehalten: die Ziffernform im Bild zeigt den gelesenen Wert — markierte Zeile prüfen"** | Eine der automatischen Ziffern-Korrekturen oben hätte gegriffen, aber die Form der Ziffer im Bild (die Löcher einer 0, 6, 8 oder 9) zeigt klar den ursprünglich gelesenen Wert. Die App ändert dann **nichts** und überlässt dir die Entscheidung. Markierte Zeile mit dem Screenshot vergleichen. |

---

## Gut zu wissen: der Refine-Schalter

Der **REFINE**-Schalter sieht im Spiel in **beiden** Zuständen orange aus — nur die
**Position** des Knopfs unterscheidet sich (links = OFF, rechts = ON). KI-Modelle
verwechseln das gern. Die App nutzt deshalb in einem fertigen (gequoteten) Auftrag
die **Ausbeute-Spalte** als verlässliches Signal: keine Ausbeute (`--`) ⇒ OFF, eine
positive Ausbeute ⇒ ON. Sieht ein Refine-Zustand falsch aus, hat die App ihn
vermutlich schon anhand der Ausbeute korrigiert — vertraue im Zweifel der Ausbeute.

---

*Siehe auch:* **[Workflow: Refinery](Workflow-Refinery)** · **[Gute Screenshots aufnehmen](Screenshots-aufnehmen)** · **[Das JSON-Datenformat](Datenformat)**
