# Architektur-Bewertung – Persönlicher E-Mail-Assistent

Grundlage: [email-assistant-use-cases.md](email-assistant-use-cases.md) (erste Ausbaustufe: 1.1, 1.2, 1.3, 3.1, 3.3, 4.1, 4.2, 4.4, 5.1, 5.2) und [mailbox-org-mcp-options.md](mailbox-org-mcp-options.md).

## Rahmenbedingungen

- **Community-Projekt, Open Source:** Alle Kernkomponenten brauchen eine OSI-konforme Lizenz.
- **Lernziel Coordinator/Worker:** Ein Coordinator nimmt Tasks an und delegiert sie an spezialisierte Worker (Sub-Agents mit eigenen Regeln und eigenem Kontext, Prozesse der Workflow-Engine, Worker in Minikube).
- **Verteilt betreibbar:** Coordinator z. B. bei einem Hyperscaler. Worker für Human in the Loop (HITL) oder Browserzugriff laufen lokal, z. B. in Minikube.
- **Nicht alles mit LLMs:** Jede Funktion soll sich später durch Shell-Skripte, eigene Microservices oder Regeln ersetzen lassen, vor allem stark deterministische Aufgaben (siehe Abschnitt 4).

## 1. Wahl der Workflow-Engine

### Was die Use Cases verlangen

| Anforderung | Kommt aus |
|---|---|
| Lange Wartezeiten (Tage) mit dauerhaft gespeichertem Zustand | 3.3, 4.4 |
| Auf eine Freigabe warten (HITL) | 3.1, 4.1, 4.2, 4.4 |
| Bestimmte Aufgaben gezielt an spezialisierte Worker schicken | Lernziel Coordinator/Worker |
| Worker auf anderen Maschinen, auch hinter NAT | Verteilung zwischen Cloud und lokal |
| Wiederholungen, Idempotenz, Audit-Verlauf | Leitplanken |
| OSI-konforme Lizenz | Community-Projekt |

### Kandidaten (GitHub-Stand vom 22.12.2026)

| Projekt | ⭐ | Lizenz | Passt? | Bewertung |
|---|---|---|---|---|
| **conductor-oss/conductor** | 32,6k | Apache-2.0 | ⭐⭐⭐ | Worker fragen per HTTP oder gRPC nach Task-Typ ab, also nur ausgehende Verbindungen und Leitung an Spezialisten. Fertige `HUMAN`- und `WAIT`-Tasks, Workflows als JSON |
| **temporalio/temporal** | 25,2k | MIT | ⭐⭐⭐ | Task Queues, Workflows als Code, Signals und Updates für HITL, dauerhafte Timer. Größte Community |
| **hatchet-dev/hatchet** | 8,5k | MIT | ⭐⭐⭐ | Schlanker als Temporal, Durable Tasks, Leitung über Worker-Labels, für AI-Agents gebaut |
| cadence-workflow/cadence | 9,6k | Apache-2.0 | ⭐⭐ | Vorgänger von Temporal, kleineres Ökosystem |
| PrefectHQ/prefect | 24,4k | Apache-2.0 | ⭐⭐ | Work Pools mit Workern, die nur ausgehend abfragen, `pause_flow_run` für HITL. Nur Python, auf Datenpipelines ausgerichtet |
| dapr/dapr + dapr-agents | 26,3k / 0,8k | Apache-2.0 | ⭐⭐ | Sidecar-Laufzeit, sehr lehrreich. Die Maschinen müssen sich aber gegenseitig erreichen |
| kestra-io/kestra | 30,6k | Apache-2.0 | ⭐⭐ | YAML-Flows. Getrennte Worker-Gruppen vermutlich nur in der Enterprise-Version (prüfen) |
| argoproj/argo-workflows | 17,2k | Apache-2.0 | ⭐ | Läuft nur innerhalb von Kubernetes |
| dbos-inc/dbos-transact-py | 1,8k | MIT | ⭐ | Bibliothek ohne eigenen Server, alle Worker brauchen Zugriff auf Postgres |
| triggerdotdev/trigger.dev | 17,0k | Apache-2.0 | ⭐ | Die Plattform führt die Tasks selbst aus, eigene lokale Worker passen schlecht |

