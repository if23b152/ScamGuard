# Bedrohungsmodell und Grenzen

Ehrlich sein über das, was ScamGuard kann und was nicht, ist Teil des Konzepts.

## Angreifer

| Angreifer | Fähigkeiten | Ziel von ScamGuard |
|---|---|---|
| **A1 – typischer Callcenter-Scammer** | Skript, Standard-Remote-Tools, soziale Manipulation, kennt ScamGuard nicht | zuverlässig erkennen und stoppen |
| **A2 – Scammer, der ScamGuard kennt** | weiß, dass es da ist; versucht, Opfer zum Deinstallieren zu bringen, weicht auf seltene Tools aus | Manipulation verhindern oder zumindest **melden**; Katalog aktuell halten |
| **A3 – technisch versierter Angreifer mit Admin-Rechten** | beendet Dienste, löscht Regeln, nutzt eigene Tools | **nicht verhinderbar.** Ziel: Alarm auslösen, bevor er fertig ist |

## Warum quelloffene Regeln kein Problem sind

Scammer können die Regeln lesen. Das Kernsignal – *eine fremde, nicht freigegebene Fernsitzung* – lässt sich aber nicht wegoptimieren, ohne auf den Fernzugriff ganz zu verzichten. Die Zusatzsignale sind Bonus.

## Manipulationsschutz

| Maßnahme | Wirkung |
|---|---|
| Dienst läuft als SYSTEM, Wiederherstellung „neu starten“ | Benutzer ohne Admin kann ihn nicht stoppen |
| Deinstallation nur mit Freigabe (MSI-Custom-Action fragt Dienst) | „Deinstallieren Sie das“ scheitert |
| Stopp-/Deinstallationsversuch → sofortiger Alarm | Angreifer A3 wird zumindest gemeldet |
| **Empfehlung beim Einrichten: Alltagskonto ohne Admin-Rechte** | Die größte einzelne Verbesserung. Viele Remote-Tools brauchen dann UAC-Bestätigung, die der Scammer nicht sieht/kann |
| Signierte Regel-Updates | gefälschte Updates werden verworfen |

**Grenze:** „Protected Process Light“ (wie bei Virenscannern) setzt eine Microsoft-Freigabe (ELAM) voraus – für ein kleines Open-Source-Projekt unrealistisch. Wer Admin ist, kann ScamGuard beenden.

## Fehlalarme sind auch eine Bedrohung

Ein Tool, das zu oft falsch alarmiert, wird deinstalliert – und schützt dann gar nicht mehr. Deshalb:

- Stufe 2 nur mit Pflichtbedingung „fremde Fernsitzung aktiv“.
- Helfer-Fenster muss in unter 30 Sekunden per Handy öffnbar sein.
- Kalibrierung mit echten Familien-Hilfe-Abläufen, nicht nur mit Betrugsszenarien.

## Datenschutz (DSGVO)

ScamGuard überwacht den PC eines erwachsenen Menschen – auch wenn es gut gemeint ist.

- **Einwilligung:** Die geschützte Person muss beim Einrichten selbst zustimmen. Klare Erklärung in einfacher Sprache.
- **Transparenz:** Tray-Icon immer sichtbar; Seite „Was sieht ScamGuard?“ mit der Liste aller Signale.
- **Datenminimierung:** keine Inhalte, keine Historie. Alarme enthalten nur Stufe, Regeln, Zeit.
- **Lokales Protokoll:** nur Alarme der letzten 30 Tage, für die geschützte Person einsehbar.
- **Kein Server des Projekts:** ntfy-Inhalte sind Ende-zu-Ende-verschlüsselt.

## Ausdrücklich außerhalb des Schutzbereichs

- Betrug ganz ohne PC (Telefon, Haustür, „Enkeltrick“)
- Opfer überweist selbst am Handy
- Phishing-Mails/SMS ohne Fernsitzung
- Schadsoftware (dafür gibt es Defender)
