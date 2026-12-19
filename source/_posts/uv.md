---
title: uv
date: 2026-12-19 10:00:00
background: bg-[#6340ac]
tags:
  - python
  - package-manager
categories:
  - Python
intro: |
  This is a quick reference cheat sheet for [uv](https://docs.astral.sh/uv/), the extremely fast Python package and project manager written in Rust.
plugins:
  - copyCode
---

## Getting Started

### Install {#row-span-2}

```bash
# macOS and Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# Windows
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

# With pip
pip install uv

# With Homebrew
brew install uv
```

### Update

```bash
uv self update
uv --version
```

### Help

```bash
uv --help
uv add --help
uv help add
```

## Projects

### Create a project

```bash
uv init my-project
uv init --app my-app
uv init --lib my-lib
uv init --package my-package
uv init --python 3.12 my-project
```

### Add dependencies {#row-span-2}

```bash
uv add requests
uv add "requests>=2.32"
uv add --dev pytest
uv add --group lint ruff
uv add --optional docs mkdocs
uv add git+https://github.com/encode/httpx
uv add --editable ../my-lib
```

### Remove dependencies

```bash
uv remove requests
uv remove --dev pytest
```

### Sync and lock

```bash
uv sync
uv sync --locked
uv sync --frozen
uv sync --no-dev
uv sync --all-extras
uv lock
uv lock --upgrade
uv lock --upgrade-package requests
```

### Run commands

```bash
uv run main.py
uv run pytest
uv run --with rich python main.py
uv run --python 3.12 python main.py
uv run --no-sync main.py
```

### Build and publish

```bash
uv build
uv build --wheel
uv build --sdist
uv publish
uv version
uv version --bump patch
```

## Python Versions

### Manage interpreters

```bash
uv python list
uv python install 3.12
uv python install 3.11 3.12 3.13
uv python pin 3.12
uv python find
uv python uninstall 3.11
```

## Scripts

### Run a script

```bash
uv run script.py
uv run --with requests script.py
uv run --python 3.12 script.py
```

### Inline script metadata

```bash
uv init --script example.py
uv add --script example.py requests
uv lock --script example.py
```

## Tools

### Run tools without installing

```bash
uvx ruff check .
uvx black .
uv tool run ruff check .
uvx --from httpie http example.com
```

### Install tools

```bash
uv tool install ruff
uv tool list
uv tool upgrade ruff
uv tool upgrade --all
uv tool uninstall ruff
uv tool update-shell
```

## pip Interface

### Virtual environments

```bash
uv venv
uv venv --python 3.12
uv venv .venv
source .venv/bin/activate
```

### Install packages

```bash
uv pip install requests
uv pip install -r requirements.txt
uv pip install -e .
uv pip uninstall requests
uv pip list
uv pip freeze
uv pip show requests
uv pip check
uv pip tree
```

### Compile requirements

```bash
uv pip compile pyproject.toml -o requirements.txt
uv pip compile requirements.in -o requirements.txt
uv pip sync requirements.txt
```

## Cache and Configuration

### Cache

```bash
uv cache dir
uv cache clean
uv cache clean requests
uv cache prune
```

### Useful options

```bash
uv --offline sync
uv --no-cache run main.py
uv -v sync
uv -q sync
uv --directory path/to/project sync
```