**Ungeeignet als Kern (Lizenz):** n8n (Sustainable Use License), Restate und Golem (BUSL-1.1), Inngest (SSPL), iii (ELv2-Anteil), Camunda (Camunda License), Windmill (proprietäre Enterprise-Funktionen).

**Agent-Frameworks innerhalb der Worker:** pydantic-ai (MIT, typisierte Ausgaben, Integrationen für Temporal, DBOS und Prefect), openai-agents-python (MIT, Temporal-Integration), langgraph (MIT).

**Protokolle:** MCP für Tools. **A2A** (Apache-2.0) als mögliche Vorlage für den Vertrag zwischen Coordinator und Worker-Agents (Agent Cards, Tasks, Zustand `input-required`).

### Empfehlung

- Spike mit Use Case **4.1** (ICS, CalDAV-Konflikte, Freigabe, iMIP-REPLY) in **Temporal**, **Conductor OSS** und **Hatchet**. Bewertet wird nach einer festen Kriterienmatrix, das Ergebnis halten wir als ADR fest. Zur Matrix gehören auch „Status pro Mail in der mitgelieferten UI“ und „Freigabe ohne eigene UI“ (siehe Abschnitt 6).
- Der Coordinator arbeitet deterministisch. Das LLM klassifiziert nur und liefert strukturierte Daten. Welche Fähigkeit daraus folgt, entscheidet der Coordinator anhand fester Regeln.

## 2. Repository- und Registry-Konzept

### Monorepo

```
pim-agent/
├── contracts/            # JSON-Schemas: Tasks, Ergebnisse, Domänenobjekte, Events
├── coordinator/          # Workflows, keine Seiteneffekte
├── workers/
│   ├── mail-imap/        # IMAP/SMTP: lesen, Flags setzen, verschieben, Entwurf, senden
│   ├── calendar-caldav/  # CalDAV/CardDAV, RSVP
│   ├── agent-runtime/    # führt Agent-Definitionen aus (LLM)
│   ├── exec-script/      # führt Skripte nach dem Skript-Vertrag aus (Abschnitt 4)
│   ├── documents/        # PDFs extrahieren und ablegen
│   ├── hitl/             # Freigabe-UI bzw. -Kanal
│   └── browser/          # später: Playwright
├── agents/               # LLM-Implementierungen: agent.yaml, prompt.md, rules.md
├── scripts/              # Skript-Implementierungen: script.yaml, run.sh / run.py
├── services/             # eigene Microservices als Implementierungen
├── conformance/          # Testfälle pro Fähigkeit, für alle Implementierungen gleich
├── triggers/imap-idle/   # startet Workflows bei neuer Mail
├── registry/             # capabilities/ (Fähigkeiten) und workers/ (Manifeste)
├── deploy/               # compose/, helm/, kustomize/overlays/{local,minikube,cloud}
└── docs/adr/
```

### Registries

| Registry | Inhalt | Start | Später |
|---|---|---|---|
| **Fähigkeiten** | Name, Schema für Ein- und Ausgabe, Rechte-Stufe | YAML in `registry/capabilities/` | – |
| **Implementierungen / Worker** | Welche Implementierung eine Fähigkeit erfüllt (Art, Version, Task Queue, Platzierung, Secrets) | YAML in `registry/workers/`, in der CI geprüft | Worker melden sich per Heartbeat selbst an |
| **Agents** | Prompt, Regeln, Modell, Tools, Ausgabe-Schema | `agents/` | OCI-Artefakt |
| **Schemas** | Verträge, generierte Typen | `contracts/` | PyPI- und npm-Pakete |
| **Container / Helm** | Images, Charts | GHCR | – |

## 3. Verträge zwischen den Komponenten

### Grundprinzip: Vorschlag und Ausführung getrennt

