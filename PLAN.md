# Project Roadmap & Implementation Plan

---

# Feature 1: Export Tasks to Markdown (Status: Completed ✅)

## Goal
Add the capability to export current to-do items from the Textual TUI into a structured Markdown file, featuring header metadata (export timestamp, completion ratio) and timestamped default filenames.

## Implemented Specifications
1. **Default Output Filename**: `tasks_YYYY-MM-DD.md` (e.g. `tasks_2026-08-19.md`).
2. **Custom Filename Support**: `export my_tasks.md` or `exp output.txt`.
3. **Metadata Header**:
   - Export timestamp
   - Total task count and completion percentage
   - Pending vs Completed counts
4. **Task Checklist**: GitHub-flavored Markdown checkboxes (`- [x]` / `- [ ]`).

---

# Feature 2: In-App Task Editing Functionality (Status: Completed ✅)

## Problem Statement
Currently, if a user makes a typo or wishes to update a task's title, they must delete the task and re-create it from scratch, which disrupts task numbering and requires re-entering all text.

---

## Proposed Methodology & User Experience

We propose a **hybrid editing approach** that supports both fast single-line replacement and convenient interactive typo-fixing:

### 1. Direct Edit Syntax
- **Command:** `edit <task_number> <new_title>` (aliases: `edit`, `e`, `mod`, `rename`)
- **Example:** `edit 3 Send Thank You email to FirstBank`
- **Behavior:** Immediately updates task #3 with the new title, preserving its current completion status (`done: true/false`), saves to `tasks.json`, and displays feedback.

### 2. Interactive Pre-population (Typo-Fixing Helper)
- **Command:** `edit <task_number>` (without providing a new title)
- **Example:** `edit 3`
- **Behavior:** Pre-fills the `TextInput` box with `edit 3 <current_task_title>`, allowing the user to use arrow keys and backspace to fix typos directly in the input box, then press **Enter** to apply.

---

## Technical Design & Code Changes

### 1. Helper Method in [`SimpleForm`](file:///home/crenaz/projects/ONLINE/GITHUB/terminal-TODO-app/simpleTUI.py#L12)
Add an edit helper method `_edit_task(self, index: int, new_title: str) -> tuple[bool, str]`:
```python
def _edit_task(self, index: int, new_title: str) -> tuple[bool, str]:
    """Update title of task at index, preserving completion status."""
    if not (0 <= index < len(self.tasks)):
        return False, f"No task with number {index + 1}."
    clean_title = new_title.strip()
    if not clean_title:
        return False, "Cannot set task title to empty."
    
    old_title = self.tasks[index]["title"]
    self.tasks[index]["title"] = clean_title
    self._save_tasks()
    return True, f"Edited task {index + 1}: {clean_title!r}"
```

### 2. Command Parsing in [`action_submit`](file:///home/crenaz/projects/ONLINE/GITHUB/terminal-TODO-app/simpleTUI.py#L146)
Add an `edit` / `e` / `mod` / `rename` branch:
```python
elif command in ("edit", "e", "mod", "rename"):
    if not argument:
        self.status_message = "Usage: edit <task_number> [new_text]"
    else:
        arg_parts = argument.split(maxsplit=1)
        if not arg_parts[0].isdigit():
            self.status_message = "Usage: edit <task_number> [new_text]"
        else:
            task_idx = int(arg_parts[0]) - 1
            if not (0 <= task_idx < len(self.tasks)):
                self.status_message = f"No task with number {arg_parts[0]}."
            elif len(arg_parts) == 1:
                # Interactive mode: pre-fill the input box with current title
                current_title = self.tasks[task_idx]["title"]
                self.text.value = f"edit {arg_parts[0]} {current_title}"
                self.status_message = f"Editing task {arg_parts[0]}. Update text above and press Enter."
            else:
                # Direct mode: update immediately
                new_title = arg_parts[1].strip()
                success, msg = self._edit_task(task_idx, new_title)
                self.status_message = msg
```

### 3. UI Status & Placeholder Updates
- Update placeholder:
  `placeholder="add <task>, done <n>, edit <n> [text], del <n>, export [file]"`
- Update initial status message:
  `"Type 'add <task>', 'done <n>', 'edit <n> [text]', 'del <n>', or 'export [file]'."`

