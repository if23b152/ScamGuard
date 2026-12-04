# ScamGuard

> **Status: Konzeptphase.** Es gibt noch keine lauffähige Software – dieses Repository beschreibt, was gebaut werden soll.

Ein kostenloses, quelloffenes Windows-Programm, das ältere und wenig technikaffine Menschen vor **Tech-Support- und Fernzugriff-Betrug** schützt. Es erkennt lokal auf dem PC das typische Muster eines Betrugsanrufs, stoppt die fremde Fernsitzung und alarmiert eine **Vertrauensperson** (z. B. Sohn, Tochter, Enkel) auf dem Handy.

Alles läuft lokal. Keine Cloud-Pflicht, keine Bildschirmaufnahmen, kein Mitlesen von Eingaben.

## Warum?

Betrüger rufen an, geben sich als Microsoft, Bank oder Polizei aus und bringen ihr Opfer dazu, ein Fernwartungsprogramm wie AnyDesk, TeamViewer oder Quick Assist zu installieren. Danach zeigen sie einen gefälschten „Virenbeweis“ und räumen über das Online-Banking das Konto leer.

- **USA 2025 (FBI IC3):** Menschen ab 60 meldeten **7,75 Mrd. USD** Verluste (+59 % zum Vorjahr), über 201.000 Beschwerden.
- **Österreich 2025 (BKA):** **63.459** Cybercrime-Anzeigen, davon rund 31.000 Internetbetrug.

Antivirenprogramme helfen hier kaum: Die verwendeten Tools sind legitime, signierte Software. Der Betrug ist ein **Verhaltensmuster**, keine Schadsoftware.

## Was es schon gibt

