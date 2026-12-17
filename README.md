# qpb4e
Source code for The Quick Python Book, 4th edition

## Setup

This project uses [uv](https://docs.astral.sh/uv/) for Python and dependency management.

### Prerequisites

`uv` is installed via [asdf](https://asdf-vm.com/). The required version is pinned in `.tool-versions`.

```bash
asdf plugin add uv
asdf install
```

`asdf install` reads `.tool-versions` and installs the pinned `uv` version.

### Getting started

After checking out the project, install all dependencies:

```bash
uv sync
```

This creates a `.venv` virtual environment and installs all packages automatically.

### Running Jupyter

```bash
uv run jupyter lab
```