```
Trigger ──MailReceived──▶ Coordinator ──Activity-Aufruf──▶ Implementierung (Agent | Skript | Service | Regel)
                              │◀── Ergebnis (+ ProposedAction[]) oder Fehler ──┘
                              ▼
                         Policy-Prüfung ──(Freigabe nötig)──▶ HITL ──Decision──┐
                              │ (automatisch erlaubt)                           │
                              ▼◀─────────────────────────────────────────────────┘
                     Ausführungs-Worker (mail-imap, calendar-caldav) ──▶ mailbox.org
```

Die Verträge haben zwei Ebenen: **fachliche Verträge**, die wir selbst definieren und die unabhängig von der Engine sind (3.1), und **technische Felder**, die die Workflow-Engine ohnehin liefert (3.2).

### 3.1 Fachliche Verträge

| Vertrag | Zwischen | Wichtige Felder |
|---|---|---|
| Event `MailReceived` | Trigger → Coordinator | `account`, `mailbox`, `uidvalidity`, `uid`, `message_id` (nur Referenzen) |
| Task-Eingabe | Coordinator → Implementierung | `capability`, `schema_version`, `input`, `context_refs`, `policy`, `idempotency_key` |
| Ergebnis | Implementierung → Coordinator | `outcome` (`done`, `not_applicable`, `needs_approval`), `output`, `proposed_actions[]`, `confidence`, `reasons`, `implementation` (Art und Version) |
| Fehler | Implementierung → Coordinator | Kein Feld, sondern Exception: **fachlich** (`non_retryable`, z. B. ungültige Eingabe) oder **technisch** (Wiederholung über die Retry Policy der Engine) |
| ProposedAction | Implementierung → Policy | `SetKeyword`, `MoveMail`, `CreateDraft`, `CreateEvent`, `CreateTodo`, `SendRsvp`, `StoreDocument` |
| ApprovalRequest / ApprovalDecision | Coordinator ↔ HITL | Aktion, Zusammenfassung, Vorschau, Ablaufzeit / `approve`, `reject`, `edit`, wer, wann |
| Ports | Worker → Integration | `MailPort`, `CalendarPort`, `ContactsPort`, `DocumentStore` (MCP oder Bibliothek, austauschbar) |

### Domänen-Schemas

| Schema | Use Case | Felder |
|---|---|---|
| `Classification` | 1.1, 1.2 | `category`, `priority`, `is_vip`, `reasons` |
| `FilingDecision` | 1.3 | `target_folder`, `rule_id` oder `llm` |
| `DraftReply` | 3.1, 3.3 | `in_reply_to`, `subject`, `body`, `tone` |
| `FollowUpWatch` | 3.3 | `sent_message_id`, `expect_reply_until` |
| `InvitationAssessment` | 4.1 | `event_uid`, `conflicts[]`, `suggested_partstat` |
| `DateCandidate` / `Deadline` | 4.2, 4.4 | `start`, `end` oder `due`, `source_quote`, `confidence` |
| `Invoice` | 5.1 | `vendor`, `invoice_no`, `amount`, `currency`, `due_date`, `document_ref` |
| `Order` | 5.2 | `shop`, `order_no`, `carrier`, `tracking_no`, `status`, `return_deadline` |

### 3.2 Abbildung auf die Engine

Diese Felder definieren wir **nicht** selbst, die Engine liefert sie:

| Feld | Temporal | Conductor OSS | Hatchet |
|---|---|---|---|
| Task-ID | Activity-ID | Task-ID | Task-Run-ID |
| Korrelation | Workflow-ID (z. B. `mail-<message_id>`) | Workflow-ID / `correlationId` | Workflow-Run-ID / Metadaten |
| Deadline | `start_to_close` / `schedule_to_close` | `responseTimeoutSeconds` / `timeoutSeconds` | `execution_timeout` |
| Wiederholungen | Retry Policy, `attempt` | `retryCount`, `retryLogic` | `retries`, Backoff |
| Status erfolgreich/fehlgeschlagen | Ergebnis oder `ApplicationError` | `COMPLETED` / `FAILED` / `FAILED_WITH_TERMINAL_ERROR` | Ergebnis oder Exception |
| Technischer Verlauf | Event History | Workflow-Ausführung | Run-Verlauf |

