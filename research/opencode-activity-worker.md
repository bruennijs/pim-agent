# OpenCode als LLM-Laufzeit in einem Python-Activity-Worker

Frage: Wie lässt sich mit wenig Framework-Aufwand ein Temporal-Activity-Worker in Python bauen, der OpenCode mit dem JSON-Payload eines Activity Tasks aufruft?

Status: Recherche, nicht verbindlich. Die Wahl der Agent-Laufzeit (OpenCode oder pydantic-ai) ist in `docs/architecture/architecture.md` Abschnitt 8 noch offen und wird vom Maintainer entschieden.

## Empfehlung in Kürze

- **Temporal Python SDK** und **Pydantic v2** (im Projekt ohnehin festgelegt).
- OpenCode als **Subprozess** über `opencode run`, gesteuert mit `asyncio` aus der Standardbibliothek. Kein zusätzliches Agent-Framework nötig.
- Ergebnis gegen einen Pydantic-Vertrag validieren.

## Ablauf in der Activity

1. Die Activity erhält einen Pydantic-Input mit dem JSON-Payload.
2. Der Payload wird in eine temporäre Datei geschrieben und mit `--file` angehängt. So erscheint der Mail-Inhalt nicht in der Prozessliste und nicht in Logs.
3. Aufruf: `opencode run --standalone --agent <name> --format json --file payload.json "<Anweisung>"`.
4. Solange der Prozess läuft, sendet die Activity Heartbeats. Bei Cancel oder Timeout wird der Prozess beendet.
5. Der Antworttext wird aus den JSON-Events gelesen und gegen den Ergebnis-Vertrag geprüft:
   - ungültiger Input: nicht-retrybarer Fehler (`ApplicationError(non_retryable=True)`),
   - ungültige Ausgabe: retrybarer Fehler (höchstens 2 Wiederholungen), danach `needs_approval` im Workflow.

## Relevante OpenCode-Optionen (V2)

| Option | Zweck |
|---|---|
| `--standalone` | eigener privater Server pro Aufruf, isoliert (gedacht für CI) |
| `--agent <name>` | Agent-Definition aus `opencode.json` bzw. `.opencode/` |
| `--model provider/model` | Modell überschreiben |
| `--format json` | Events als zeilenweises JSON (NDJSON) |
| `--file <path>` | Datei an die Nachricht anhängen |
| `--auto` | Berechtigungen automatisch freigeben – **hier nicht verwenden** |

## Paketstruktur

```
workers/opencode/
  pyproject.toml            # temporalio, pydantic
  src/pim_worker_opencode/
    ports.py                # AgentRunner-Protocol (für Fakes in Tests)
    runner_cli.py           # Subprozess-Implementierung
    activities.py
    main.py
  tests/
```

## Code-Skizze

### ports.py

```python
from typing import Protocol

class AgentRunner(Protocol):
    async def run(self, agent: str, instruction: str, payload_json: str) -> str:
        """Returns the final assistant text."""
```

### runner_cli.py

```python
import asyncio, json, os, tempfile
from temporalio import activity

class OpencodeCliRunner:
    def __init__(self, binary: str = "opencode", heartbeat_s: float = 10):
        self._bin, self._hb = binary, heartbeat_s

    async def run(self, agent: str, instruction: str, payload_json: str) -> str:
        with tempfile.TemporaryDirectory() as tmp:
            path = os.path.join(tmp, "payload.json")
            with open(path, "w") as f:
                f.write(payload_json)
            proc = await asyncio.create_subprocess_exec(
                self._bin, "run", "--standalone", "--agent", agent,
                "--format", "json", "--file", path, instruction,
                stdout=asyncio.subprocess.PIPE, stderr=asyncio.subprocess.PIPE,
            )
            comm = asyncio.ensure_future(proc.communicate())
            try:
                while not comm.done():
                    activity.heartbeat()
                    await asyncio.wait({comm}, timeout=self._hb)
            except asyncio.CancelledError:
                proc.kill()
                raise
            out, _err = comm.result()
            if proc.returncode != 0:
                raise RuntimeError(f"opencode exited {proc.returncode}")  # retryable; stderr not logged
            return _final_text(out.decode())

def _final_text(ndjson: str) -> str:
    # Collect the assistant text parts from the event stream.
    # Field names are not verified: check once with `opencode run --format json`.
    texts = []
    for line in ndjson.splitlines():
        ev = json.loads(line)
        if ev.get("type") == "text":
            texts.append(ev.get("text", ""))
    return "".join(texts)
```

