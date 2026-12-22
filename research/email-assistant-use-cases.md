# Persönlicher E-Mail-Assistent – Use Cases

Ziel: Ein Agent wertet E-Mails im mailbox.org-Postfach aus und verarbeitet sie. Die Anbindung läuft über IMAP, SMTP, CalDAV und CardDAV (siehe [mailbox-org-mcp-options.md](mailbox-org-mcp-options.md)).

## Funktionsumfang (erste Ausbaustufe)

| # | Use Case | Ablauf / Ergebnis | Benötigt |
|---|---|---|---|
| 1.1 | **Posteingang sortieren** | Neue Mails einordnen: *Handeln*, *Antworten*, *Lesen*, *Info*, *Newsletter*, *Spam-Verdacht* | IMAP lesen, Flags/Keywords setzen |
| 1.2 | **Priorität erkennen** | Wichtige Absender (VIPs aus CardDAV), Fristen und Dringlichkeit erkennen und markieren | IMAP, CardDAV |
| 1.3 | **Automatisch ablegen** | Mails in Ordner verschieben, z. B. Rechnungen, Bestellungen, Reisen, Behörden | IMAP verschieben |
| 3.1 | **Antwortentwürfe** | Vorschlag im Ordner *Entwürfe* ablegen; gesendet wird erst nach Freigabe | IMAP (APPEND in Entwürfe) |
| 3.3 | **Erinnern ohne Antwort** | Ich habe etwas gefragt, aber nach X Tagen keine Antwort: Nachfass-Mail als Entwurf vorschlagen | IMAP (Gesendet + Posteingang abgleichen) |
| 4.1 | **Einladungen bearbeiten** | ICS-Anhang lesen, auf Konflikte prüfen, Zusage, Absage oder Vorläufig vorschlagen | CalDAV, `PARTSTAT`, iMIP-REPLY per SMTP |
| 4.2 | **Termine im Text erkennen** | „Treffen wir uns Do 14 Uhr?“ wird zum Terminvorschlag mit Kalendereintrag | CalDAV schreiben |
| 4.4 | **Fristen übernehmen** | Zahlungs- und Rückgabefristen oder Behördentermine als Termin oder Erinnerung eintragen | CalDAV (VEVENT/VTODO) |
| 5.1 | **Rechnungen und Belege** | Betrag, Fälligkeit und Absender erkennen, PDF speichern, z. B. für die Steuer | IMAP (Anhänge), Dateiablage |
| 5.2 | **Bestellungen und Lieferungen** | Status, Sendungsnummer, Rückgabefrist erkennen | IMAP |

## Leitplanken

- **Automatisch erlaubt:** lesen, einordnen, markieren, verschieben in festgelegte Ordner, Entwürfe anlegen
- **Nur nach Freigabe:** senden, löschen, Termine zusagen oder absagen, Kalendereinträge anlegen
- **Datenschutz:** lokale MCP-Server oder Docker bevorzugen; App-Passwörter in 1Password
- **Auslöser:** Zeitplan, IMAP IDLE (neue Mail) oder manueller Aufruf
- **Nachvollziehbarkeit:** jede Aktion des Agenten wird protokolliert

## Spätere Ausbaustufen (Backlog)

| # | Use Case |
|---|---|
| 1.4 | Newsletter und Werbung bündeln, Abmeldelink anbieten |
| 1.5 | Sieve-Regeln aus wiederkehrenden Mustern vorschlagen |
| 2.1 | Tägliche Übersicht |
| 2.2 | Threads zusammenfassen |
| 2.3 | Wochenrückblick |
| 2.4 | Suche in normaler Sprache |
| 3.2 | Standardantworten aus Vorlagen |
| 3.4 | Ton und Sprache anpassen, übersetzen |
| 4.3 | Freie Zeiten vorschlagen |
| 4.5 | Reisebuchungen als Termine eintragen |
| 5.3 | Verträge und Abos: Kündigungsfristen und Preiserhöhungen |
| 5.4 | Kontakte aus Signaturen pflegen |
| 5.5 | Aufgaben aus Mails übernehmen |
| 6.1 | Phishing erkennen |
| 6.2 | Postfach aufräumen |
| 6.3 | Erledigte Threads archivieren |
