# Roadmap (ausführlich)

Änderung gegenüber der ersten Fassung im README: eine **Phase 0** vor dem ersten Code, und der MVP schneidet konsequent auf „erkennen + alarmieren“ zu. Einfrieren kommt erst, wenn Fehlalarme verstanden sind.

## Phase 0 – Grundlagen (ohne Produktcode)

- [ ] Testumgebung: zwei Windows-VMs („Opfer“, „Scammer“), Snapshots
- [ ] **Technische Machbarkeit pro Werkzeug** (kleine Wegwerf-Skripte erlaubt): Lässt sich bei AnyDesk, TeamViewer, Quick Assist eine *aktive eingehende Sitzung* zuverlässig erkennen? Ergebnis als Tabelle in `docs/`
- [ ] Prüfen: DNS-Client-ETW liefert Bank-Domains zuverlässig? Was passiert bei DoH?
- [ ] 5 Betrugsabläufe nachstellen (orientiert an öffentlichen Scambaiting-Aufnahmen) und 3 echte Familien-Hilfe-Abläufe → als Ereignis-Logs festhalten (`tests/szenarien/`)
- [x] Lizenz festlegen (E2: GPL-3.0), LICENSE-Datei anlegen
- [ ] Programmiersprache festlegen (E1)

**Fertig, wenn:** klar ist, welche Signale technisch funktionieren, und es Testszenarien gibt.

## Phase 1 – MVP: Erkennen und Alarmieren

- [ ] Engine-Bibliothek mit Regeln (YAML), Zeitfenster, Pflichtbedingungen – testgetrieben gegen die Szenarien aus Phase 0
- [ ] Windows-Dienst mit Sensor Fernzugriff (Top 3 Werkzeuge)
- [ ] Stufe-1-Warnung (Vollbild, zwei Knöpfe)
- [ ] Alarm über ntfy (zunächst unverschlüsselt, nur Testbetrieb)
- [ ] Einfacher Installer

**Fertig, wenn:** Alle 5 Betrugsszenarien lösen einen Alarm aus und keines der 3 Hilfe-Szenarien (mit Helfer-Fenster) tut es.

## Phase 2 – Begleit-App und Stufe 2

- [ ] Begleit-Web-App: Kopplung per QR, E2E-Verschlüsselung, signierte Antworten
- [ ] Helfer-Fenster
- [ ] Stufe 2: Einfrieren + Firewall-Sperre, Zustand übersteht Neustart
- [ ] Freigabe-Ablauf + Offline-Code + Eskalation an zweite Person
- [ ] Sensor Geld-Signale (DNS)

## Phase 3 – Härtung

- [ ] Manipulationsschutz (Deinstallation nur mit Freigabe, Tamper-Alarm)
- [ ] Sensor Befehle (Ereignisanzeige, cmd-Muster)
- [ ] Signierte Regel-/Katalog-Updates
- [ ] Code-Signing über SignPath, Verteilung über winget
- [ ] Barrierefreiheits-Test (Screenreader, 200 % Skalierung, Hochkontrast)

## Phase 4 – Praxis und Partner

- [ ] Pilot mit 5–10 Familien (Fehlalarm-Quote messen, Punktwerte kalibrieren)
- [ ] Browser-Add-on (Scareware)
- [ ] Gespräche mit Watchlist Internet / ÖIAT, Seniorenverbänden, Polizei-Prävention
- [ ] Förderantrag Netidee (Einreichfristen prüfen)

## Erfolgskriterien für Version 1.0

| Kriterium | Ziel |
|---|---|
| Erkennung nachgestellter Betrugsabläufe | ≥ 90 % |
| Fehlalarme Stufe 2 im Pilot | < 1 pro Monat und Haushalt |
| Zeit bis zum Alarm am Handy | < 30 Sekunden nach Auslösen |
| Einrichtung durch Angehörige | < 10 Minuten |
| Bedienung durch geschützte Person | keine nötig |