Begriffe pro Engine:

| Konzept | Temporal | Conductor OSS | Hatchet |
|---|---|---|---|
| Coordinator | Workflow (Code) | Workflow-Definition (JSON) | Workflow / Durable Task |
| Fähigkeit | Activity + Task Queue | Task-Typ | Task + Worker-Label |
| Freigabe (HITL) | Signal / Update | `HUMAN`-Task | Durable Event |
| Warten über Tage | Timer (`workflow.sleep`) | `WAIT`-Task | Durable Sleep |

**Audit aufgeteilt:** Was technisch wann lief, steht im Verlauf der Engine. Fachliches (Freigabe-Entscheidungen, LLM-Ein- und Ausgaben, Beispiele für Testfälle) kommt ins eigene Audit-Log in Postgres.

### Entscheidungen zu den Verträgen

- **JSON Schema:** dient gleichzeitig als Vertrag, als Vorgabe für strukturierte LLM-Ausgaben und zur Prüfung von Skript-Ausgaben.
- **Versionierung:** Semver. Die Hauptversion steht im Queue-Namen (`mail-io.v1`).
- **Nur Referenzen weitergeben (Claim Check):** Mail-Inhalte und Anhänge liegen im Objektspeicher, im Workflow stehen nur Referenzen.
- **Datenschutz:** Payloads Ende-zu-Ende verschlüsseln, wenn der Coordinator in der Cloud läuft. Der Schlüssel bleibt lokal.
- **Idempotenz:** Jede Aktion mit Seiteneffekt hat einen `idempotency_key`. Er wird aus Workflow-ID + Activity-ID abgeleitet, nicht frei vergeben. Die Engines führen Activities nur „mindestens einmal“ aus, nicht genau einmal. IMAP- und SMTP-Aufrufe müssen deshalb selbst gegen doppelte Ausführung abgesichert sein.

## 4. Austauschbare Implementierungen: Agent, Skript, Service, Regel

Eine **Fähigkeit** (z. B. `mail.file`, `invoice.extract`) ist ein Vertrag. Wie sie erfüllt wird, ist eine austauschbare **Implementierung**. Der Coordinator kennt nur die Fähigkeit und die Task Queue, nie die Art der Implementierung. Eine LLM-Lösung lässt sich also später durch ein Shell-Skript oder einen eigenen Microservice ersetzen, ohne Coordinator oder Workflows anzufassen.

### Arten von Implementierungen

| Art | Wann sinnvoll | Ausführung |
|---|---|---|
| `rule` | Feste Zuordnungen (Absender → Ordner, VIP-Liste) | Deklarative YAML-Regeln, ausgewertet im Worker; teilweise als Sieve auf den Server verlagerbar |
| `script` | Einfache, deterministische Schritte (Parsen, Regex, Abgleich) | `exec-script`-Worker ruft das Skript nach dem Skript-Vertrag auf |
| `service` | Deterministische Logik mit eigenem Zustand oder höherem Durchsatz | Eigener Microservice. Er fragt die Engine selbst als Worker ab (bevorzugt) oder wird über einen HTTP-Adapter aufgerufen |
| `llm-agent` | Unscharfe Aufgaben (Sprache verstehen, Texte schreiben) | `agent-runtime` mit Agent-Definition |
| `cascade` | Deterministisch zuerst, LLM als Rückfall | Kette von Implementierungen. Liefert eine Stufe `not_applicable` oder liegt ihr `confidence` unter einem Schwellwert, ist die nächste Stufe dran |

### Beispiel-Manifest

```yaml
capability: mail.file            # 1.3 Automatisch ablegen
version: 1
implementation:
  kind: cascade
  steps:
    - kind: rule
      ref: rules/filing.yaml
    - kind: script
      ref: scripts/filing-by-list-id
    - kind: llm-agent
      ref: agents/filing
      minConfidence: 0.8
taskQueue: mail-file.v1
```

