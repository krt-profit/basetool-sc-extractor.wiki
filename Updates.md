# Updates

Die App hält sich selbst aktuell: Bei jedem Start prüft sie **still im
Hintergrund**, ob auf GitHub eine neuere Version veröffentlicht wurde, und bietet
sie dir auf der **Start-Seite** an.

---

## Wie die Update-Prüfung funktioniert

- Beim Start fragt die App die
  [GitHub-Releases](https://github.com/krt-profit/basetool-sc-extractor/releases)
  dieses Projekts ab.
- **Abgerufen werden ausschließlich die Release-Informationen** (Versionsnummer,
  Datei, Größe, Prüfsumme). Es werden **keine Nutzungsdaten** übertragen.
- Die Prüfung **blockiert nie** und kann die App nicht stören: Ohne
  Internetverbindung, bei einem Server-Problem oder wenn es nichts Neues gibt,
  passiert einfach **nichts** — die App startet ganz normal, es erscheint kein
  Banner.

Ein Update wird dir **nur** angeboten, wenn die gefundene Version

- **neuer** ist als deine installierte,
- eine **fertige** Veröffentlichung ist (keine Vorab-/Test-Version wie `…-rc1`),
- und eine gültige `.msi`-Datei über eine sichere `https`-Adresse mitbringt.

---

## Das Update-Banner auf der Start-Seite

Gibt es eine neuere Version, erscheint oben auf der Start-Seite ein Banner mit dem
Titel **„Update verfügbar"**. Es zeigt:

- die neue Versionsnummer und deine aktuelle (z. B. *„Version 1.2.0 ist auf GitHub
  veröffentlicht — installiert ist v1.1.0."*),
- die ungefähre Download-Größe (**„≈ … MB"**),
- die Schaltflächen **„Herunterladen & installieren"** und **„Später"**.

### „Herunterladen & installieren"

Ein Klick startet die folgende Abfolge — du musst nichts weiter tun:

1. **Herunterladen.** Die MSI wird in einen **temporären Ordner** geladen
   (`%TEMP%\basetool-sc-extractor-update\`), **nie** in den Programmordner. Während
   des Downloads zeigt das Banner **„Update wird heruntergeladen…"** mit
   Fortschritt.
2. **Prüfen.** Die heruntergeladene Datei wird über **Dateigröße** und — sofern
   GitHub eine Prüfsumme liefert — über die **SHA-256-Checksumme** verifiziert.
   Ist die Datei unvollständig oder beschädigt, wird sie verworfen und das Banner
   wechselt in den Fehlerzustand.
3. **Installieren & Beenden.** Das Banner zeigt **„Installer gestartet — die App
   wird jetzt beendet. Die Update-Datei wird nach der Installation automatisch
   gelöscht."** Die App **schließt sich**, damit der Installer den Programmordner
   ersetzen kann.
4. **Aufräumen.** **Nach der Installation wird die Update-Datei automatisch wieder
   gelöscht** — auch wenn du das Setup mittendrin abbrichst, bleibt nichts zurück.

Nach dem Update startest du die App wie gewohnt über das Startmenü oder die
Desktop-Verknüpfung.

### „Später"

Blendet das Angebot **für die laufende Sitzung** aus. Es gibt **bewusst kein**
dauerhaftes „diese Version überspringen" — die App speichert keine Einstellungen
auf der Festplatte. Beim nächsten Start kann das Banner also erneut erscheinen.

---

## Wenn das Update fehlschlägt

Schlägt der Download, die Prüfung oder der Start des Installers fehl, färbt sich
das Banner **rot** und zeigt **„Update fehlgeschlagen: …"** mit einer kurzen
Begründung. Dann hast du zwei Schaltflächen:

- **„Erneut versuchen"** — wiederholt den ganzen Vorgang. Die häufigste Ursache ist
  eine wackelige Internetverbindung; ein zweiter Versuch hilft meist.
- **„Später"** — blendet das Banner für die Sitzung aus.

**Wenn es weiterhin nicht klappt:** Lade die neue MSI einfach von Hand von der
[GitHub-Releases-Seite](https://github.com/krt-profit/basetool-sc-extractor/releases)
herunter und führe sie aus — das ist gleichwertig zum automatischen Update (siehe
**[Installation](Installation)**).

---

## Gut zu wissen / Sonderfälle

| Situation | Erklärung |
|---|---|
| **Es erscheint nie ein Banner.** | Entweder bist du aktuell, oder es gibt gerade keine fertige neuere Version, oder es besteht keine Internetverbindung. Das ist normal — die App funktioniert trotzdem voll. |
| **Die App schließt sich beim Update von selbst.** | So gewollt: Der Installer kann den laufenden Programmordner nur ersetzen, wenn die App beendet ist. Einfach nach der Installation neu starten. |
| **Das Setup-Fenster erscheint, ich breche es ab.** | Kein Problem — die installierte Version bleibt erhalten, und die heruntergeladene Update-Datei wird trotzdem aufgeräumt. |
| **Der Download wirkt „eingefroren".** | Bei langsamer Leitung oder unbekannter Dateigröße läuft die Fortschrittsanzeige als unbestimmter Balken — das ist kein Fehler. Notfalls abbrechen und erneut versuchen. |
| **Eine alte `.msi` liegt noch im Temp-Ordner.** | Falls ein Update-Vorgang einmal hart abgebrochen wurde: Die App räumt den Ordner `%TEMP%\basetool-sc-extractor-update\` beim nächsten Start selbst auf. Du kannst ihn auch gefahrlos selbst löschen. |

---

*Siehe auch:* **[Installation](Installation)** · **[Datenschutz](Datenschutz)** · **[Fehlerbehebung & FAQ](Fehlerbehebung)**
