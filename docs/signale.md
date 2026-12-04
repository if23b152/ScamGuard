# Signalkatalog

Welche Ereignisse ScamGuard erkennt, wie, und wie hoch das Fehlalarm-Risiko ist. Punktwerte sind **Startwerte** und werden in Phase 4 kalibriert.

> Grundregel: Werkzeuge werden über ihre **Authenticode-Signatur (Herausgeber)** und Hash erkannt, nicht über den Dateinamen. Ein umbenanntes `AnyDesk.exe` ist trotzdem AnyDesk.

## 1. Fernzugriff (Kernsignal)

Das wichtigste Signal. Ohne aktive fremde Fernsitzung gibt es keine Stufe 2.

| Ereignis | Erkennung | Punkte | Fehlalarm-Risiko |
|---|---|---|---|
| Remote-Tool gestartet | ETW `Microsoft-Windows-Kernel-Process` (Prozessstart) + Signaturprüfung | +20 | mittel (Enkel hilft) |
| Remote-Tool neu installiert / heruntergeladen | Prozessstart aus `Downloads`, `%TEMP%` oder Erstausführung | +15 | mittel |
| **Eingehende Sitzung aktiv** | Netzverbindung des Tools zu bekannten Relay-Domains (DNS-ETW) + werkzeugspezifische Hinweise (Log-Dateien, Fensterklassen) **⚠ prüfen je Werkzeug** | +30 | niedrig, wenn Allowlist gepflegt |
| Windows-RDP-Sitzung von außen | `WTSRegisterSessionNotification` / Sitzungstyp RDP | +30 | niedrig bei Privat-PCs. Nur Pro/Enterprise – Windows Home nimmt keine eingehenden RDP-Sitzungen an |
| Quick Assist aktiv | Prozess `QuickAssist.exe` + DNS auf `remoteassistance.support.services.microsoft.com` **⚠ prüfen** | +30 | niedrig |

Erste Werkzeugliste (Katalog als Datei in `ScamGuard.Rules`): AnyDesk, TeamViewer (inkl. QuickSupport), Quick Assist, UltraViewer, RustDesk, Supremo, ScreenConnect/ConnectWise, LogMeIn Rescue, Splashtop SOS, Zoho Assist, AeroAdmin, Ammyy Admin. Scammer weichen auf weniger bekannte Tools aus – deshalb muss der Katalog per signiertem Update erweiterbar sein.

**Partner-ID für die Allowlist:** Einige Tools schreiben die ID der Gegenstelle in lokale Log-Dateien (AnyDesk, TeamViewer). Damit kann man „nur die AnyDesk-ID des Enkels ist erlaubt“ umsetzen. **⚠ prüfen:** Pfade, Formate, Zuverlässigkeit je Version. Robuster und werkzeugunabhängig ist das **Helfer-Fenster** (siehe [vertrauensperson.md](vertrauensperson.md)).

## 2. Typische Betrüger-Befehle

Scammer zeigen fast immer dasselbe „Beweis-Theater“. Gut dokumentiert in öffentlichen Scambaiting-Videos – gute Quelle für Testszenarien.

| Ereignis | Erkennung | Punkte | Bemerkung |
|---|---|---|---|
| Ereignisanzeige (`eventvwr.exe`) während Fernsitzung | Prozessstart | +15 | „Sehen Sie die roten Fehler? Das sind Hacker.“ |
| `tree`, `netstat` aus einer Konsole | Prozessstart von `tree.com` / `netstat.exe` mit Elternprozess `cmd.exe` oder `powershell.exe`; Kommandozeile nur gegen Musterliste, nicht speichern | +15 | gefälschter „Scan“. **Grenze:** `dir /s` ist ein eingebauter cmd-Befehl und startet keinen Prozess – in einem offenen cmd-Fenster getippt, ist er nicht sichtbar (nur bei `cmd /c …`) |
| `msconfig`, `services.msc` | Prozessstart | +10 | „gestoppte Dienste = Virus“. (`syskey` gibt es seit Windows 10 1709 nicht mehr – für Win 10/11 irrelevant) |
| Notepad während Sitzung gestartet | Prozessstart (was getippt wird, wird **nicht** mitgelesen) | +5 | Scammer „schreibt“ der Oma etwas; schwaches Signal |
| Bildschirm schwarz / Privatsphäre-Modus | Werkzeug-spezifisch (Treiber, Anzeigekonfiguration) **⚠ prüfen** | +40 | sehr starkes Signal: Opfer soll nicht sehen, was passiert |
| Mausbewegung ohne lokale Eingabe | Maus-Hook (`WH_MOUSE_LL`), Flag `LLMHF_INJECTED` – **nur zählen, keine Koordinaten, kein Tastatur-Hook**. Läuft in der Oberfläche (Benutzersitzung), nicht im Dienst (Session 0). **⚠ prüfen:** setzen alle Werkzeuge das Flag? | +10 | optional; Tastatureingaben werden nie erfasst |

Alle Befehls-Signale zählen **nur während aktiver Fernsitzung** voll. Ohne Sitzung: 0 Punkte (ein Technik-Hobbyist öffnet auch mal die Ereignisanzeige).

## 3. Geld-Signale

| Ereignis | Erkennung | Punkte |
|---|---|---|
| Bank-Domain während Fernsitzung | **DNS-Client-ETW** (`Microsoft-Windows-DNS-Client`), Abgleich gegen lokale Liste österreichischer/deutscher Banken | +40 |
| Gutschein-/Prepaid-Shop während Sitzung (Paysafecard, Google Play, Steam, Apple) | DNS-ETW | +30 |
| Krypto-Börse während Sitzung | DNS-ETW | +30 |

**Warum DNS statt Browser-Add-on:** DNS-Ereignisse kommen browserunabhängig vom System, ohne dass im Browser etwas installiert werden muss, und lassen sich nicht durch „anderen Browser öffnen“ umgehen. Alles, was nicht auf der Liste steht, wird sofort verworfen.
**⚠ prüfen:** DNS-over-HTTPS im Browser umgeht den Windows-DNS-Client. Gegenmaßnahme: Browser-Richtlinie für DoH setzen oder zusätzlich Verbindungen (SNI/IP) auswerten.

## 4. Browser (optional, Phase 4)

Add-on nur für Signale, die DNS nicht sieht:

| Ereignis | Punkte |
|---|---|
| Scareware-Seite: Vollbild + Tastatursperre + Alarmton + „Microsoft Support“-Telefonnummer | +30 (Einstieg, auch ohne Sitzung → Stufe 1) |
| Download eines Remote-Tools aus dem Browser | +15 |

## 5. Manipulationsversuche

Unabhängig vom Punktestand sofort Alarm an die Vertrauensperson:

- Versuch, Dienst zu stoppen oder zu deinstallieren
- Firewall-Regel von ScamGuard gelöscht
- Systemzeit stark verstellt (Umgehung von Zeitfenstern)

## Offene Fragen

- Wie zuverlässig lässt sich „Tool läuft“ von „eingehende Sitzung ist aktiv“ trennen – je Werkzeug?
- Browserbasierte Fernsteuerung (z. B. Bildschirmfreigabe im Browser + Anweisungen am Telefon) – reicht DNS-Erkennung der Dienste?
- Scammer, die das Opfer selbst tippen lassen („Tippen Sie jetzt 5000 ein“) – ohne Fernsitzung fast nicht erkennbar. Bewusste Grenze.