### Skript-Vertrag (`exec-script`)

Das Skript kennt die Workflow-Engine nicht. Deshalb bekommt es eine **vollständige, eigene Hülle**. Der `exec-script`-Worker übersetzt zwischen Activity und Skript.

- **Eingabe:** Hülle als JSON über `stdin`: Task-Eingabe aus 3.1 plus die Felder der Engine aus 3.2 (`task_id`, `correlation_id`, `deadline`, `attempt`), die der Worker vor dem Aufruf ausfüllt. Werte werden **nie** in die Kommandozeile eingesetzt (Schutz vor Shell-Injection).
- **Ausgabe:** Ergebnis aus 3.1 als JSON über `stdout`. Es wird gegen das Schema der Fähigkeit geprüft. Logs gehen an `stderr`.
- **Exit-Codes und ihre Übersetzung durch den Worker:**

  | Exit-Code | Bedeutung | Wird zu |
  |---|---|---|
  | `0` | erfolgreich | Ergebnis aus `stdout` (`outcome: done` oder `needs_approval`) |
  | `10` | nicht zuständig | `outcome: not_applicable` |
  | `20` | fachlicher Fehler | Exception ohne Wiederholung (`non_retryable`) |
  | sonstige | technischer Fehler | Exception mit Wiederholung (Retry Policy) |
- **Laufzeit:** Timeout und Ressourcenlimits pro Skript, eigenes Container-Image, keine Secrets außer den im Manifest genannten, kein Netzwerk außer bei ausdrücklicher Freigabe.
- **Seiteneffekte:** Skripte liefern wie Agents nur `proposed_actions`. Ausgeführt wird ausschließlich über die Ausführungs-Worker und die Policy-Prüfung.

### Weg von LLM zu deterministisch

1. **Prototyp mit LLM:** Eine Fähigkeit startet als `llm-agent`, um schnell zu einer Lösung zu kommen.
2. **Beispiele sammeln:** Das Audit-Log speichert Eingabe-Referenzen, Ausgaben und Freigabe-Entscheidungen. Daraus entstehen Testfälle unter `conformance/<capability>/`.
3. **Deterministische Implementierung schreiben:** als Regel, Skript oder Service.
4. **Schattenbetrieb:** Die neue Implementierung läuft parallel mit. Ihre Ergebnisse werden verglichen, aber nicht verwendet.
5. **Umschalten:** Die Registry wird geändert, z. B. auf `cascade` mit LLM als Rückfall oder ganz ohne LLM.

Jede Implementierung muss dieselben Testfälle unter `conformance/` bestehen. So bleibt der Vertrag stabil, egal wer ihn erfüllt.

### Einschätzung pro Use Case

| # | Use Case | Deterministisch lösbar | LLM nötig für |
|---|---|---|---|
| 1.1 | Posteingang sortieren | Header-Regeln (`List-Id`, `List-Unsubscribe`, Spam-Header) | Inhaltliche Einordnung (Handeln, Antworten, Lesen) |
| 1.2 | Priorität erkennen | VIP-Abgleich mit CardDAV, Schlüsselwörter für Fristen | Dringlichkeit aus dem Kontext |
| 1.3 | Automatisch ablegen | Absender- und Domain-Regeln, `List-Id` | Unbekannte Absender |
| 3.1 | Antwortentwürfe | Ablegen in *Entwürfe* | Text schreiben |
| 3.3 | Erinnern ohne Antwort | **Vollständig:** Gesendet mit Posteingang über `In-Reply-To` und `References` abgleichen, Timer | Optional: erkennen, ob eine Frage gestellt wurde; Nachfass-Text |
| 4.1 | Einladungen bearbeiten | **Weitgehend:** ICS parsen, Konflikte prüfen, `PARTSTAT` setzen, iMIP-REPLY senden | Optional: Begründung oder Zusammenfassung |
| 4.2 | Termine im Text erkennen | Einfache Datumsangaben mit Parser-Bibliotheken | Kontext, relative oder mehrdeutige Angaben |
| 4.4 | Fristen übernehmen | Termin oder VTODO anlegen | Frist im Fließtext erkennen |
| 5.1 | Rechnungen und Belege | **ZUGFeRD/XRechnung** (eingebettetes XML), Vorlagen pro Absender | Unbekannte Rechnungsformate |
| 5.2 | Bestellungen und Lieferungen | **schema.org-JSON-LD** in Mails (`Order`, `ParcelDelivery`), Regex für Sendungsnummern | Unbekannte Shops |

