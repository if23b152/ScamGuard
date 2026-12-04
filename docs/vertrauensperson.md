# Vertrauensperson: Kopplung, Alarm, Freigabe

Der heikelste Teil des Systems: Er muss für die Vertrauensperson einfach sein und darf für einen Betrüger am PC **nicht** fälschbar sein.

## Grundidee

Alles, was den Schutz lockert (Freigabe, Helfer-Fenster, Deinstallation), muss von einem Gerät kommen, das der Betrüger **nicht** kontrolliert: dem Handy der Vertrauensperson.

## Kopplung (einmalig beim Einrichten)

1. Die Vertrauensperson installiert ScamGuard (realistisch: der Enkel richtet den PC ein).
2. Der PC zeigt einen QR-Code.
3. Die Vertrauensperson öffnet die **Begleit-Web-App** (statische Seite, z. B. GitHub Pages; als PWA installierbar) und scannt.
4. Dabei werden ausgetauscht:
   - ein zufälliges **ntfy-Thema** (nicht erratbar),
   - ein gemeinsamer Schlüssel für die **Verschlüsselung** der Alarm-Inhalte,
   - der **öffentliche Schlüssel** (Ed25519) der Vertrauensperson. Der private Schlüssel bleibt im Handy-Browser.
5. Optional: zweite Vertrauensperson auf dieselbe Weise.

### ⚠ Schlüsselverlust und iPhone

Liegt der private Schlüssel nur im Browser-Speicher, kann er verloren gehen – dann ist keine Freigabe mehr möglich:

- **iOS/Safari** löscht Speicher von Webseiten nach 7 Tagen ohne Nutzung, wenn die Seite **nicht** zum Home-Bildschirm hinzugefügt wurde. Web-Push gibt es auf iOS ebenfalls nur für installierte Web-Apps (ab iOS 16.4).
- Deshalb: Installation als PWA bei der Kopplung **verpflichtend** (der Assistent prüft das), Schlüssel als nicht exportierbarer WebCrypto-Schlüssel in IndexedDB.
- **Wiederherstellung:** Neu-Kopplung darf nie allein am PC möglich sein (sonst koppelt der Betrüger sein eigenes Handy). Vorschlag: Neu-Kopplung muss von der zweiten Vertrauensperson bestätigt werden; gibt es nur eine, per ausgedrucktem Wiederherstellungs-Code aus der Ersteinrichtung. **Offen.**

Warum eine Web-App statt nur ntfy-Benachrichtigungen? ntfy-Aktionsknöpfe können nichts signieren. Ohne Signatur könnte jeder, der das Thema kennt, eine Freigabe schicken.

## Alarm

```mermaid
sequenceDiagram
    participant PC as ScamGuard-Dienst
    participant N as ntfy-Server
    participant H as Handy (Begleit-App)
    PC->>PC: Stufe 2 → Sitzung eingefroren
    PC->>N: verschlüsselter Alarm (Stufe, Gründe, Zeit)
    N->>H: Push: „ScamGuard: Bitte jetzt ansehen“
    H->>H: entschlüsseln, Gründe anzeigen
    H->>N: signierte Antwort: „Freigeben“ oder „Gesperrt lassen“
    N->>PC: Antwort
    PC->>PC: Signatur + Zeitstempel + Nonce prüfen
```

- Der Push-Text ist **neutral** – auf dem Sperrbildschirm steht nichts Persönliches. Erst die App entschlüsselt die Details.
- Inhalt: nur Stufe, ausgelöste Regeln, Zeitpunkt. Keine Bildschirminhalte, keine URLs.
- Jede Antwort enthält eine einmalige Nonce und läuft nach wenigen Minuten ab → kein Wiederabspielen alter Freigaben.
- **Eskalation:** Keine Reaktion nach 10 Min. → zweite Vertrauensperson. Die Sitzung bleibt bis dahin eingefroren.
- Die Begleit-App bietet zusätzlich einen großen Knopf „Mama/Papa jetzt anrufen“.

ntfy: anfangs der öffentliche Server `ntfy.sh` (kostenlos, kein Konto), dokumentiert selbst hostbar. Da der Inhalt Ende-zu-Ende-verschlüsselt ist, sieht der Server nur Ciphertext.

## Offline-Freigabe (kein Internet)

Fallback per **Challenge-Response-Code**:

1. Der PC zeigt einen kurzen Code (z. B. `4F7-K2Q`).
2. Die geschützte Person ruft die Vertrauensperson an **(auf deren Nummer, nicht zurück an den Anrufer!)** und liest den Code vor.
3. Die Begleit-App berechnet daraus einen Antwort-Code.
4. Eingabe am PC → Freigabe.

Der Betrüger kann den Antwort-Code nicht berechnen. Restrisiko: Er bringt das Opfer dazu, die Vertrauensperson zu belügen. Deshalb zeigt die App vor dem Antwort-Code eine deutliche Rückfrage („Bist du sicher, dass gerade kein Fremder am Telefon ist?“).

## Helfer-Fenster (echte Familien-Hilfe)

Statt komplizierter Allowlists pro Werkzeug: Die Vertrauensperson öffnet in der App ein **Zeitfenster** (z. B. 60 Min.), in dem Fernzugriff keine Punkte bringt.

- Nur per signierter Nachricht vom Handy, nie am PC selbst.
- Am PC sichtbar: „Helfer-Modus aktiv bis 15:30 (geöffnet von Lukas)“.
- Zusätzlich, wenn technisch zuverlässig: feste Partner-IDs (z. B. AnyDesk-ID des Enkels) als Dauer-Allowlist.

## Was am PC erlaubt ist (ohne Vertrauensperson)

| Aktion | Am PC möglich? |
|---|---|
| Stufe-1-Warnung schließen („Ja, das ist meine Familie“) | ja – das wird aber an die Vertrauensperson **gemeldet** |
| Stufe 2 aufheben | nein |
| Helfer-Fenster öffnen | nein |
| Deinstallieren / Dienst stoppen | nein |
| Vertrauensperson anrufen | ja, ein Knopf |
