# An Basetool senden

Statt eine JSON-Datei zu speichern und von Hand hochzuladen, kannst du das Ergebnis
**direkt an dein eigenes Basetool-Konto** senden. Das gilt für **beide** Workflows.

> **Wichtig:** Es wird **nichts automatisch** gesendet. Der Versand passiert
> **ausschließlich**, wenn du den Knopf **„An Basetool senden"** klickst. Und auch
> dann verlässt nur die fertige **JSON** deinen Rechner — **deine Screenshots
> verlassen ihn nie.**

> **Mindestens Version 2.9.1.** Seit dem 14.09.2026 läuft die Anmeldung über
> `profit-base.online/auth`; die alte Adresse gibt es nicht mehr. Ältere Versionen
> können deshalb **nicht mehr senden** — der Versand scheitert dann z. B. mit
> *„token refresh failed: … unrecognized_name"* oder *„device-authorization request
> failed: …"*. Abhilfe: aktualisieren (siehe **[Updates](Updates)**). Nimmt der
> Server deine gemerkte Anmeldung danach nicht mehr an, verwirft die App sie von selbst
> und fragt die Freigabe einmal neu im Browser ab.

---

## Wo der Knopf ist

Der orangefarbene Knopf **„An Basetool senden"** steht jeweils im **letzten Schritt**
eines Workflows:

- **Blueprints** — in der **Zusammenfassung** (Schritt 3).
- **Refinery** — im **Export**-Schritt (Schritt 5).

Daneben gibt es immer die Alternative **„Als JSON exportieren"**, falls du lieber
eine Datei speichern und manuell importieren willst.

> Es gibt **keinen** separaten „Anmelden"-Knopf. Die Anmeldung passiert automatisch
> beim **ersten** Senden. Auf der **Start**-Seite siehst du nur den Verbindungsstatus
> (siehe unten).

---

## Der Versand Schritt für Schritt

### 1. Einwilligung (nur beim allerersten Mal)

Beim allerersten Senden erscheint ein Hinweis **„An Basetool senden"** mit der
Erklärung, was gesendet wird:

> „Die erzeugte JSON-Datei wird über eine verschlüsselte Verbindung an dein eigenes
> Basetool-Konto gesendet (enthält dein Spieler-Handle und die abgefragten
> Mengen/Beträge). Danach öffnet sich die Basetool-Seite mit vorausgefüllten Werten
> — gespeichert wird erst nach deiner Prüfung dort. Bilder verlassen deinen Rechner
> nie."

Mit **„Senden"** stimmst du zu (das wird gemerkt — die Abfrage kommt **kein** zweites
Mal), mit **„Abbrechen"** brichst du ab.

### 2. Im Browser bestätigen (Anmeldung)