Die Ausführungs-Worker (`mail-imap`, `calendar-caldav`) sind grundsätzlich deterministisch und kommen ohne LLM aus.

## 5. Benötigte Infrastruktur

| Ebene | Komponente | Wo |
|---|---|---|
| Steuerung | Workflow-Engine (z. B. Temporal-Server + Postgres + UI) | Lokal, später Cloud |
| Trigger | IMAP-IDLE-Listener, Scheduler der Engine | Lokal |
| Worker | mail-imap, calendar-caldav, exec-script, documents, hitl, browser | Minikube lokal, nur ausgehende Verbindungen (mTLS) |
| Eigene Services | Deterministische Microservices als Implementierungen | Minikube oder Cloud |
| Agents | agent-runtime + LLM-Gateway (LiteLLM), optional Ollama | Lokal oder Cloud |
| Integrationen | MCP-Server (CalDAV, IMAP) | Sidecar oder Service |
| Speicher | MinIO bzw. S3 (Mail-Inhalte, Belege), Postgres (Audit-Log, Testfälle) | Lokal |
| Secrets | 1Password Connect + External Secrets Operator, alternativ SOPS | Lokal |
| Netzwerk | mTLS, optional Tailscale/WireGuard, keine eingehenden Ports zu Hause | – |
| Freigabe-Kanal | Web-UI und/oder ntfy, Matrix, Telegram | Lokal oder Cloud |
| Beobachtbarkeit | OpenTelemetry, Prometheus/Grafana, Langfuse für LLM-Traces | Lokal |
| CI/CD | GitHub Actions, GHCR, Helm, kind, GreenMail oder Dovecot + Radicale als Test-Server, Konformitätstests pro Fähigkeit | GitHub |

### Ausbaustufen

1. **Stufe 0:** docker-compose mit Dev-Server der Engine, allen Workern und Test-Servern für Mail und Kalender.
2. **Stufe 1:** Minikube, Helm, External Secrets.
3. **Stufe 2:** Steuerung und Coordinator in der Cloud, lokale Worker für Mail, HITL und Browser, verschlüsselte Payloads.

## 6. Laufzeit-UI und Freigaben

### Anforderungen

- **Status pro Mail:** Zur Laufzeit zeigt eine UI mit wenig Aufwand den Zustand jedes Workflows für jede Mail.
- **Ein- und Ausgaben der Worker:** Zwischenergebnisse und Vorschläge sind sichtbar, z. B. „Einladung annehmen oder ablehnen“.
- **Entscheiden ohne Drittanbieter:** Freigaben lassen sich ohne externe Dienste (Slack, Telegram usw.) treffen.

### Vergleich

| Anforderung | Temporal | n8n | Conductor OSS |
|---|---|---|---|
| Status jedes Workflows pro Mail in einer Liste | ✅ Web UI ist dabei, filterbar über eigene Search Attributes | ✅ Executions-Liste, filterbar über Custom Data | ✅ UI mit Suche, z. B. nach `correlationId` |
| Lesbarer Status statt reinem JSON | ✅ Summary, Details, Current Details (Markdown), Summary pro Activity | ✅ Ein- und Ausgabe jedes Knotens grafisch | ⚠️ Diagramm mit Task-Status, Ein- und Ausgabe als JSON |
| Ein- und Ausgaben der Worker ansehen | ✅ Event History (Input/Result jeder Activity) | ✅ sehr komfortabel | ✅ JSON pro Task |
| Entscheidung direkt in der UI treffen | ⚠️ Ja, über den Signal- oder Update-Dialog, aber nur als JSON | ✅ Formular, das n8n selbst ausliefert | ❌ In der Doku nur über API, CLI oder Event Handler |
| Ohne Drittanbieter | ✅ | ✅ | ✅ (Anzeige), ❌ (Entscheidung ohne eigenes Tool) |
| Lizenz | MIT | SUL, für uns als Kern ausgeschlossen | Apache-2.0 |

