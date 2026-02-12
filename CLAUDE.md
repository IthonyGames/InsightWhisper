# CLAUDE.md — InsightWhisper

## Project Overview

InsightWhisper is a standalone Python desktop application that provides an AI-powered assistant via a Tkinter GUI. It uses OpenAI's GPT-3.5-turbo API to generate responses based on user prompts, with optional context extracted from the clipboard or screen (via OCR). The entire application lives in a single Python file.

## Repository Structure

```
InsightWhisper/
├── InsightWhisper.py      # Entire application (262 lines)
├── requirements.txt       # Python dependencies (no version pins)
├── README.md              # User-facing documentation
├── .gitattributes         # LF normalization
└── config.ini             # Generated at runtime (not committed) — stores OpenAI API key
```

There are no subdirectories, modules, tests, or CI/CD pipelines.

## Technology Stack

| Component        | Technology                        |
|------------------|-----------------------------------|
| Language         | Python 3                          |
| GUI              | Tkinter                           |
| LLM API          | OpenAI GPT-3.5-turbo (`openai` library, legacy `ChatCompletion` interface) |
| OCR              | Tesseract via `pytesseract`       |
| Screen capture   | `pyautogui`                       |
| Clipboard        | `pyperclip`                       |
| Hotkeys          | `keyboard` (global Ctrl+Alt+O)    |
| Image processing | Pillow (`PIL`)                    |
| Config storage   | `configparser` → `config.ini`    |

## Dependencies

Listed in `requirements.txt` (no version constraints):
- `pytesseract` — OCR wrapper
- `Pillow` — image handling
- `pyautogui` — screenshots and keyboard automation
- `pyperclip` — clipboard read/write
- `tkinter` — GUI (ships with Python, does not need pip install)
- `openai` — OpenAI API client
- `keyboard` — global hotkey registration

**External system dependency:** Tesseract OCR must be installed separately and available on PATH.

## Setup & Running

```bash
pip install -r requirements.txt
# Ensure Tesseract OCR is installed and on PATH
python InsightWhisper.py
```

On first run, a dialog prompts for an OpenAI API key, which is saved to `config.ini`.

## Architecture

### Single-file procedural design

The application uses a procedural style with global state variables. There are no classes, no modules, and no separation of concerns. All UI construction, state management, API calls, and I/O handling live in `InsightWhisper.py`.

### Global state variables (lines 27–54)

- `context_status` — 0 = context ON, 1 = context OFF
- `context_type` — 0 = clipboard, 1 = screen capture
- `output_type` — 0 = GUI display, 1 = clipboard, 2 = paste (typewrite)
- `length_type` — 0 = Short, 1 = Medium, 2 = Long, 3 = Off
- `temperature` — float 0.0–1.0 (controlled by slider scaled 0–10)
- `token` — max tokens for API response (800–2100 depending on length setting)
- `role` — system prompt string, defaults to "You are a helpful assistant."
- `output_count` — incremental counter for labeling outputs

### Core functions

| Function                     | Lines     | Purpose                                              |
|------------------------------|-----------|------------------------------------------------------|
| `change_context_status()`    | 60–67     | Toggle context ON/OFF, update button colors          |
| `change_context_type()`      | 69–75     | Switch between clipboard and screen input             |
| `change_output_type()`       | 77–83     | Cycle output mode (GUI / clipboard / paste)           |
| `change_length_type()`       | 85–91     | Cycle response length preset                          |
| `response(prompt_text)`      | 93–115    | Build messages list, call API, route output           |
| `send_api_request(request)`  | 117–126   | Wrapper around `openai.ChatCompletion.create`         |
| `process()`                  | 128–141   | Main flow: gather context, build prompt, call response|
| `call_response()`            | 143–145   | Hotkey handler: read clipboard, send to response      |
| `handle_key_combination()`   | 148–149   | Hotkey callback registered on Ctrl+Alt+O              |
| `update_label(val)`          | 187–189   | Slider callback: convert 0–10 scale to 0.0–1.0       |
| `main()`                     | 193–199   | Configure window, create process button, start loop   |

### Entry point (lines 259–261)

```python
if __name__ == '__main__':
    keyboard.add_hotkey('ctrl+alt+o', handle_key_combination)
    main()
```

### Execution flows

**GUI button trigger:** "Generate Response" → `process()` → optionally grabs context → `response()` → `send_api_request()` → output routed by `output_type`

**Global hotkey trigger:** Ctrl+Alt+O → `handle_key_combination()` → `call_response()` → reads clipboard → `response()` → `send_api_request()` → output routed by `output_type`

### Config initialization (lines 204–257)

If `config.ini` does not exist, a second Tkinter window prompts for the API key and writes it to disk. This runs at module import time (not inside `main()`).

## Key Conventions & Patterns

- **State cycling pattern:** All toggle functions (`change_context_status`, `change_context_type`, `change_output_type`, `change_length_type`) follow the same pattern — increment an index, wrap to 0 at the end, and update the corresponding button label/color.
- **Prompt construction:** User prompt + length instruction + quoted context text are concatenated as a single string.
- **OpenAI API usage:** Uses the legacy `openai.ChatCompletion.create` interface (pre-1.0 `openai` library). Messages are built as a list with a system role and a single user message. No conversation history is maintained between requests.
- **No error handling:** API calls, clipboard access, OCR, and file operations have no try/except blocks.
- **Temporary files:** Screen capture mode writes `screenshot.png` to the working directory.

## Known Limitations

- API key stored in plaintext in `config.ini`
- No error handling or input validation
- No conversation history (each request is independent)
- Uses legacy `openai` library API (`ChatCompletion.create` instead of `client.chat.completions.create`)
- Dependencies in `requirements.txt` have no version pins
- `tkinter` listed in requirements.txt but is a stdlib module (cannot be pip installed)
- `pyautogui.typewrite()` only works with ASCII characters
- No tests, no linter config, no CI/CD

## Development Notes

- The codebase is a single 262-line file — all changes happen in `InsightWhisper.py`.
- There is no build step, no compilation, and no bundling.
- The GUI is constructed at module level (lines 48, 56, 152–202) — importing the module will create a Tkinter window as a side effect.
- `config.ini` and `screenshot.png` are runtime artifacts and should not be committed.