Beim ersten Senden (oder wenn die gemerkte Anmeldung abgelaufen ist) öffnet die App
**deinen Browser** und zeigt im Fenster **„Im Browser bestätigen"** einen **Code**
(z. B. „Code: ABCD-EFGH"):

> „Wir haben deinen Browser geöffnet. Melde dich an (falls nötig) und bestätige den
> unten gezeigten Code, um den Versand freizugeben."

Im Browser meldest du dich bei deinem Basetool-Konto an (falls nicht schon
geschehen) und bestätigst den angezeigten Code. Bist du bereits angemeldet, genügt
meist ein einziger Klick. Solange wartet die App (*„Warte auf Freigabe…"*). Öffnet
sich kein Browser, hilft **„Browser erneut öffnen"**.

### 3. Senden & Fertig

Nach der Freigabe sendet die App (*„Sende an Basetool…"*). Danach erscheint
**„Gesendet"**:

> „Die Daten liegen in deinem Basetool bereit. Öffne die Seite, um sie zu prüfen und
> zu speichern."

Mit **„Im Basetool öffnen"** kommst du direkt zur **vorausgefüllten** Seite im
Browser. Dort prüfst du die Werte und **speicherst** sie — erst dann sind sie im
Basetool dauerhaft abgelegt. **„Schließen"** schließt nur das Fenster (die Daten
liegen trotzdem im Basetool bereit).

---

## Gemerkte Anmeldung („verbunden bleiben")

Nach der ersten erfolgreichen Anmeldung **merkt** sich die App die Verbindung. Beim
nächsten Senden läuft alles **still im Hintergrund** — ohne Browser, ohne Code: Du
siehst nur kurz *„Sende an Basetool…"* und dann *„Gesendet"*.

Auf der **Start**-Seite zeigt ein kleiner Punkt unten rechts den Status:

- **„Mit Basetool verbunden"** — eine Anmeldung ist gespeichert.
- **„Nicht mit Basetool verbunden"** — keine gespeicherte Anmeldung.

---

## Verbindung trennen („Vom Basetool trennen")

Auf der **Start**-Seite klickst du bei bestehender Verbindung auf **„Vom Basetool
trennen"**. Eine Rückfrage erklärt:

> „Die gespeicherte Anmeldung wird zurückgezogen und vom Rechner gelöscht. Beim
> nächsten Senden wird die Freigabe erneut abgefragt."

Mit **„Trennen"** wird die Anmeldung **serverseitig zurückgezogen** und **lokal
gelöscht**. Danach verlangt das nächste Senden wieder die Browser-Freigabe.

> **Hinweis:** Das Trennen entfernt nur die **gespeicherte Anmeldung**, nicht die
> einmal erteilte **Einwilligung** (die liegt in der `config.json`). Willst du auch
> die Einwilligungs-Abfrage zurücksetzen, lösche die `config.json` — siehe
> **[Datenschutz](Datenschutz)** und **[Deinstallation](Deinstallation)**.

---

## Was wird gespeichert und wo?

Sobald du „An Basetool senden" nutzt, merkt sich die App zwei Dinge **außerhalb**
des Programmordners:

| Datei | Ort | Inhalt |
|---|---|---|
| `config.json` | `%APPDATA%\Basetool SC Extractor\` | Die erteilte Einwilligung, die Ziel-Adresse und der zuletzt genutzte Channel-Ordner — **kein Geheimnis**. (Die Datei kann schon vorher existieren: ein erfolgreicher Blueprint-Lauf legt sie an, um sich den Ordner zu merken.) |
| Auffrischungs-Token | Windows-**Anmeldeinformations-Manager**, Eintrag „Basetool SC Extractor" | Die gemerkte Anmeldung (DPAPI-geschützt) und der **Name** des Schlüssels, an den sie gebunden ist. |

> **Warum eine Kopie nichts nützt:** Die gemerkte Anmeldung ist an einen privaten
> Schlüssel gebunden (Verfahren **DPoP**, RFC 9449). Der Schlüssel liegt im
> Schlüsselspeicher von Windows — auf Rechnern mit TPM im Sicherheitschip — und lässt
> sich **nicht exportieren**, auch nicht von der App selbst. Sie kann damit nur signieren.
> Eine Kopie des Eintrags ist deshalb auf keinem anderen Rechner verwendbar.

> **Einmalige Neuanmeldung nach dem Update:** Versionen bis 2.9.1 haben den Schlüssel im
> selben Eintrag gespeichert. Beim ersten Senden nach dem Update wird die alte Anmeldung
> zurückgezogen und gelöscht, und du bestätigst die Anmeldung einmal im Browser — die App
> sagt dir dabei, warum.

Beides bleibt bei einer Deinstallation **erhalten** — wie du es entfernst, steht
unter **[Deinstallation](Deinstallation)**.

---

## Wenn der Versand fehlschlägt

Schlägt etwas fehl, zeigt die App **„Versand fehlgeschlagen: …"** mit einer kurzen
Begründung. Du hast dann immer die Möglichkeit, stattdessen **„Stattdessen als JSON
speichern"** zu wählen und die Datei manuell hochzuladen.

Die häufigsten Fälle:

| Meldung (nach „Versand fehlgeschlagen:") | Ursache | Lösung |
|---|---|---|
| **„the approval window expired — please try again"** | Du hast die Freigabe im Browser nicht rechtzeitig (~10 Min.) bestätigt. | Erneut senden und im Browser zügig bestätigen. |
| **„the request was denied"** | Die Anfrage wurde im Browser abgelehnt. | Erneut senden und **bestätigen** (mit dem richtigen Konto). |
| **„could not reach the basetool: …"** | Keine Verbindung zum Server (Netz, DNS, Firewall). | Internetverbindung/Firewall prüfen, erneut versuchen — oder JSON speichern und manuell hochladen. |
| **„the basetool rejected the upload (HTTP …)"** bzw. eine Server-Meldung | Der Server hat die Daten abgelehnt (z. B. Prüf-/Kontingentgrund). | Die Server-Meldung lesen; im Zweifel JSON speichern und manuell importieren. |
| **„device-authorization request failed: …"** | Der Anmeldeserver war nicht erreichbar. | Verbindung prüfen, später erneut versuchen. Steht dahinter `unrecognized_name`, ist deine Version zu alt — siehe oben: mindestens 2.9.1. |
| **„token refresh failed: … unrecognized_name"** | Eine Version vor 2.9.1 sucht den Anmeldedienst unter der alten, abgeschalteten Adresse. | Auf die aktuelle Version aktualisieren (**[Updates](Updates)**). |
| **„Deine Systemuhr geht rund … Sekunden vor/nach."** | Die Anmeldung wird nur in einem **Zeitfenster von wenigen Sekunden** akzeptiert (die App signiert jede Anfrage mit einem Zeitstempel). Geht deine Uhr zu weit falsch, schlägt schon die Anmeldung fehl. | Unter **Einstellungen → Zeit und Sprache → Datum und Uhrzeit** die Uhr synchronisieren („Jetzt synchronisieren"), dann erneut senden. |
| **„Versand abgelehnt: Das Basetool nimmt Daten nur von freigegebenen Programmen an …"** | Diese Programmversion steht nicht auf der serverseitigen Freigabeliste (z. B. ein selbst gebauter Fork mit geänderter Kennung). Ein erneuter Versuch ändert daran nichts. | Eine **offizielle Version** von der [Releases-Seite](https://github.com/krt-profit/basetool-sc-extractor/releases) verwenden; bleibt es dabei, @greluc melden. |
| **„Der Server verlangt ein zusätzliches Sicherheitsverfahren (DPoP-Nonce) …"** | Der Server fordert einen Handshake, den diese Version nicht beherrscht. Kein Bedienfehler und durch Wiederholen nicht behebbar. | @greluc melden — das braucht eine neue Version des Extractors. Bis dahin: **„Als JSON exportieren"** und manuell importieren. |

> **Browser öffnet nicht?** Hat dein System keinen funktionierenden Standardbrowser,
> kann die automatische Anmeldung hängen. Workaround: abbrechen und stattdessen **„Als
> JSON exportieren"** nutzen und die Datei manuell im Basetool importieren.

Manueller Import im Basetool:

- **Refinery:** *Raffinerieverwaltung → „Neuer Auftrag" → „Aus Screenshot-Extract
  importieren (JSON)" → Datei wählen → Formular prüfen und speichern.*
- **Blueprints:** *Meine Blueprints → „JSON importieren" → Vorschau prüfen → übernehmen.*

Ist der Knopf im Refinery-Export ausgegraut, fehlt dem Auftrag etwas, das das Basetool
verlangt — siehe **[Workflow: Refinery → Wenn „An Basetool senden" gesperrt ist](Workflow-Refinery#wenn-an-basetool-senden-gesperrt-ist)**.

---

*Siehe auch:* **[Datenschutz & lokale Verarbeitung](Datenschutz)** · **[Das JSON-Datenformat](Datenformat)** · **[Deinstallation](Deinstallation)**
