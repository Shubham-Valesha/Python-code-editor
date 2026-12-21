# Python Code Editor

A desktop Python code editor built with Tkinter — multi-tab editing, find and replace, auto-save, light/dark themes, an output console, and a simple plugin loader, all in one `main.py`.

![Python](https://img.shields.io/badge/Python-3-3776ab?logo=python&logoColor=white)
![Tkinter](https://img.shields.io/badge/GUI-Tkinter-4b8bbe)

## Features

- **Multiple tabs** — new tab, open `.py` / `.txt` / any file, save, and close tabs (prompts if there are unsaved changes)
- **Auto-save** — writes the active tab to `autosave.txt` every 30 seconds
- **Find & Replace** — highlight all matches of a search term, or replace every occurrence in the current tab
- **Light / Dark themes** — toggles the editor and console colours
- **Auto-indent** — new lines keep the previous line's indentation
- **Run code** — executes the current tab in a Python subprocess (`python`, falling back to `python3`) and prints stdout/stderr in the console pane
- **Plugins** — load a Python file that defines `add_to_editor(root, notebook, text_widget, console_output)`

## Screenshots

File menu: ![File menu](https://github.com/user-attachments/assets/d574bcc7-1c90-4aaf-88b7-af18238d071a)

Light mode: ![Light mode](https://github.com/user-attachments/assets/cac50ab6-6063-4fab-a6e5-25858b0d0275)

Dark mode: ![Dark mode](https://github.com/user-attachments/assets/b93fe558-9a15-470d-ba92-fe13cd0bcaed)

## Requirements

- Python 3
- Tkinter (bundled with most Python installs; on Linux you may need `python3-tk`)
- Pygments — `pip install pygments`

## Run

```bash
pip install pygments
python3 main.py
```

## Roadmap

- Wire up syntax highlighting (Pygments is already imported)
- Per-file save state instead of a single `autosave.txt`
- More plugin hooks and built-in themes