| Lösung | Was sie tut | Was fehlt |
|---|---|---|
| [Seraph Secure](https://www.seraphsecure.com) | Erkennt Remote-Tools und Scam-Websites, alarmiert Familie | Proprietär, nur Englisch, Familien-Alarm nur im Bezahlplan |
| [Scam Tripwire](https://www.github.com/rcmaehl/Scam-Tripwire) | Verhindert den Start gängiger Remote-Tools | Nur Blockade – kein Kontext, keine Vertrauensperson, keine Ausnahmen für echte Hilfe |
| [Edge Scareware Blocker](https://blogs.windows.com/msedgedev/27/stand-up-to-scareware-with-scareware-blocker/) | Erkennt Fake-Virus-Vollbildseiten | Nur Edge, nur der Einstieg – nicht die Fernsitzung |
| [Fake-Shop Detector](https://fakeshop.at/en/research/) | Warnt vor Fake-Onlineshops | Anderes Szenario |

**Die Lücke:** Es gibt kein quelloffenes, deutschsprachiges Tool, das Fernzugriff-Betrug **im Kontext** erkennt, echte Familien-Hilfe weiterhin erlaubt und eine Vertrauensperson einbindet.

## Was neu sein soll

- **Kontext statt Einzelsignal:** AnyDesk allein ist kein Betrug. Erst die Kombination mehrerer Signale (Fernsitzung + Fake-„Virenbeweis“ + Online-Banking) löst eine Reaktion aus.
- **Echte Hilfe bleibt möglich:** Eine Allowlist erlaubt z. B. die Fernwartung durch den Enkel.
- **Vertrauensperson statt Alleingang:** Im Ernstfall bekommt ein Familienmitglied eine Push-Nachricht und entscheidet über die Freigabe.
- **Schwer auszutricksen:** „Deinstallieren Sie das, das ist ein Virus“ funktioniert nicht – Deinstallieren nur mit Freigabe der Vertrauensperson.
- **Barrierearm:** Deutsch, große Schrift, einfache Sprache, maximal zwei Knöpfe pro Meldung.
- **Nachvollziehbar:** Die Erkennungsregeln liegen als lesbare Dateien vor.

## So soll es funktionieren

```mermaid
flowchart TB
    subgraph PC["Laptop der geschützten Person (lokal)"]
        S1[Sensor: Fernzugriff]
        S2[Sensor: Bildschirm]
        S3[Sensor: Befehle]
        S4[Browser-Add-on]
        E[Risiko-Engine<br/>Punkte + Regeln]
        R1[Warnen / Sitzung einfrieren]
        R2[Alarm senden]
        S1 --> E
        S2 --> E
        S3 --> E
        S4 --> E
        E --> R1
        E --> R2
    end
    A[Allowlist<br/>echte Familien-Hilfe] --> S1
    U[Signierte Regel-Updates] --> E
    R2 --> F[Vertrauensperson<br/>Push / Signal / Mail]
```

Sensoren melden nur Ereignisse („AnyDesk gestartet“, „Bank-Domain geöffnet“). Die Risiko-Engine zählt Punkte innerhalb eines Zeitfensters. Beispiel (Punktwerte sind vorläufig und müssen noch kalibriert werden):

| Ereignis | Punkte | Summe | Reaktion |
|---|---|---|---|
| AnyDesk wird gestartet (nicht auf Allowlist) | +20 | 20 | – |
| Eingehende Fernsitzung startet | +30 | 50 | **Stufe 1:** ruhige Warnung |
| Ereignisanzeige und CMD werden geöffnet | +25 | 75 | – |
| Online-Banking während der Sitzung | +40 | 115 | **Stufe 2:** Stopp + Alarm |

- **Stufe 1** – Vollbild-Hinweis: „Kennst du die Person am Telefon persönlich? Microsoft, Banken und die Polizei rufen niemals an und verlangen Fernzugriff.“ Knöpfe: *Vertrauensperson anrufen* / *Ja, das ist meine Familie*.
- **Stufe 2** – Das Fernwartungsprogramm wird eingefroren und vom Netz getrennt (Windows Filtering Platform), die Vertrauensperson wird alarmiert. Freigabe nur durch sie, nicht am PC selbst.

## Roadmap

**Phase 1 – MVP**
- [ ] Sensor Fernzugriff (AnyDesk, TeamViewer, Quick Assist u. a.)
- [ ] Allowlist für erlaubte Helfer
- [ ] Alarm an Vertrauensperson über ntfy
- [ ] Testumgebung mit zwei Windows-VMs

**Phase 2 – Risiko-Engine**
- [ ] Punktesystem mit Zeitfenster
- [ ] Regelformat (YAML)
- [ ] Vollbild-Warnung (Stufe 1)
- [ ] Sitzung einfrieren + Netztrennung (Stufe 2)
- [ ] Freigabe-Ablauf über die Vertrauensperson

**Phase 3 – Weitere Sensoren und Schutz**
- [ ] Sensor Befehle (Ereignisanzeige, CMD usw.)
- [ ] Sensor Bildschirm (Schwarzbild, Overlay)
- [ ] Manipulationsschutz (Deinstallation nur mit Freigabe)
- [ ] Signierte Regel-Updates

**Phase 4 – Browser und Partner**
- [ ] Browser-Add-on (Scareware, Banking während Sitzung)
- [ ] Kalibrierung der Punktwerte mit nachgestellten Betrugsabläufen
- [ ] Gespräche mit Watchlist Internet / ÖIAT
- [ ] Förderantrag bei Netidee

## Konzept-Dokumente

| Dokument | Inhalt |
|---|---|
| [Architektur](docs/architektur.md) | Dienst + Oberfläche, Ereignisformat, Risiko-Engine, Reaktionen |
| [Signalkatalog](docs/signale.md) | Was erkannt wird, wie, mit welchem Fehlalarm-Risiko |
| [Vertrauensperson](docs/vertrauensperson.md) | Kopplung per QR, verschlüsselter Alarm, signierte Freigabe, Helfer-Fenster |
| [Bedrohungsmodell](docs/bedrohungsmodell.md) | Angreifertypen, Manipulationsschutz, Datenschutz, Grenzen |
| [Entscheidungen](docs/entscheidungen.md) | Sprache, Lizenz, Alarmkanal, Code-Signing, Name |
| [Roadmap](docs/roadmap.md) | Phasen mit Abnahmekriterien |

## Noch offen

- **Projektname:** TBD – „ScamGuard“ ist mehrfach vergeben, siehe [E7](docs/entscheidungen.md#e7--projektname-offen)
- **Lizenz:** Vorschlag GPL-3.0, Kataloge CC0 ([E2](docs/entscheidungen.md))
- **Programmiersprache:** Vorschlag C# / .NET ([E1](docs/entscheidungen.md))
- **Fehlalarme:** Punktwerte müssen kalibriert werden, damit echte Familien-Hilfe nicht gestört wird.
- **Technisch zu testen:** Erkennung „aktive eingehende Sitzung“ je Werkzeug, Quick Assist (Store-App/WebView2), Fernsteuerung direkt im Browser, DNS-over-HTTPS, Abbruch laufender IPv6/UDP-Verbindungen.
- **Code-Signing:** Vorschlag SignPath Foundation (kostenlos für Open Source, [E6](docs/entscheidungen.md))

## Mitmachen

Das Projekt steht ganz am Anfang. Besonders willkommen sind:

- Erfahrung mit Windows-Interna (ETW, WFP, Dienste) in Rust oder C#
- Erfahrungsberichte von Betroffenen, Angehörigen oder Beratungsstellen
- Feedback zum Konzept – gern als [Issue](../../issues)

## Abgrenzung / Disclaimer

- **Kein Antivirenprogramm** und kein Ersatz für Windows Defender.
- **Keine Überwachung:** keine Bildschirmaufnahmen, keine Tastatureingaben, keine Browser-Historie. An die Vertrauensperson gehen nur Alarmstufe, Grund und Zeitpunkt.
- **Kein Cloud-Dienst, kein Abo.**
- **Kein Schutz** vor Betrug, der komplett ohne PC abläuft (z. B. reine Telefon-Überweisungsbetrüge).
- Das Tool kann **keinen vollständigen Schutz garantieren**. Im Zweifel gilt immer: auflegen und bei der Bank oder Polizei selbst zurückrufen.

## Quellen

- FBI IC3 2025: [HousingWire](https://www.housingwire.com/articles/fbi-seniors-cybercrime-2025/), [AARP](https://www.aarp.org/money/scams-fraud/fbi-ftc-report-2025-losses.html)
- BKA Cybercrime-Report 2025: [PDF](https://www.bundeskriminalamt.at/306/files/307-2026-ccr-2025-a4-v20260812-bf.pdf), [vienna.at](https://www.vienna.at/cybercrime-bleibt-hoch-63-459-anzeigen-in-oesterreich/10419491)
- [Windows Filtering Platform (Microsoft Docs)](https://learn.microsoft.com/en-us/windows/win32/fwp/windows-filtering-platform-start-page)