### Temporal

**Status pro Mail anzeigen**, alles direkt in der mitgelieferten Web UI:

- **Liste aller Mails:** Workflow-ID `mail-<message_id>`. Beim Start setzt man `static_summary` (eine Zeile, max. 200 Bytes, z. B. „Einladung von X: Projekt-Sync“). Sie erscheint in der Workflow-Liste.
- **Filtern nach Status:** Eigene Search Attributes, z. B. `MailStage` (Keyword), `Category`, `NeedsApproval` (Bool). Gefiltert wird dann z. B. mit `NeedsApproval = true`. Saved Views speichern solche Filter, allerdings nur lokal im Browser.
  - Das braucht Advanced Visibility. Die gibt es mit PostgreSQL 12+ oder SQLite ab Server 1.20.
  - Search Attributes werden **nicht verschlüsselt**. Deshalb keine Betreffzeilen oder Adressen hineinschreiben.
- **Fortschritt in Textform:** `workflow.set_current_details(...)` lässt sich während des Laufs jederzeit ändern (Markdown, ohne Bilder, HTML oder Skripte), z. B. „Status: wartet auf Freigabe – Vorschlag: Einladung ablehnen, Konflikt mit ‚Zahnarzt 14:00‘ – Konfidenz 0,92“.
- **Einzelne Schritte:** Jede Activity und jeder Timer kann einen `summary` bekommen, z. B. „ICS parsen“ oder „CalDAV-Konflikte prüfen“. Der Tab *User Metadata* zeigt diese Einträge als lesbares Protokoll.
- **Ein- und Ausgaben der Worker:** Die Event History zeigt Input und Result jeder Activity (Ansichten Timeline, Compact, JSON). Bei verschlüsselten Payloads braucht die UI einen **Codec Server**. Den betreiben wir selbst lokal, er ist kein Drittanbieter.

**Entscheidungen treffen:**

- Die Web UI kann selbst **Signals und Updates senden** und **Queries ausführen**. Das Datenfeld nimmt genau **einen JSON-Wert** an. Beispiel:
  - Query `pending_approvals` zeigt die offenen `ProposedAction`s.
  - Update `decide` mit `{"action_id": "a1", "decision": "decline"}` liefert sofort eine Antwort oder einen Validierungsfehler zurück. Deshalb ist ein Update hier besser als ein Signal.
- **Grenzen:**
  - Es gibt keine Formulare oder Buttons. Man tippt JSON, und Tippfehler fängt nur der Validator im Update ab.
  - Wer die UI nutzt, kann auch Terminate, Reset und Cancel auslösen. `TEMPORAL_DISABLE_WRITE_ACTIONS` schaltet *alle* Schreibaktionen ab, also auch Signals und Updates. Einzelne Schalter wie `TEMPORAL_WORKFLOW_TERMINATE_DISABLED` lassen Signal und Update erlaubt.
  - Taugt für Entwickler und Stufe 0, nicht als Freigabe-Oberfläche für den Alltag.
- **Nächster Schritt:** Ein kleiner eigener `workers/hitl` (Web-Seite mit Buttons). Er nutzt die Temporal-Client-API: `list_workflows("NeedsApproval = true")`, Query und Update.

### n8n (zum Vergleich, Lizenz bleibt ein Ausschlussgrund)