### activities.py

```python
from pydantic import BaseModel, ValidationError
from temporalio import activity
from temporalio.exceptions import ApplicationError
from .ports import AgentRunner

class AgentTaskInput(BaseModel):      # later in contracts/
    agent: str
    payload: dict

class AgentTaskResult(BaseModel):     # confidence, reasons, proposed_actions
    outcome: str
    confidence: float
    reasons: list[str]
    proposed_actions: list[dict]

INSTRUCTION = ("Process the attached payload.json. Reply ONLY with JSON matching: "
               + str(AgentTaskResult.model_json_schema()))

class OpencodeActivities:
    def __init__(self, runner: AgentRunner):
        self._runner = runner

    @activity.defn(name="agent.run")
    async def run_agent(self, task: AgentTaskInput) -> AgentTaskResult:
        if not task.agent:
            raise ApplicationError("missing agent", non_retryable=True)
        text = await self._runner.run(task.agent, INSTRUCTION, task.model_dump_json())
        try:
            return AgentTaskResult.model_validate_json(text)
        except ValidationError:
            raise ApplicationError("invalid agent output", type="InvalidAgentOutput")
```

### main.py

```python
import asyncio
from temporalio.client import Client
from temporalio.contrib.pydantic import pydantic_data_converter
from temporalio.worker import Worker
from .activities import OpencodeActivities
from .runner_cli import OpencodeCliRunner

async def main():
    client = await Client.connect("temporal:7233", data_converter=pydantic_data_converter)
    acts = OpencodeActivities(OpencodeCliRunner())
    await Worker(client, task_queue="agent-opencode.v1",
                 activities=[acts.run_agent], max_concurrent_activities=2).run()

if __name__ == "__main__":
    asyncio.run(main())
```

### Aufruf aus dem Workflow

```python
await workflow.execute_activity(
    "agent.run", AgentTaskInput(agent="mail-classify", payload=...),
    task_queue="agent-opencode.v1",
    start_to_close_timeout=timedelta(minutes=5),
    heartbeat_timeout=timedelta(seconds=30),
    retry_policy=RetryPolicy(maximum_attempts=3),
)
```

## Konfiguration auf der OpenCode-Seite

- Pro Agent eine Definition in `opencode.json` im Worker-Image oder Arbeitsverzeichnis. Der Prompt kommt aus `agents/<name>/prompt.md`.
- **Alle Tools verbieten** (Datei bearbeiten, Bash, Webfetch usw.). Der Agent soll nur antworten und nie selbst handeln.
- Kein `--auto`.
- Modell und API-Key kommen aus der Umgebung (1Password), nie aus dem Repository.
- `--standalone` isoliert jeden Aufruf, kostet aber Startzeit.

## Variante bei hoher Last: `opencode serve` als Sidecar

Den Server einmal starten (`opencode serve --port 4096`) und aus Python per `httpx` ansprechen:

| Schritt | Endpunkt |
|---|---|
| Session anlegen | `POST /api/session` |
| Nachricht senden | `POST /api/session/{id}/prompt` |
| Auf Ende warten | `POST /api/experimental/session/{id}/wait` |
| Nachrichten lesen | `GET /api/session/{id}/message` |
| Abbrechen | `POST /api/session/{id}/interrupt` |
| Aufräumen | `DELETE /api/session/{id}` |

Vorteil: kein Prozessstart pro Task. Nachteile: viele Endpunkte sind noch **experimentell**, und es gibt kein offizielles Python-SDK (nur `@opencode/client` für TypeScript). Ein Python-Client müsste aus `openapi.json` generiert werden.

## Alternative: pydantic-ai

Für reine Klassifikations- und Extraktionsaufgaben ist pydantic-ai in Python einfacher:

- `Agent(model, output_type=AgentTaskResult)` liefert direkt validierte Pydantic-Objekte.
- Kein Subprozess und kein Parsen von Events.
- Test-Modelle sind eingebaut (`TestModel`, `FunctionModel`), gut für Testfälle ohne Netzwerk in CI.

OpenCode lohnt sich vor allem, wenn der Agent Tools, MCP-Server oder Skills nutzen soll.

## Offene Punkte

1. Entscheidung zur Agent-Laufzeit durch den Maintainer (Architektur Abschnitt 8).
2. Genaues Event-Format von `opencode run --format json` einmal prüfen und `_final_text` anpassen.
3. Worker mit dem Skill `new-worker` anlegen, den Agenten mit dem Skill `add-llm-agent`.
