# Virenwarnung & Echtheit prüfen

Beim Herunterladen oder Installieren meldet sich manchmal **Microsoft Defender** oder
**SmartScreen**. Diese Seite erklärt, **warum** das passiert, warum es so gut wie immer
ein **Fehlalarm** ist — und vor allem, **wie du selbst nachprüfst**, dass deine
heruntergeladene Datei genau die ist, die der Build erzeugt hat.

---

## Warum Windows überhaupt warnt

Die MSI ist **nicht signiert**. Ein Code-Signing-Zertifikat kostet jedes Jahr Geld, und
dieses Projekt ist freie Software ohne Einnahmen. Daraus folgen zwei Dinge:

- **SmartScreen** kennt die Datei nicht („Der Computer wurde durch Windows geschützt").
  Jede neue Version ist für Microsoft eine brandneue, unbekannte Datei ohne Reputation.
- **Defender** meldet gelegentlich einen Fund, meist als
  **`Trojan:Script/Wacatac.H!ml`**. Das `!ml` steht für „machine learning" — eine
  **Vermutung** eines Klassifikators, kein konkreter Fund. Ausgerechnet die
  **Update-Funktion** der App sieht für so einen Klassifikator verdächtig aus: Die MSI
  enthält einen kleinen PowerShell-Schnipsel, der nach dem Beenden der App `msiexec`
  startet und danach aufräumt (siehe **[Updates](Updates)**). Genau dieses Muster —
  „Installer startet ein Skript, das etwas nachlädt und sich selbst löscht" — ist auch
  das Muster echter Dropper.

> Kurz: Die Warnung entsteht aus **fehlender Signatur + unbekannter Datei + einem
> dokumentierten Update-Mechanismus**, nicht aus etwas, das in der Datei gefunden wurde.

---

## Die drei Gegenproben

Du musst das nicht glauben — du kannst es prüfen. Alle drei Wege stehen dir offen,
und keiner braucht mehr als eine Zeile.

### 1. Der VirusTotal-Bericht (ohne Aufwand)

Jede Veröffentlichung wird **automatisch direkt nach dem Build auf
[VirusTotal](https://www.virustotal.com) hochgeladen** und dort von einigen Dutzend
Virenscannern geprüft (manche überspringen Installer dieser Größe, deshalb schwankt die
Zahl). Der Abschnitt **„Security check"** in den Release-Notes verlinkt den Bericht und
nennt das Ergebnis (z. B. *„0 of 47 engines flag it"*).

> Die Release-Notes sind **englisch** — auf GitHub ist bei diesem Projekt alles
> englisch, nur die App und dieses Handbuch sind deutsch.

Ein einzelner Treffer dort ist kein Alarm: bei unsignierten Installern sind
Einzelmeldungen (typisch `Wacatac`/`!ml`) Standard. Der Bericht zeigt, **welcher**
Scanner **was** sagt — das ist mehr Information als „Defender hat etwas gesagt".

> **Warum das erlaubt ist, deine Daten aber nie dort landen:** Hochgeladen wird
> **ausschließlich die MSI** — eine Datei, die ohnehin öffentlich auf der
> Releases-Seite liegt. Log-Dateien und Screenshots werden **niemals** irgendwo
> hochgeladen (siehe **[Datenschutz](Datenschutz)**).

### 2. Die Prüfsumme (eine Zeile, 5 Sekunden)

Die Release-Notes nennen die **SHA-256-Prüfsumme** der MSI. Vergleiche sie mit deiner
heruntergeladenen Datei:

```powershell
Get-FileHash "$HOME\Downloads\Basetool.SC.Extractor-2.9.1.msi"
```

(Versionsnummer an deine Datei anpassen. Beim Download von GitHub heißt die Datei
`Basetool.SC.Extractor-<version>.msi` — mit Punkten statt Leerzeichen.)

Stimmt der Wert überein, ist deine Datei **bitgenau** die aus dem Build — nichts wurde
unterwegs verändert. Stimmt er **nicht**, lade sie erneut von der offiziellen
[Releases-Seite](https://github.com/krt-profit/basetool-sc-extractor/releases) und
verwende die alte Datei nicht.

### 3. Der Herkunftsnachweis (für Genaue)

Jede Veröffentlichung trägt zusätzlich eine **signierte Build-Provenance-Attestierung**
(SLSA, über Sigstore). Sie hält fest, **welcher Commit**, **welcher Workflow** und
**welcher Build-Lauf** genau diese Datei erzeugt haben, und ist mit einem
kurzlebigen Zertifikat signiert, das **nur GitHubs Build-Maschine** bekommen kann —
für eine anderswo gebaute MSI lässt sich so etwas nicht herstellen.

Prüfen kannst du das mit der [GitHub CLI](https://cli.github.com/):

```powershell
gh attestation verify "$HOME\Downloads\Basetool.SC.Extractor-2.9.1.msi" --repo krt-profit/basetool-sc-extractor
```

Alle Nachweise liegen außerdem öffentlich unter
[github.com/krt-profit/basetool-sc-extractor/attestations](https://github.com/krt-profit/basetool-sc-extractor/attestations).

> Das ist die stärkste Aussage, die ohne gekauftes Signaturzertifikat möglich ist. Sie
> beseitigt Defenders Heuristik **nicht**, beweist aber, dass die Datei aus dem
> Release-Build dieses Projekts stammt.

---

## Was tun, wenn Defender die Datei blockiert oder löscht

1. **Nicht** irgendwo anders herunterladen. Nur die offizielle
   [Releases-Seite](https://github.com/krt-profit/basetool-sc-extractor/releases).
2. **Gegenprobe machen** — Prüfsumme (2) und/oder Herkunftsnachweis (3) oben.
3. Erst danach, wenn du dich entschieden hast: die Datei in Defender als Ausnahme
   zulassen (*Windows-Sicherheit → Viren- & Bedrohungsschutz → Schutzverlauf* → den
   Eintrag auswählen → **Zulassen**) und die Installation erneut starten.
4. **SmartScreen** beim Start: **„Weitere Informationen" → „Trotzdem ausführen"**.

> **Bitte melden:** Wenn eine neue Version wieder als Fund gemeldet wird, ist eine
> kurze Rückmeldung (mit der Versionsnummer) hilfreich — der Fehlalarm lässt sich bei
> Microsoft als solcher einreichen.

---

## Gut zu wissen

| Frage | Antwort |
|---|---|
| **Wird die App auch beim automatischen Update geprüft?** | Ja — die heruntergeladene MSI wird vor dem Start über **Dateigröße und SHA-256** verifiziert; passt etwas nicht, wird sie verworfen (siehe **[Updates](Updates)**). |
| **Warum signiert ihr die MSI nicht einfach?** | Ein Code-Signing-Zertifikat kostet jährlich Geld. Solange das nicht finanziert ist, treten VirusTotal-Bericht, Prüfsumme und Herkunftsnachweis an seine Stelle. |
| **Ich habe die MSI von einem Kollegen bekommen.** | Prüfsumme vergleichen (2) — dann weißt du sicher, ob es dieselbe Datei ist. Im Zweifel selbst herunterladen. |
| **Schickt die App etwas nach Hause?** | Nein. Beim Start wird nur bei GitHub nach einer neueren Version gefragt; gesendet wird ausschließlich, was du selbst mit **„An Basetool senden"** auslöst (siehe **[Datenschutz](Datenschutz)**). |

---

*Siehe auch:* **[Installation](Installation)** · **[Updates](Updates)** · **[Datenschutz](Datenschutz)** · **[Fehlerbehebung & FAQ](Fehlerbehebung)**