- **Status:** Jede Mail ist eine Execution. Die Liste zeigt den Status, und die Detailansicht zeigt Ein- und Ausgabe **jedes Knotens grafisch**.
- **Filtern:** Mit Custom Execution Data (`$execution.customData.set(...)`). Begrenzt auf 10 Einträge, nur Strings, Werte bis 255 Zeichen. Self-hosted nur in **Registered Community** (kostenlose Registrierung) oder Enterprise.
- **Entscheidung:** Der Wait-Knoten kann **„On Form Submitted“**. n8n liefert dann selbst ein Formular aus. Alternativ geht „On Webhook Call“. Während des Wartens liegt der Zustand in der Datenbank. Dazu kommt Human Review für Tools von AI Agents (Slack, Telegram oder n8n Chat).
- **Nachteil:** Sustainable Use License, dazu Zustand und Logik in der n8n-eigenen Welt statt in unseren Verträgen.

### Conductor OSS

- **Status:** Die UI kann Ausführungen suchen (laut Doku nach `correlationId`, Status, Freitext). Sie zeigt den Workflow als Diagramm mit Task-Status und Ein- und Ausgabe jedes Tasks als JSON. Ein Feld für lesbaren Fortschrittstext fehlt, man müsste es über Task-Ausgaben nachbilden.
- **Entscheidung:** Ein `HUMAN`-Task bleibt `IN_PROGRESS`, bis ihn die **Task Update API** (`POST api/tasks`), die CLI (`conductor task update-execution …`) oder ein Event Handler abschließt. Formulare oder eine Aufgabenliste für Menschen beschreibt die OSS-Doku nicht.
- **Folge:** Für Freigaben ist von Anfang an eine eigene kleine UI oder ein CLI-Aufruf nötig.

### Empfehlung

1. **Stufe 0:** Nur die Temporal Web UI.
   - Workflow-ID pro Mail, `static_summary`, Current Details als lesbarer Status, Activity-Summaries.
   - 2–3 Search Attributes ohne personenbezogene Daten.
   - Freigabe über den Update-Dialog, Terminate und Reset in der UI abgeschaltet.
2. **Stufe 1:** Kleine eigene Freigabe-Seite (`workers/hitl`) mit Buttons Annehmen und Ablehnen, die per Temporal Client Query und Update aufruft. Die Temporal UI bleibt die Ansicht zum Debuggen.

**Noch zu prüfen:**
- Ob die UI Summary und Details über den Codec Server entschlüsselt.
- Mit welchen Flags der Dev-Server Search Attributes anlegt.
- Ob die Conductor-OSS-UI Tasks manuell abschließen kann.

**Quellen:** [Temporal Web UI](https://docs.temporal.io/web-ui), [Enriching the UI (Python)](https://docs.temporal.io/develop/python/platform/enriching-ui), [Search Attributes](https://docs.temporal.io/search-attribute), [List Filter](https://docs.temporal.io/list-filter), [Web-UI-Umgebungsvariablen](https://docs.temporal.io/references/web-ui-environment-variables), [HITL-Tutorial](https://learn.temporal.io/tutorials/ai/building-durable-ai-applications/human-in-the-loop/), [n8n Wait](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.wait), [n8n Custom Executions Data](https://docs.n8n.io/workflows/executions/custom-executions-data/), [Conductor Human Task](https://docs.conductor-oss.org/documentation/configuration/workflowdef/systemtasks/human-task.html)

## Offene Entscheidungen (ADR-Kandidaten)

1. Workflow-Engine: Temporal, Conductor OSS oder Hatchet (Spike mit 4.1)
2. Hauptsprache: Python oder TypeScript
3. MCP-Server oder direkte Bibliotheken für IMAP und CalDAV
4. Fachliche Verträge an A2A anlehnen oder eigene Typen. Eine eigene vollständige Hülle wird nur noch für Skripte und externe Services ohne Engine-SDK gebraucht
5. Format für Regeln: eigenes YAML oder Sieve, wo möglich
6. Freigabe-Kanal: zuerst Temporal Web UI, danach eigene Freigabe-Seite (Abschnitt 6) oder zusätzlich ntfy, Matrix bzw. Telegram
7. Projektlizenz (MIT oder Apache-2.0)
