# Entscheidungen (ADR-Light)

Jede Entscheidung: Kontext → Vorschlag → Begründung. Status **vorgeschlagen** heißt: noch nicht endgültig, Einwände willkommen.

## E1 – Programmiersprache: C# / .NET (vorgeschlagen)

**Optionen:** Rust, C#.

**Vorschlag: C# (.NET, aktuelle LTS-Version).**

- **ETW:** `Microsoft.Diagnostics.Tracing.TraceEvent` ist ausgereift; in Rust deutlich mehr Handarbeit.
- **Oberfläche:** Große Schrift, Barrierefreiheit (Screenreader, Hochkontrast) mit WPF/WinUI deutlich einfacher als mit Rust-GUI-Bibliotheken.
- **Windows-Dienst, Firewall-COM, Installer (WiX):** alles gut dokumentiert, viele Beispiele.
- **Mitwirkende:** In Österreich/Deutschland (FH, Lehre, Behörden) ist C# verbreiteter.
- Rust wäre bei Speichersicherheit und kleinen Binaries im Vorteil – für dieses Projekt zählt aber Entwicklungstempo mehr. Die Engine ist eine eigenständige Bibliothek und könnte später portiert werden.

## E2 – Lizenz: GPL-3.0 (beschlossen)

Der Code steht unter **GPL-3.0** (siehe [LICENSE](../LICENSE)). Die CC0-Lizenz für die Kataloge (unten) ist weiterhin nur ein Vorschlag.

AGPL-3.0 schützt vor allem gegen Betreiber von **Netzdiensten**, die Code nicht herausgeben. ScamGuard ist ein Desktop-Programm, die AGPL bringt hier keinen zusätzlichen Schutz, schreckt aber manche Mitwirkende ab. GPL-3.0 verhindert ausreichend, dass jemand eine geschlossene Bezahlversion daraus macht.

Regel- und Werkzeugkataloge: zusätzlich unter **CC0** – damit andere Projekte (z. B. Scam Tripwire) sie frei nutzen können.

## E3 – Netztrennung: zuerst Windows-Firewall-API, später WFP (vorgeschlagen)

Die Firewall-COM-API (`INetFwPolicy2`) reicht für den MVP und ist in wenigen Zeilen nutzbar. Eigene WFP-Filter (eigene Unterschicht, nicht von Benutzer-Firewall-Einstellungen überschreibbar) erst, wenn der MVP steht. Das Einfrieren des Prozesses ist ohnehin die erste und wichtigste Maßnahme.

## E4 – Alarmkanal: ntfy + Begleit-Web-App mit Ende-zu-Ende-Verschlüsselung (vorgeschlagen)

- Kein eigener Server nötig, kein Konto, kostenlos, selbst hostbar.
- Signal/Messenger-Bots: rechtlich und technisch wackelig (inoffizielle APIs).
- E-Mail: zu langsam, landet im Spam, kein Rückkanal für Freigaben.
- Eine native Handy-App wäre schöner, ist aber für den Start zu viel Aufwand (zwei App-Stores). Eine PWA reicht.

## E5 – Kein maschinelles Lernen (beschlossen)

Regeln müssen erklärbar, prüfbar und von Beratungsstellen nachvollziehbar sein.

## E6 – Code-Signing über SignPath Foundation (vorgeschlagen)

Ohne Signatur warnt Windows SmartScreen bei der Installation – für die Zielgruppe ein Hindernis. Die **SignPath Foundation** bietet Open-Source-Projekten kostenloses Code-Signing an (Bedingungen: OSI-Lizenz, Builds über öffentliches CI). Damit entfällt die offene Finanzierungsfrage weitgehend. Alternative: Microsoft Artifact/Trusted Signing (kostenpflichtig, Voraussetzungen prüfen).

## E7 – Projektname (offen)

„ScamGuard“ wird bereits von mehreren Apps und Diensten verwendet → Markenrisiko und schlechte Auffindbarkeit. Vor einer öffentlichen Ankündigung umbenennen. Kriterien: deutsch aussprechbar, kurz, freie Domain, keine Markenkollision (Prüfung beim EUIPO/ÖPA).
