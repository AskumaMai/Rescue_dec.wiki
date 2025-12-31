# Installation

Since Rescue is still under development, we only provide a local installation via pip on linux (including WSL).

## Install from source (editable)

From the downloaded repo root:

```bash
python -m pip install -e .
```

This installs the console script named 'rescue'

## Verify Installation

```bash
rescue --help
```

If `rescue` is not found, confirm you installed into the Python environment you’re using (venv/conda) and that your shell PATH points to its scripts directory.