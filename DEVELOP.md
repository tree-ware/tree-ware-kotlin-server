# Develop

## Framework

The tree-ware server uses the [Ktor](https://ktor.io) framework.

## Auto Reload

[Ktor Documentation](https://ktor.io/servers/autoreload.html#recompiling-automatically-on-source-changes)

* Terminal 1: auto-recompile: `gradle -t installDist`
* Terminal 2: run the server: `gradle run`

## Docs

The docs site uses [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/).

Create a Python virtual environment:

```
python3 -m venv mkdocs-material-venv/
```

Activate the Python virtual environment:

```
source mkdocs-material-venv/bin/activate
```

Install `mkdocs-material`:

```
pip install mkdocs-material
```

Start a local server by running the following from the repository root directory:

```
mkdocs serve
```

Open: http://127.0.0.1:8000

The server rebuilds the pages whenever a source file changes and automatically reloads the browser.
