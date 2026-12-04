# Architektur

> Stand: Konzept. Nichts davon ist implementiert. Annahmen, die noch technisch geprüft werden müssen, sind mit **⚠ prüfen** markiert.

## Leitprinzipien

1. **Die Risiko-Engine ist eine reine Funktion.** Sie bekommt eine Liste von Ereignissen und liefert eine Entscheidung. Kein Windows-Code, keine Uhr, kein Netzwerk darin. Dadurch ist sie auf jedem Betriebssystem testbar und Betrugsabläufe lassen sich als Ereignis-Logs „abspielen“.
2. **Sensoren sind dumm und dünn.** Sie übersetzen Windows-Ereignisse in ein einheitliches Ereignisformat – mehr nicht. Keine Entscheidungen in Sensoren.
3. **Sicher im Zweifel.** Fällt etwas aus (Netz weg, Vertrauensperson antwortet nicht), bleibt eine eingefrorene Sitzung eingefroren.
4. **Datensparsam per Design.** Sensoren vergleichen gegen lokale Listen und verwerfen alles, was nicht passt, sofort. Es gibt keinen Rohdaten-Log.

## Prozessmodell

Windows trennt Dienste (Session 0) von der Benutzeroberfläche. Deshalb zwei Prozesse:

```mermaid
flowchart LR
    subgraph S0["Session 0 – läuft als SYSTEM"]
        SVC[ScamGuard-Dienst<br/>Sensoren · Engine · Reaktionen · Alarm]
    end
    subgraph US["Benutzersitzung"]
        UI[ScamGuard-Oberfläche<br/>Tray-Icon · Warnungen · Einrichtung]
        EXT[Browser-Add-on<br/>optional, Phase 4]
        NMH[Native-Messaging-Host<br/>kleines Relay-Programm]
    end
    SVC <-- Named Pipe<br/>ACL: nur SYSTEM + angemeldeter Benutzer --> UI
    EXT -- Native Messaging --> NMH
    NMH -- Named Pipe --> UI
    SVC -- verschlüsselt über ntfy --> PH[Handy der Vertrauensperson<br/>Web-App / PWA]
    PH -- signierte Freigabe über ntfy --> SVC
```

| Komponente | Läuft als | Aufgabe |
|---|---|---|
| **Dienst** | SYSTEM, Autostart, Wiederherstellung „Neustart“ | Sensoren, Engine, Einfrieren/Netztrennung, Alarm, Manipulationsschutz |
| **Oberfläche** | angemeldeter Benutzer | Warnungen anzeigen, Knöpfe, Einrichtungsassistent. Hat **keine** Rechte, etwas freizugeben. |
| **Begleit-App** | Browser auf dem Handy der Vertrauensperson | Alarme empfangen, Freigabe signieren, Helfer-Fenster öffnen (siehe [vertrauensperson.md](vertrauensperson.md)) |
| **Browser-Add-on** | Browser | optional, nur Zusatzsignale (Scareware-Vollbild). Banking-Erkennung geht auch ohne, siehe [signale.md](signale.md). Der Browser startet für Native Messaging ein eigenes kleines Host-Programm; das leitet nur an die Oberfläche weiter. |

Wichtig: Die Oberfläche darf **nichts** entscheiden. Wenn ein Betrüger sie beendet, läuft der Schutz weiter; der Dienst startet sie neu.

## Ereignisformat

Jeder Sensor liefert dasselbe Format:

```yaml
zeit: 2026-12-02T14:03:11Z
quelle: sensor.fernzugriff
typ: fernsitzung.eingehend.start
details:
  werkzeug: anydesk          # aus Signatur ermittelt, nicht aus Dateiname
  prozess_id: 4711
  partner_id: "123 456 789"  # falls ermittelbar, nur für Allowlist-Abgleich
```

Keine freien Texte, keine Fenstertitel, keine URLs – nur Typen aus einem festen Katalog plus wenige, aufgelistete Felder.

## Risiko-Engine

**Reiner Punktestand reicht nicht.** Eine Summe kann auch aus harmlosen Einzelteilen entstehen (Enkel hilft per AnyDesk + Oma macht danach Online-Banking). Deshalb zwei Ebenen:

1. **Punkte mit Verfall:** Jedes Ereignis bringt Punkte, die über ein Zeitfenster (Vorschlag: 30 Min.) abklingen.
2. **Pflichtbedingungen pro Stufe:** Stufe 2 darf nur auslösen, wenn *zusätzlich* gilt: „eingehende Fernsitzung aktiv UND nicht im Helfer-Fenster“. Ohne laufende Fernsitzung gibt es höchstens Stufe 1.

Regeln liegen als YAML vor, z. B.:

```yaml
regel: banking-waehrend-fernsitzung
wenn:
  - aktiv: fernsitzung.eingehend
  - ereignis: dns.bank
dann:
  punkte: 40
  begruendung: "Online-Banking während fremder Fernsitzung"
```

Jede Entscheidung trägt die Liste der ausgelösten Regeln mit sich. Damit sieht die Vertrauensperson *warum* alarmiert wurde, und Fehlalarme lassen sich nachvollziehen.

Bewusst **kein maschinelles Lernen**: nicht erklärbar, schwer prüfbar, keine Trainingsdaten vorhanden.

## Reaktionen

| Stufe | Reaktion | Technik |
|---|---|---|
| 1 | Vollbild-Hinweis, zwei Knöpfe | Oberfläche, oberstes Fenster |
| 2 | Fernwartungsprogramm einfrieren | Prozess anhalten (`NtSuspendProcess`) |
| 2 | Netz für das Programm sperren | MVP: Windows-Firewall-Regel per COM-API (`INetFwPolicy2`) für den Programmpfad. Später: eigene WFP-Unterschicht. **⚠ prüfen:** Werden bestehende Verbindungen sofort gekappt? Bei IPv4/TCP zusätzlich `SetTcpEntry`; IPv6/UDP offen. Das Einfrieren des Prozesses wirkt aber unabhängig davon. |
| 2 | Alarm an Vertrauensperson | siehe [vertrauensperson.md](vertrauensperson.md) |
| 2 | Hinweis am Bildschirm | „Bitte legen Sie jetzt auf. Ihre Vertrauensperson wurde informiert.“ |

Aufheben nur per signierter Freigabe der Vertrauensperson oder per Offline-Code (siehe dort). Ein Neustart hebt die Sperre nicht auf – der Zustand wird persistiert.

## Technologie-Empfehlung

Siehe [entscheidungen.md](entscheidungen.md). Kurz: **C# / .NET**, Engine als eigenständige Bibliothek, Dienst und Oberfläche als getrennte Programme, Installer per WiX (MSI), Verteilung zusätzlich über winget.

## Geplante Projektstruktur

```
src/
  ScamGuard.Engine/        # reine Logik, plattformunabhängig, voll getestet
  ScamGuard.Rules/         # YAML-Regeln + Werkzeug-Katalog (Signaturen, Domains)
  ScamGuard.Sensors/       # ETW, Prozesse, DNS, Sitzungen – nur Windows
  ScamGuard.Response/      # Einfrieren, Firewall
  ScamGuard.Alert/         # ntfy, Verschlüsselung, Freigaben
  ScamGuard.Service/       # Windows-Dienst, verdrahtet alles
  ScamGuard.UI/            # Tray + Warnfenster
companion/                 # statische Web-App für die Vertrauensperson
tests/
  szenarien/               # nachgestellte Betrugsabläufe als Ereignis-Logs
docs/
```
