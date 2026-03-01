## Overview

This is a demo for packaging [Anki](https://apps.ankiweb.net/) into a standalone executable using [Nuitka](https://nuitka.net/).

## Usage


Run this command to package Anki (using [uv](https://docs.astral.sh/uv/)):

```
uv run nuitka --follow-imports --mode=standalone --enable-plugin=pyqt6 --include-data-dir=.venv/Lib/site-packages/_aqt/data=_aqt/data --include-data-files=.venv/Lib/site-packages/anki_audio/*=anki_audio/ --output-filename=anki --windows-icon-from-ico=anki.png main.py
```

The output executable will be at `main.dist/anki`.
