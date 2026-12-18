# mailbox.org – Anbindung per MCP / Plugins (Mail, CalDAV, CardDAV)

Ziel: Mail und Kalender von mailbox.org per Agent lesen, schreiben, löschen und verschieben sowie Termine annehmen. Lokale MCP-Server (auch Docker) und Remote-MCP sind erlaubt. Allgemeine Protokolle (IMAP, CalDAV, CardDAV) werden bevorzugt, weil sie wiederverwendbar sind.

## 1. Offizielle Schnittstellen von mailbox.org

mailbox.org bietet **keine offizielle API und keinen offiziellen MCP-Server**. Nutzbar sind die Standardprotokolle:

| Dienst | Server | Port / Verschlüsselung |
|---|---|---|
| IMAP | `imap.mailbox.org` | 993 SSL/TLS |
| SMTP | `smtp.mailbox.org` | 465 SSL/TLS oder 587 STARTTLS |
| CalDAV | `https://dav.mailbox.org` (pro Kalender `/caldav/<id>`) | 443 HTTPS |
| CardDAV | `https://dav.mailbox.org/carddav/<id>` | 443 HTTPS |
| ManageSieve | `imap.mailbox.org` | 4190 STARTTLS |
| ActiveSync | eingeschränkt verfügbar | – |

- Benutzername ist die Hauptadresse.
- Für IMAP/SMTP gibt es ein **E-Mail-App-Passwort**. Für CalDAV/CardDAV gibt es ein separates **Anwendungspasswort** mit der Voreinstellung „CalDAV/CardDAV“. Bei aktivierter 2FA sind App-Passwörter Pflicht.
- **Termin annehmen** heißt technisch: den `PARTSTAT` des eigenen `ATTENDEE` setzen (iTIP, RFC 5546).
- **Organisator benachrichtigen** geht auf zwei Wegen:
  - über CalDAV Scheduling (RFC 6638). Ob mailbox.org/OX das unterstützt, ist **nicht getestet**.
  - über eine iMIP-REPLY per SMTP.

## 2. MCP-Server speziell für mailbox.org / Open-Xchange

| Projekt | Protokolle | Funktionen / Hinweise |
|---|---|---|
| `soenkenils/mailbox-mcp-server` | IMAP, SMTP, CalDAV, Sieve | Kalender-CRUD, **kein** Verschieben, **kein** RSVP. Läuft per stdio oder gehostet per HTTP + OAuth |
| `getrdone/mailbox-org-mcp` | IMAP, SMTP, Sieve, CalDAV, CardDAV, WebDAV | 56 Tools |
| `hy26v` **mbx** | OX HTTP API | 87 Operationen. CLI + MCP + Claude-Plugin, Docker |
| `Rheopyrin/ox-mcp` | OX: Mail, Sieve, CalDAV, CardDAV | Zusagen/Absagen/Vorläufig. Schreibzugriffe nur nach Opt-in |

## 3. Allgemeine CalDAV-MCP-Server

| Projekt | Hinweise |
|---|---|
| **`ni-c/caldav-mcp`** (Empfehlung) | Nennt mailbox.org ausdrücklich, 22 Tools, `move_event`, `respond_to_event`, Rückfragen vor Aktionen, Allow-/Deny-Filter |
| `gelse/caldav-mcp` | Docker-Image auf ghcr, kann verschieben |
| `langmail/caldav-mcp` | Docker |
| `wyattjoh/caldav-mcp` | HTTP mit OAuth 2.1 |
| `honest-magic/caldav-mcp` | – |
| `duanefields/dav-mcp` | CalDAV/CardDAV, RSVP |

## 4. Allgemeine IMAP-/Mail-MCP-Server

| Projekt | Hinweise |
|---|---|
| `nikolausm/imap-mcp-server` | IMAP |
| `codefuturist/email-mcp` | Liest ICS-Anhänge aus, IMAP IDLE |
| `agimenezdev/imap-mcp` | IMAP |
| `boutquin/mcp-server-email` | IMAP/SMTP |
| `Annseraf/mcp-mail` | IMAP/SMTP |
| Docker `n24q02m/email` | Docker-Image |

Eigene Server lassen sich auch als Custom Catalog in das **Docker MCP Toolkit** importieren.

## 5. Gehostete Remote-MCP-Dienste

- **anymailmcp.com**: IMAP + CalDAV
- **mcpemails.com**
- **WorkAist**

> Datenschutz: Bei diesen Diensten liegen die Zugangsdaten und die Mails bei einem Drittanbieter. Für mailbox.org-Nutzer ist das meist nicht gewünscht.

## 6. CLI + Skill (statt MCP)

- **himalaya** (Mail-CLI). Hat einen eigenen MCP-Modus: `himalaya mcp --allow-write`
  - Skills dafür: `ph33nx/claude-code-email-skill`, `milojarow/himalaya-skills`
- **vdirsyncer + khal** (Kalender) und **khard** (Kontakte)
  - Skills dafür: `lvndry/jazz` (Kalender), `clawic/skills` (CalDAV)
- `simoninglis/claude-code-eso`

## 7. Selbst bauen

Ein eigener MCP-Server in Python mit:

- `caldav` + `icalendar` für Kalender und Kontakte
- `imaplib` / `smtplib` (oder `imapclient`) für Mail
- RSVP über das Setzen von `PARTSTAT` und eine iMIP-REPLY per SMTP

## 8. Empfehlung

1. **Kalender:** `ni-c/caldav-mcp`. Er kann verschieben und zusagen, fragt vor Aktionen nach und unterstützt Filter.
2. **Mail:** ein allgemeiner IMAP-MCP-Server (z. B. `codefuturist/email-mcp`) oder `himalaya mcp`.
3. **Alles in einem:** `Rheopyrin/ox-mcp`.
4. **Maximaler Funktionsumfang über die OX-API:** `mbx`.
5. **Unbedingt testen:** Bekommen externe Organisatoren nach einer Zusage per CalDAV wirklich eine Benachrichtigung? Falls nicht, muss die iMIP-REPLY per SMTP verschickt werden.
6. Zugangsdaten als App-Passwörter in 1Password ablegen und in die OpenCode-Konfiguration einbinden.
