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
