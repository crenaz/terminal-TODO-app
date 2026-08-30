## Terminal TODO App (Textual TUI)

This project is a small **terminal-based TODO manager** built with the
[`textual`](https://github.com/Textualize/textual) framework and `rich`. It
runs entirely in your terminal and lets you manage a numbered list of tasks
with simple commands.

The original Django/CodeRed CMS README was template text and is no longer
relevant to this project.

### Features

- **In-terminal UI**: Header, footer, input box and TODO panel using Textual.
- **Simple commands** to manage tasks:
  - **Add** a task: `add buy milk` (or just `buy milk`)
  - **Mark done**: `done 2`
  - **Mark not done**: `undone 2`
  - **Edit** a task: `edit 2` (interactive typo fix) or `edit 2 buy oat milk`
  - **Delete**: `del 2` (also `delete`, `remove`, `rm`)
  - **Export** to Markdown: `export` (or `exp [filename]`)
- **Visual status**:
  - `[x]` for completed tasks
  - `[ ]` for pending tasks
- **Inline help** in the TODO panel showing available commands and status
  messages.

### Requirements

Nothing but [`uv`](https://docs.astral.sh/uv/). It downloads the right Python
and builds the environment itself, so there is no interpreter to install first
and no `activate` step.

```bash
uv sync
uv run python simpleTUI.py
```

`uv sync` reads `pyproject.toml` and `uv.lock` and pins Python 3.13 via
`.python-version`. Dependencies (`textual` 0.1.18, `textual-inputs` 0.2.6,
`rich` 12.6.0) are pinned as a set: `textual-inputs` caps `textual` at 0.1.18,
so they move together or not at all. See PLAN.md Feature 4 for the rewrite that
lifts that ceiling.

> Migrated from `pipenv` to `uv` on 2026-08-30. `Pipfile`/`Pipfile.lock` are
> gone, and `pipenv` is not installed on this machine -- the old
> `pipenv install` instructions could not have worked.

### How to Use

#### 1. Start the Application

Run the application with `uv`, which resolves the environment for you:

```bash
uv run python simpleTUI.py
```

#### 2. Interface Layout

When the app starts, you will see:
- A **TODOs panel** on the left displaying your active list of numbered tasks.
- An **input box** at the top where you can type commands and press **Enter**.
- A **Header & Footer** showing navigation and keybinding information.

#### 3. Available Commands

| Action | Command Syntax | Example | Description |
| :--- | :--- | :--- | :--- |
| **Add** | `add <task>` or `<task>` | `add buy groceries` | Adds a new task to your list. |
| **Done** | `done <number>` (or `d <n>`) | `done 1` | Marks task #1 as completed `[x]`. |
| **Undone** | `undone <number>` (or `u <n>`) | `undone 1` | Marks task #1 as incomplete `[ ]`. |
| **Edit** | `edit <number> [new text]` (or `e <n>`) | `edit 1` | Pre-fills input box to fix typos with arrow keys, or replaces title. |
| **Delete** | `del <number>` (or `rm <n>`) | `del 2` | Removes task #2 from the list. |
| **Export** | `export [filename]` (or `exp`) | `export` | Exports tasks to Markdown (default: `tasks_YYYY-MM-DD.md`). |
| **Quit** | Press `q` | `q` | Exits the application. |

#### 4. Exporting Tasks to Markdown

You can export your current tasks at any point:
- **Default Export**: Typing `export` or `exp` creates a timestamped file (e.g. `tasks_2026-08-19.md`).
- **Custom Filename**: Typing `export my_todos.md` exports directly to `my_todos.md`.

**Sample Markdown Output:**
```markdown
# TODO List Export

- **Exported At:** 2026-08-19 19:40:00
- **Progress:** 3 / 17 completed (17.6%)
- **Pending:** 14 | **Completed:** 3

---

## Tasks

- [ ] check porkbun domain status
- [ ] DNS nameserver
- [x] Send Thank You email to 1stBank
```

### Persistence

- Tasks are stored in a simple JSON file named `tasks.json` in the project
  directory.
- When the app starts, it will **load existing tasks** from `tasks.json` (if
  present).
- After any change (add, done, undone, delete), the app will **save the
  updated list** back to `tasks.json`.
- If `tasks.json` does not exist yet, it will be created automatically the
  first time you modify the list.

### Notes

- This project was inspired by:
  - [`pyenv`/`pipenv` workflow article](https://medium.com/@autoferrit/how-to-use-pyenv-pipenv-for-python-virtual-environments-fe70459a4037)
  - [Textual TODO TUI tutorial](https://pythongui.org/how-to-build-a-todo-tui-application-with-textual/)

