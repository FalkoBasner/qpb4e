---
name: my-jupiter-notebook
description: >-
  Start a Jupyter notebook server for this project, stopping any existing Jupyter
  processes first, then open a specific notebook in the browser. ALWAYS invoke
  this skill when the user wants to run, open, start, or launch a Jupyter notebook.
  Do not construct Jupyter launch commands from memory — invoke this skill first
  to get the correct process cleanup and launch steps.
argument-hint: "[path/to/notebook.ipynb]"
---

# Start Jupyter Notebook

Stops any running Jupyter processes, starts a fresh server, and opens the requested notebook.

## Step 1: Stop existing Jupyter processes

```bash
pkill -f "jupyter" 2>/dev/null; sleep 1
```

If that doesn't work (processes linger), force-kill:

```bash
pkill -9 -f "jupyter" 2>/dev/null; sleep 1
```

## Step 2: Determine the notebook to open

- If the user provided a path (via `[0]` argument or in their message), use it.
- If the user named a chapter (e.g. "ch01"), look for notebooks matching `ch01/*.ipynb`.
- If no notebook is specified, start the server without opening a specific file and show the URL.

Find available notebooks:

```bash
find . -name "*.ipynb" -not -path "*/.ipynb_checkpoints/*" | sort
```

## Step 3: Launch the server and open the notebook

Use `uv run` so the project's virtual environment is active:

```bash
uv run jupyter lab <notebook-path> > /tmp/jlab.log 2>&1 &
sleep 5 && grep -i "http://localhost" /tmp/jlab.log | head -3
```

This starts the server in the background and prints the URL with token.

To block (foreground, useful for debugging):

```bash
uv run jupyter lab <notebook-path>
```

## Rules

- ALWAYS use `uv run jupyter` — never a bare `jupyter` command, to ensure the correct venv.
- Kill existing processes BEFORE starting a new server to avoid port conflicts on 8888.
- If port 8888 is already occupied by a non-Jupyter process, Jupyter will pick the next free port automatically — note the URL it prints.

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| `Address already in use` | Re-run Step 1; check `lsof -i :8888` for the blocking process |
| `jupyter: command not found` | Ensure `uv sync` has been run; check `uv run which jupyter` |
| Browser doesn't open | Copy the `http://localhost:8888/?token=...` URL from terminal output |
| Kernel dies immediately | Check the terminal for import errors; run `uv sync` to fix missing packages |