### 4. Documentation Updates
- Update [`README.md`](file:///home/crenaz/projects/ONLINE/GITHUB/terminal-TODO-app/README.md) Command Reference table and features list.

---

## Verification & Test Plan

1. **Direct Edit**: Run `edit 1 New Task Title` &rarr; verify task #1 title changes and `tasks.json` updates.
2. **Interactive Edit**: Run `edit 1` &rarr; verify input box gets populated with `edit 1 <Existing Title>`, edit string and press Enter, verify update.
3. **Completion Preservation**: Verify completed tasks (`[x]`) remain completed after their title is edited.
4. **Input Validation & Error Handling**: Test non-numeric indices (`edit abc`), out of range numbers (`edit 999`), and empty titles.

---

# Feature 3: Schema Rework and Save Safety (Status: Planned)

## Problem Statement

The store cannot hold anything beyond a title and a boolean, and it destroys attempts to add more **without telling you**. Three defects, in order of severity.

### 3.1 The loader whitelists fields, so any new field is deleted on next save

`_load_tasks()` does not load tasks. It rebuilds them:

```python
cleaned.append(
    {"title": str(item["title"]), "done": bool(item["done"])}
)
```

`_save_tasks()` then writes `self.tasks` back over the file. So this sequence loses data silently:

1. Hand-edit `tasks.json` to add `"due": "2026-09-17"` to a task.
2. Start the app. The loader drops `due` while building `cleaned`.
3. Add any task, or mark one done. `_save_tasks()` fires.
4. `due` is now gone from disk. No error, no warning.

Every future field (`due`, `project`, `notes`, `priority`) hits this. It must be fixed before any of them are added, not alongside.

### 3.2 A failed load silently becomes an empty list, and then overwrites the file

```python
except Exception:
    # Ignore corrupt files; start with an empty list.
    self.tasks = []
```

If `tasks.json` is corrupt, truncated, or momentarily unreadable, the app opens showing zero tasks. That is survivable on its own. What is not survivable is that **the very next command calls `_save_tasks()` and writes `[]` over the file**, converting a recoverable corrupt file into a confirmed empty one.

`_save_tasks()` has the same bare `except Exception: pass`, so a disk error, a permissions problem, or a full volume also fails invisibly. The user keeps working, believing the data is saved.

### 3.3 The storage path is relative to the current working directory

```python
self.storage_path = Path("tasks.json")
```

Launching from `~` instead of the project directory silently creates a second, empty `tasks.json` in `~`. Two divergent task lists, no indication which one is loaded.

---

## Proposed Methodology

### Versioned envelope, with migration

Move from a bare array to an envelope carrying a schema version:

```jsonc
{
  "version": 2,
  "tasks": [
    {
      "id": "b4f1c2",
      "title": "check porkbun domain status",
      "done": false,
      "created_at": "2026-07-15T15:23:52-04:00",
      "completed_at": null,
      "project": "proyecto-coqui",
      "due": "2026-09-17",
      "notes": ""
    }
  ]
}
```

A bare top-level array is treated as **version 1** and migrated on read. Version 1 files stay readable forever, so no data is stranded.

### Preserve unknown keys instead of whitelisting

The whitelist is the root cause of 3.1. Invert it: validate the fields that must exist, coerce the ones with known types, and **carry everything else through untouched**. A future version of the app, or a hand edit, can then add fields without this version eating them.

### Guard the save path

Two rules:

1. **If the load failed, refuse to save** until the user explicitly resolves it. This is the single most important change in the feature.
2. **Write atomically.** Write to a temporary file in the same directory, then `os.replace()` onto the target. `os.replace` is atomic on both POSIX and Windows, so a crash mid-write can never leave a half-written `tasks.json`.

---

## Technical Design & Code Changes

### 1. Module-level constants and schema helpers

```python
import os
import uuid
from datetime import datetime, timezone

SCHEMA_VERSION = 2

# Fields the app understands. Anything else on a task is preserved verbatim.
KNOWN_DEFAULTS = {
    "done": False,
    "created_at": None,
    "completed_at": None,
    "project": None,
    "due": None,
    "notes": "",
}


def _now_iso() -> str:
    """Timezone-aware ISO 8601 timestamp."""
    return datetime.now(timezone.utc).astimezone().isoformat(timespec="seconds")


def _normalise_task(item: dict) -> dict | None:
    """Coerce one raw dict into a valid task, preserving unknown keys.

    Returns None if the item cannot be salvaged (no usable title).
    """
    if not isinstance(item, dict):
        return None

    title = str(item.get("title", "")).strip()
    if not title:
        return None

    # Start from the original so unknown keys survive.
    task = dict(item)
    task["title"] = title
    task["done"] = bool(item.get("done", False))

    for key, default in KNOWN_DEFAULTS.items():
        task.setdefault(key, default)

    if not task.get("id"):
        task["id"] = uuid.uuid4().hex[:8]
    if not task.get("created_at"):
        task["created_at"] = _now_iso()

    return task


def _migrate(data) -> tuple[list[dict], int]:
    """Return (tasks, source_version). Raises ValueError on unrecognised shapes."""
    if isinstance(data, list):
        return data, 1                      # v1: bare array
    if isinstance(data, dict) and isinstance(data.get("tasks"), list):
        return data["tasks"], int(data.get("version", 1))
    raise ValueError("unrecognised tasks.json structure")
```

### 2. Rewrite `_load_tasks`

```python
def _load_tasks(self) -> None:
    """Load tasks from disk. On failure, block saving rather than lose data."""
    self.load_failed = False

    if not self.storage_path.exists():
        return

    try:
        raw = json.loads(self.storage_path.read_text(encoding="utf-8"))
        items, source_version = _migrate(raw)
    except Exception as exc:
        # Do NOT clear self.tasks and do NOT allow a save over the file.
        self.load_failed = True
        self.status_message = (
            f"LOAD FAILED ({exc}). Saving is disabled to protect {self.storage_path.name}. "
            "Fix or move the file, then restart."
        )
        return

    salvaged = [t for t in (_normalise_task(i) for i in items) if t]
    dropped = len(items) - len(salvaged)
    self.tasks = salvaged

    if source_version < SCHEMA_VERSION:
        backup = self.storage_path.with_suffix(f".v{source_version}.bak")
        if not backup.exists():
            backup.write_text(
                self.storage_path.read_text(encoding="utf-8"), encoding="utf-8"
            )
        self.status_message = (
            f"Migrated {len(salvaged)} tasks from v{source_version} "
            f"to v{SCHEMA_VERSION}. Backup: {backup.name}"
        )
    elif self.tasks:
        self.status_message = f"Loaded {len(self.tasks)} tasks."

    if dropped:
        self.status_message += f" {dropped} unreadable entries skipped."
```

### 3. Rewrite `_save_tasks`

```python
def _save_tasks(self) -> None:
    """Persist atomically. Never writes if the load failed."""
    if getattr(self, "load_failed", False):
        return

    payload = {"version": SCHEMA_VERSION, "tasks": self.tasks}
    tmp = self.storage_path.with_suffix(".tmp")

    try:
        tmp.write_text(
            json.dumps(payload, indent=2, ensure_ascii=False), encoding="utf-8"
        )
        os.replace(tmp, self.storage_path)      # atomic on POSIX and Windows
    except Exception as exc:
        self.status_message = f"SAVE FAILED: {exc}"   # surfaced, not swallowed
        try:
            tmp.unlink(missing_ok=True)
        except Exception:
            pass
```

Note the changed contract: `_save_tasks` now reports failure through `status_message` instead of passing silently. Every caller already refreshes the panel afterwards, so this surfaces with no further changes.

### 4. Fix the storage path

Resolve next to the script, with an environment override for anyone who wants the file elsewhere:

```python
DEFAULT_STORE = Path(__file__).resolve().parent / "tasks.json"
self.storage_path = Path(os.environ.get("TODO_STORE", DEFAULT_STORE))
```

Running `python simpleTUI.py` from any directory now finds the same list.

### 5. Set `completed_at` where `done` is toggled

In the `done` branch of `action_submit`:

```python
self.tasks[index]["done"] = True
self.tasks[index]["completed_at"] = _now_iso()
```

And clear it in the `undone` branch. This is the smallest possible use of the new schema and proves the round trip works.

### 6. Add `.tmp` and `.bak` to `.gitignore`

`tasks.json` is already ignored (`.gitignore:403`). Add `tasks.*.bak` and `tasks.tmp` so migration artifacts do not show up as untracked noise.

---

## Scope of Fields: What Ships Now, What Waits

An earlier draft of this plan deferred `due` and `project` out of the command grammar entirely, on the reasoning that fields should follow demonstrated need rather than anticipation. That reasoning is right in general and wrong here, because the need is already demonstrated. Both fields ship in this feature.

### Ship now: `due` and `project`

The evidence for these is in the store's own contents, not in speculation:

- **`due`.** The 2026-07-15 snapshot sat unreviewed for 35 days. In that time one of its items was completed in the real world and never ticked here, and another, a domain-status check, is an item whose entire risk *is* silent expiry. Meanwhile the projects those tasks belong to carry hard dates: agency follow-ups on 1 and 3 September, a client documentary release on 17 September, and a monthly invoice cycle. A store with no concept of a date cannot surface any of them, and cannot distinguish a task that can wait from one that cannot.
- **`project`.** The 17 tasks in that snapshot sorted cleanly into four projects with no ambiguity and no leftovers. That is not a guess about future structure; it is a description of what the data already is.

Proposed grammar, which follows the existing parser conventions:

```text
add <title>                  unchanged
due <n> <YYYY-MM-DD>         set a due date;  `due <n> clear` removes it
proj <n> <name>              set a project;   `proj <n> clear` removes it
```

Keep parsing strict and failures loud: reject anything `datetime.date.fromisoformat` will not accept, and say so in the status line rather than storing a malformed string. Sorting depends on these being real dates.

### Wait: everything else

`priority`, `tags`, `recurrence`, `subtasks`, and inter-task dependencies stay out. Unlike the two above, none of them appear anywhere in the existing data, and each one adds a parser branch, a column, and a sort rule. These are the fields worth earning through use. `KNOWN_DEFAULTS` accepts new keys without a migration, so adding one later costs a line.

---

## Verification & Test Plan

1. **v1 migration.** Restore the 17-task `tasks.json` from 2026-07-15. Start the app, confirm all 17 load, confirm `tasks.v1.bak` is created, confirm the saved file now has `"version": 2` and every task has `id` and `created_at`.
2. **Unknown key survival.** Hand-add `"xyzzy": 123` to a task. Start the app, add another task to force a save, confirm `xyzzy` is still in the file. **This is the regression test for the original bug.**
3. **Corrupt file refuses to save.** Truncate `tasks.json` mid-object. Start the app, confirm the LOAD FAILED message, add a task, quit, and confirm the file on disk is **byte-identical to the corrupt original**. This is the test that matters most.
4. **Atomic write.** Confirm no `.tmp` file remains after a normal save.
5. **Read-only target.** `chmod 444 tasks.json`, add a task, confirm a visible SAVE FAILED message rather than silence.
6. **Path independence.** Run `cd ~ && python /path/to/simpleTUI.py`, confirm it loads the project list and creates no `~/tasks.json`.
7. **Completion timestamps.** `done 1` then `undone 1`, confirm `completed_at` is set then cleared.
8. **Export still works.** Feature 1's `_export_tasks_to_markdown` reads `task.get("done")` and `task.get("title")`, so it is unaffected. Confirm anyway.
9. **`due` round trip.** `due 1 2026-09-17`, quit, restart, confirm the date persisted. Then `due 1 clear` and confirm it is removed rather than set to an empty string.
10. **Malformed dates are rejected.** `due 1 next tuesday` and `due 1 2026-13-45` both produce a visible error and leave the task unchanged. Nothing malformed reaches the file.
11. **`proj` round trip.** `proj 1 proyecto-coqui`, restart, confirm persistence; `proj 1 clear` removes it.

---

# Feature 4: Textual Upgrade and Browser Delivery (Status: Planned)

## Problem Statement

The project is pinned to **`textual` 0.1.18** with **`textual-inputs` 0.2.6** and **`rich` 12.6.0**. Textual 0.1.18 predates essentially every API the framework is now built on. The consequence is not that the app is slow or ugly. It is that **the current code cannot be extended using any current Textual documentation, example, or answer**, because none of it applies.

Concretely, every one of these constructs in `simpleTUI.py` is gone from modern Textual:

| Current code | Status in modern Textual |
| :--- | :--- |
| `async def on_load` + `await self.bind(...)` | Replaced by a `BINDINGS` class attribute |
| `await self.view.dock(widget, edge=...)` | Replaced by `compose()` yielding widgets, layout in CSS |
| `textual_inputs.TextInput` | Third-party stopgap; superseded by built-in `textual.widgets.Input` |
| `await self.output.update(...)` | `update()` is synchronous now |
| `SimpleForm.run(title=..., log=...)` | Replaced by `App.run()`, `TITLE` attribute, `textual console` |

So this is a **rewrite of the UI layer**, not an upgrade. The domain logic (`_edit_task`, `_export_tasks_to_markdown`, the command parser in `action_submit`, and everything in Feature 3) is plain Python and carries over nearly unchanged. That split is what makes the work tractable: roughly 80 lines of UI scaffolding get replaced, and the parts that hold the actual behaviour do not.

---

## Benefits, and an honest note on each

### 1. `DataTable` gives columns for free

This is the strongest single argument. The moment tasks have `due` and `project`, a `Panel` full of formatted strings stops being adequate: you cannot sort it, and sorting by due date is the entire point of adding due dates. `DataTable` provides columns, per-column sorting, cursor navigation, and row selection as built-ins. Building the equivalent by hand on 0.1.18 means writing a table widget from scratch.

### 2. `textual serve` is the browser version, at near-zero cost

`textual serve ./simpleTUI.py` runs the **same application** over a web socket in a browser tab. No rewrite, no second UI, no separate codebase to keep in sync. From Windows that means opening `localhost:8000` and using the app that lives in WSL, with no X server and no terminal emulator involved.

This is the honest answer to the "GUI on the Windows side" question. It is not a native Windows GUI, but it delivers the practical benefit of one, and the cost is a command rather than a project.

Worth being clear about what it is not: it serves a terminal UI rendered in the browser, so it looks like a TUI, not like a web app. If the goal is specifically to *learn Windows GUI development*, this does not teach that. If the goal is *reaching the app from Windows*, it is by far the cheapest path.

### 3. CSS layout replaces imperative docking

Layout moves into a `.tcss` file, so appearance changes stop requiring edits to application code. This matters more than it sounds: most of the fiddly `view.dock` calls in `on_mount` disappear entirely.

### 4. `textual console` replaces `log="textual.log"`

A live second-terminal debug stream, rather than reading a 16 KB log file after the fact.

### 5. Maintained dependency surface

`textual-inputs` is abandoned and gets dropped entirely. `rich` unpins, since modern Textual manages its own compatible version.

---

## Technical Design & Code Changes

### 1. Dependencies

Drop `textual-inputs`. Unpin `rich`. Add `textual-dev` for the console, and `textual-serve` for browser delivery.

Also reconcile the environment: `Pipfile` declares `python_version = "3.11.1"` while `.venv` is running **Python 3.13**. Pick one before starting. `fastapi` and `uvicorn` are listed in `Pipfile` and imported nowhere; `textual-serve` supersedes whatever they were intended for, so remove them.

### 2. Application skeleton

```python
from textual.app import App, ComposeResult
from textual.containers import Vertical
from textual.widgets import DataTable, Footer, Header, Input


class SimpleForm(App):
    TITLE = "Simple TUI"
    CSS_PATH = "simpletui.tcss"
    BINDINGS = [("q", "quit", "Quit")]

    def compose(self) -> ComposeResult:
        yield Header()
        with Vertical():
            yield Input(
                placeholder="add <task>, done <n>, edit <n> [text], del <n>, export [file]",
                id="command",
            )
            yield DataTable(id="tasks")
        yield Footer()

    def on_mount(self) -> None:
        table = self.query_one("#tasks", DataTable)
        table.add_columns("#", "", "Task", "Project", "Due")
        table.cursor_type = "row"
        self.refresh_table()

    def on_input_submitted(self, event: Input.Submitted) -> None:
        raw = event.value.strip()
        event.input.value = ""
        self.handle_command(raw)     # existing parser, lifted from action_submit
        self.refresh_table()
```

`Enter` is handled by `Input.Submitted` natively, so the explicit `enter` binding and `action_submit` indirection both disappear.

### 3. Port the command parser unchanged

The body of `action_submit` becomes a synchronous `handle_command(self, raw: str)`. Drop the `await`s; the logic, aliases, and validation are untouched. This is the part worth protecting during the rewrite.

### 4. Redraw

`refresh_output` and `_build_panel` are replaced by:

```python
def refresh_table(self) -> None:
    table = self.query_one("#tasks", DataTable)
    table.clear()
    for i, task in enumerate(self.tasks, start=1):
        table.add_row(
            str(i),
            "[green]x[/]" if task["done"] else " ",
            task["title"],
            task.get("project") or "",
            task.get("due") or "",
        )
```

Note this consumes the Feature 3 schema directly, which is why Feature 3 goes first.

### 5. Browser delivery

```bash
pip install textual-serve
textual serve ./simpleTUI.py
```

Then `http://localhost:8000` from Windows. Bind to `127.0.0.1` only. There is no authentication in front of it, so it should never be exposed on a routable interface.

---

## Sequencing

**Feature 3 first, on its own branch, merged before Feature 4 starts.**

The reasoning is that Feature 3 is data-layer work with a real correctness risk attached, and it is verifiable against the existing UI. Doing it inside a UI rewrite means a bug in the storage rework and a bug in the port become indistinguishable. Feature 3 is also the one with actual consequences: it protects the file.

Keep `main` runnable throughout. Work on `feature/schema-v2`, then `feature/textual-modern`, so a working app is always one `git switch` away.

---

## Verification & Test Plan

1. **Parity checklist.** Every command in the README table (`add`, `done`, `undone`, `edit` both modes, `del`, `export`, `q`) works identically after the port. The README table is the acceptance criteria.
2. **Schema round trip.** Load the migrated v2 file, confirm the table renders Project and Due columns.
3. **Interactive edit mode.** `edit 3` pre-fills the input. This depends on setting `Input.value` from application code, which is the one Feature 2 behaviour whose port is not mechanical. Verify explicitly.
4. **Export unchanged.** `export` produces a file byte-identical in structure to the pre-port output.
5. **Sorting.** Click or key-sort by Due, confirm ordering, confirm blanks sort predictably.
6. **`textual serve`.** Launch, reach it from a Windows browser, run the full parity checklist again in the browser session.
7. **Terminal still works.** `python simpleTUI.py` in WSL remains fully functional after serve support is added.
8. **Console.** `textual console` in a second terminal receives log output, and `log="textual.log"` is gone.

---

# Feature 5: Tooling Migration to uv, and Python Version Reconciliation (Status: Planned)

## Problem Statement

The project declares three different Python environments, none of which agree, and two of which do not exist on this machine.

| Source | Declares | Reality |
| :--- | :--- | :--- |
| `Pipfile` | `python_version = "3.11.1"` | **No 3.11 is installed anywhere** |
| `pyproject.toml` | `python = "^3.8"`, poetry build backend | Dead Django/CodeRed template text |
| `.venv/pyvenv.cfg` | 3.13.3 via Homebrew | **This is what actually runs** |
| System `python3` | 3.8.10 (Ubuntu 20.04 default) | Too old for this code |

Further, **`pipenv` is not installed**, so the `pipenv install` instructions in `README.md` cannot work as written. And `pyproject.toml` is not this project's file at all: it declares `coderedcms`, `wagtail`, `django-allauth`, `psycopg2`, and a poetry build backend, all inherited from the CMS template the README already disclaims. The stray `uvicorn` reference in `[tool.poetry.scripts]` is from that same template, which is also where the unused `fastapi` and `uvicorn` entries in `Pipfile` came from.

Note on terminology, since it is easy to conflate: **`uv`** is the Astral package and environment manager that replaces `pip`, `venv`, `pipenv`, and `poetry`. **`uvicorn`** is an ASGI web server and cannot manage environments. The migration below is to `uv`. Serving the app in a browser is Feature 4's `textual-serve`, which does not involve `uvicorn` either.

`uv 0.11.26` is **already installed** at `~/.local/bin/uv`.

## Which Python to standardise on

**Pin 3.13, and let `uv` own it.**

- **3.8.10 is not viable.** The existing code already uses `str | None` and `tuple[bool, str]` annotations, which require 3.10 and 3.9 respectively. It cannot run on the system interpreter.
- **3.11.1 is fiction.** Nothing on the machine provides it. It is a leftover string.
- **3.13.3 already works.** It is what the venv runs and what the app has been developed against, so pinning it changes nothing about current behaviour.

The one thing worth changing is *ownership*. The current 3.13 comes from Homebrew, so a `brew upgrade` can move the interpreter under the project without warning. `uv` downloads and manages its own interpreters, independent of both Homebrew and Ubuntu's ageing 3.8. That removes the whole class of problem rather than re-pointing it.

This also decouples the project from Ubuntu 20.04, which reaches end of standard support and whose system Python will only fall further behind.

## Technical Design & Code Changes

### 1. Replace `pyproject.toml` wholesale

Not an edit. The current file has nothing to do with this project.

```toml
[project]
name = "terminal-todo-app"
version = "0.1.0"
description = "A terminal TODO manager built with Textual"
authors = [{ name = "crenaz", email = "crenaz@gmail.com" }]
requires-python = ">=3.13"
dependencies = [
    "textual>=0.80",
    "rich",
]

[dependency-groups]
dev = [
    "textual-dev",
    "textual-serve",
    "pytest",
]

[tool.black]
line-length = 100
target-version = ["py313"]

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"
```

The `textual` floor and the decision to keep `rich` explicit both belong to Feature 4; if Feature 4 has not landed yet, pin the current versions instead and revisit.

### 2. Pin the interpreter and create the environment

Try the non-destructive order first. Deleting the old environment is a fallback, not a first step.

```bash
cd ~/projects/ONLINE/GITHUB/terminal-TODO-app
uv python pin 3.13           # writes .python-version
uv sync                      # creates .venv and uv.lock
uv run python -c "import sys; print(sys.executable)"
```

If that last line prints a `uv`-managed path, the migration is done and nothing needed deleting. If it still prints a `/home/linuxbrew/...` path, uv reused the old environment. Only then remove it:

```bash
cd ~/projects/ONLINE/GITHUB/terminal-TODO-app && test -f simpleTUI.py && rm -rf .venv
uv sync
```

**Use the guarded form above, not a bare `rm -rf .venv`.** The danger in that command is never the named target, which is a rebuildable and gitignored artifact. It is the working directory the command fires in: `.venv` is a relative path, so it does the intended thing in the right directory and something else entirely in the wrong one. Chaining `cd` and `test -f simpleTUI.py` in front means that if the `cd` fails, or the shell is somehow parked elsewhere, the `test` short-circuits and the `rm` never runs.

This applies with extra force to `uv` itself. Per `uv help sync`, uv "will search for a project in the current directory or any parent directory," so a command run from the wrong place may quietly operate on a **parent** project instead of failing loudly.

The same guard is the right shape for handing this step to an agent. It is safe to delegate precisely because it is guarded and the target is disposable.

Finally, `uv run` resolves the environment itself, so `source .venv/bin/activate` stops being part of the workflow.

### 3. Delete the files this replaces

- `Pipfile` and `Pipfile.lock`, superseded by `pyproject.toml` and `uv.lock`, and unusable anyway without `pipenv`.
- The `fastapi` and `uvicorn` dependencies, imported nowhere.

### 4. Commit `uv.lock` and `.python-version`

Both are meant to be tracked. `uv.lock` makes the environment reproducible; `.python-version` makes the interpreter choice explicit to both `uv` and any future reader.

### 5. Audit the remaining template residue

`.pylintrc`, `pytest.ini`, `.coveragerc`, and `.pre-commit-config.yaml` came from the same CMS template as `pyproject.toml` and likely reference Django plugins and paths that do not exist here. Worth reading once and either rewriting or deleting, rather than carrying config that silently does nothing. `.gitignore` is deliberately kept: its `tasks.json` entry at line 403 is intentional privacy behaviour and must survive any cleanup.

### 6. Update `README.md`

Replace the `pipenv` and `python -m venv` instructions with:

```bash
uv sync
uv run python simpleTUI.py
```

## Verification & Test Plan

1. **Clean clone.** Clone into a fresh directory, run `uv sync` and `uv run python simpleTUI.py`, and confirm the app starts with no manual environment steps.
2. **Interpreter provenance.** `uv run python -c "import sys; print(sys.executable, sys.version)"` reports a `uv`-managed 3.13, not a Homebrew path.
3. **Homebrew independence.** Confirm the app still runs after the Homebrew Python is out of `PATH`.
4. **Data safety.** `tasks.json` is untouched by the environment rebuild. Confirm the task list is intact after `rm -rf .venv` and `uv sync`.
5. **Privacy preserved.** `git status` still shows no `tasks.json`, and `git check-ignore -v tasks.json` still resolves to `.gitignore:403`.
6. **Lockfile.** `uv.lock` and `.python-version` are tracked; `.venv` is not.
