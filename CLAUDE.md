# CLAUDE.md - AI Assistant Guide for InsightWhisper

## Project Overview

InsightWhisper is a Python desktop GUI application that provides interactive conversations with OpenAI's GPT-3.5 model. It features screen OCR capture (via Tesseract), clipboard text extraction, and multiple output modes (GUI display, clipboard copy, direct typing). Built with tkinter for the GUI.

## Repository Structure

```
InsightWhisper/
├── InsightWhisper.py      # Entire application (single-file, ~262 lines)
├── requirements.txt       # Python dependencies (unpinned)
├── README.md              # User-facing documentation
├── CLAUDE.md              # This file
└── .gitattributes         # Git config
```

**Runtime-generated files** (not committed):
- `config.ini` — Stores the OpenAI API key (INI format, `[OpenAI]` section)
- `screenshot.png` — Temporary file created during screen OCR capture

## Tech Stack

- **Language**: Python 3
- **GUI**: tkinter
- **AI**: OpenAI API (`openai` library, GPT-3.5-turbo via `ChatCompletion.create`)
- **OCR**: pytesseract + Pillow (requires Tesseract binary in PATH)
- **Automation**: pyautogui (screenshots, typewrite), pyperclip (clipboard), keyboard (global hotkeys)

## Architecture

This is a **monolithic single-file application** using procedural style with global state variables. There are no modules, packages, classes, or separate config files beyond `config.ini`.

### Key globals (InsightWhisper.py)

| Variable | Purpose | Values |
|---|---|---|
| `context_status` | Context toggle | 0=ON, 1=OFF |
| `context_type` | Input source | 0=clipboard, 1=screen OCR |
| `output_type` | Output destination | 0=GUI, 1=clipboard, 2=typewrite |
| `length_type` | Response length | 0=Short, 1=Medium, 2=Long, 3=Off |
| `token` | Max tokens for API | From `token_counts` array: [800, 1500, 2100, 1000] |
| `role` | System prompt | Default: "You are a helpful assistant." |
| `temperature` | Creativity (0.0-1.0) | Default: 0.7, set via slider (0-10 scaled) |

### Core functions

- **`process()`** (line 128) — Main workflow: reads context (clipboard or OCR), constructs prompt, calls `response()`
- **`response(prompt_text)`** (line 93) — Builds OpenAI message array, calls API, routes output
- **`send_api_request(request)`** (line 117) — Wraps `openai.ChatCompletion.create()` call
- **`call_response()`** (line 143) — Hotkey entry point, uses clipboard as prompt
- **`change_context_status/type/output_type/length_type()`** — UI toggle callbacks
- **`update_label(val)`** (line 187) — Creativity slider callback
- **`main()`** (line 193) — Window setup and mainloop
- **`submit_key()`** (line 226) — Saves API key to config.ini on first run

### Execution flow

1. Check for `config.ini` — load API key or show setup dialog
2. Initialize global state and tkinter root window
3. Create UI widgets (buttons, entries, slider, label)
4. Register global hotkey (Ctrl+Alt+O)
5. Enter `main()` → `root_ui.mainloop()`

## Dependencies

Listed in `requirements.txt` (no version pinning):

```
pytesseract
Pillow
pyautogui
pyperclip
tkinter        # Note: bundled with Python, may fail on pip install
openai
keyboard
```

**External system dependency**: Tesseract OCR binary must be installed separately and added to PATH.

## How to Run

```bash
pip install -r requirements.txt
python InsightWhisper.py
```

On first run, a dialog prompts for the OpenAI API key, which is saved to `config.ini`.

## Development Notes

### Code conventions

- **Naming**: snake_case for functions and variables
- **Imports**: top-level, simple `import` / `from X import Y`
- **UI pattern**: Each toggle button has a dedicated `change_*()` function that cycles through label/color arrays
- **State mutation**: Functions use `global` keyword to modify state variables

### No testing or CI/CD

There are no tests, no test framework, no CI/CD configuration, and no linting/formatting config.

### Known limitations and concerns

- **Deprecated API usage**: Uses `openai.ChatCompletion.create()` which is deprecated in `openai>=1.0`. The newer API uses client objects (`OpenAI().chat.completions.create()`).
- **No error handling**: No try/except blocks; API failures or missing Tesseract will crash the application.
- **No input validation**: Prompt text and API key are not validated.
- **Plaintext API key**: `config.ini` stores the key unencrypted.
- **Hard-coded model**: `gpt-3.5-turbo` is hard-coded in `send_api_request()` (line 120).
- **Global state**: All application state is managed via global variables.
- **tkinter in requirements.txt**: `tkinter` is a standard library module and generally should not be listed as a pip dependency.

### UI theme

Dark theme with background `#333`, button backgrounds `#545454`, green/red for context toggle (`#28a745`/`#dc3545`). Font: Futura 8pt. Window: 195x320, always-on-top.

## Guidelines for AI Assistants

- This is a small, single-file project. All changes go in `InsightWhisper.py` unless adding new files is explicitly requested.
- Preserve the existing procedural style unless a refactor is requested.
- The `openai` library usage is outdated — if upgrading, migrate from `openai.ChatCompletion.create()` to the new client-based API.
- Be cautious with `pyautogui.typewrite()` in output mode 2 — it types directly into the active window.
- `config.ini` contains sensitive data (API key) and should never be committed.
- When modifying UI, maintain the dark theme color scheme and compact 195x320 window layout.
- The `keyboard` library may require root/admin privileges on some systems.
