# Datenschutz & lokale Verarbeitung

Die App ist auf **lokale Verarbeitung** ausgelegt. Diese Seite fasst zusammen, was
auf deinem Rechner bleibt, was nur auf deinen ausdrücklichen Wunsch gesendet wird,
und was wo gespeichert wird.

---

## Der Grundsatz

- **Das Auslesen läuft vollständig lokal.** Logs und Screenshots werden auf deinem
  Rechner verarbeitet.
- **Es wird nichts automatisch hochgeladen.** Der **einzige** ausgehende Versand ist
  der Knopf **„An Basetool senden"**, den du selbst auslöst.
- **Deine Screenshots und Log-Dateien verlassen den Rechner nie** — auch beim Senden
  nicht. Übertragen wird nur die erzeugte **JSON**.

---

## Was lokal bleibt

| Daten | Bleibt … |
|---|---|
| `Game.log` und `logbackups` | werden nur **gelesen**, nie verändert, nie gesendet. |
| Refinery-**Screenshots** | werden nur lokal ausgewertet; sie verlassen den Rechner **zu keinem Zeitpunkt**. |
| Die **KI-Auswertung** (Ollama) | läuft komplett lokal auf deiner Hardware. Es gibt **keinen** Cloud-Modus. |
| Die **Texterkennung (OCR)** | ist in der App eingebaut (mitgelieferte Modelle) und läuft lokal — ohne Netzwerkzugriff. |

---

## Was — und nur wenn du es auslöst — gesendet wird

Klickst du **„An Basetool senden"**, wird die fertige **JSON** über eine
**verschlüsselte (HTTPS-)Verbindung** an dein eigenes Basetool-Konto übertragen.
Inhalt:

- **Blueprints:** dein Spieler-Handle und die ausgelesenen Blueprint-Daten.
- **Refinery:** dein Spieler-Handle (sofern im Panel sichtbar) und die abgefragten
  Mengen/Beträge des Auftrags.

**Nicht enthalten:** numerische Konto-IDs (`geid`/`accountId`) werden grundsätzlich
**nicht** gespeichert oder gesendet. **Bilder** werden nie übertragen.

Details zum Versand und zur Anmeldung: **[An Basetool senden](An-Basetool-senden)**.

### Update-Prüfung

Beim Start fragt die App bei GitHub nach der neuesten Version. Dabei werden
**ausschließlich Release-Informationen abgerufen** — es werden **keine
Nutzungsdaten** gesendet. Ohne Internet passiert nichts (siehe **[Updates](Updates)**).

---

## Was auf der Festplatte gespeichert wird

Die App hält sich bewusst **kurz**: Sprachwahl und Fenstergröße werden nicht
gemerkt, und im **Programmordner** landet **nichts** — deshalb bleibt die
Deinstallation restlos. Was sie sich merkt, liegt **außerhalb** des Programmordners:

| Was | Ort | Inhalt | Geheimnis? |
|---|---|---|---|
| `config.json` | `%APPDATA%\Basetool SC Extractor\` | zuletzt genutzter Channel-Ordner (Pfad), die Ziel-Adresse und ob du dem Senden zugestimmt hast. Entsteht beim ersten erfolgreichen Blueprint-Lauf oder beim ersten Senden. | nein |
| Auffrischungs-Token | Windows-**Anmeldeinformations-Manager** (Eintrag „Basetool SC Extractor") | gemerkte Anmeldung, DPAPI-geschützt, pro Benutzer | ja (geschützt) |

> **Zum Ordnerpfad:** Damit das Feld beim nächsten Start vorausgefüllt ist, merkt
> sich die App den Ordner deines letzten erfolgreichen Laufs. Ein solcher Pfad kann
> deinen Windows-Benutzernamen enthalten (`C:\Users\…`). Er bleibt **auf deinem
> Rechner** — in die gesendete JSON geht der ausgelesene Quellordner ohnehin nur als
> Teil des Exports ein, den du selbst auslöst. Wer die Datei loswerden will, löscht
> `%APPDATA%\Basetool SC Extractor\config.json`; die App legt sie beim nächsten
> erfolgreichen Lauf neu an.

Außerdem liegen deine **selbst exportierten JSON-Dateien** dort, wo du sie
gespeichert hast (Standard für Blueprints: `Dokumente\blueprints.json`).

### Diese Dinge wieder entfernen

- **Anmeldung:** In der App **Start → „Vom Basetool trennen"** (zieht sie
  serverseitig zurück und löscht sie lokal) oder den Eintrag im Windows-
  Anmeldeinformations-Manager löschen.
- **Einwilligung/Ziel-Adresse:** den Ordner `%APPDATA%\Basetool SC Extractor\`
  löschen.
- **Exportierte JSON:** liegt bei dir — selbst löschen, falls gewünscht.

Eine **Deinstallation** entfernt das Programm restlos, lässt diese benutzerbezogenen
Daten aber bewusst stehen — siehe **[Deinstallation](Deinstallation)**.

---

## Wohin gesendet wird (technisch)

- **Ziel-Adresse (Standard):** `https://ingest.profit-base.online`.
- **Verbindung:** immer verschlüsselt (HTTPS).
- **Anmeldung:** über ein Standard-Anmeldeverfahren (OAuth2 Device-Grant) bei deinem
  Basetool-Konto, beim Anmeldedienst unter `https://profit-base.online/auth` (seit
  14.09.2026; vorher eigener Hostname, deshalb brauchen Versionen vor 2.9.1 ein
  Update). Die App speichert **kein** Passwort, nur den geschützten
  Auffrischungs-Token.
- **Bindung an deinen Rechner:** Der Token ist an einen privaten Schlüssel gebunden
  (Verfahren **DPoP**, RFC 9449), den Windows in seinem Schlüsselspeicher (mit TPM: im
  Sicherheitschip) verwahrt und **nicht herausgibt**. Jede Anfrage wird damit signiert.
  Der geschützte Eintrag enthält nur den Token und den Namen des Schlüssels — eine
  Kopie davon nützt niemandem etwas.
- **Systemuhr:** Weil diese Signatur einen Zeitstempel enthält, akzeptiert der Server
  sie nur in einem Fenster von wenigen Sekunden. Geht deine Uhr deutlich falsch,
  scheitert die Anmeldung mit einem entsprechenden Hinweis (siehe
  **[An Basetool senden](An-Basetool-senden)**).

---

*Siehe auch:* **[An Basetool senden](An-Basetool-senden)** · **[Deinstallation](Deinstallation)** · **[Updates](Updates)**
