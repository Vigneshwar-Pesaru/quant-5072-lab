# Quant 5072 Lab

A [Quarto](https://quarto.org) website for reinforcement learning notes.

## Run it

In PowerShell, from this folder:

```powershell
$env:QUARTO_PYTHON = "$PWD\.venv\Scripts\python.exe"
quarto preview
```

To set up the environment again:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

## Add content

- Note: add a `.qmd` file to `notes/` with `title`, `description` and `order`.
- Journal entry: add a `.qmd` file to `journal/` with `title` and `date`.

Commit the `_freeze/` folder so saved results are kept with the source.
