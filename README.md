# aiagent

`aiagent` is a small command-line coding assistant built with the Google GenAI SDK. It sends a user prompt to Gemini, lets the model call a limited set of local tools, and iterates until the model returns a final answer.

The assistant is intentionally sandboxed to a single working directory, which is currently configured as `./calculator`.

## Features

- Sends prompts to `gemini-2.5-flash`
- Supports tool calling in a loop
- Restricts file access to a configured working directory
- Includes tools for listing files, reading files, running Python files, and writing files
- Ships with a sample `calculator` project that the agent can inspect and modify

## Project Structure

```text
.
├── main.py                    # CLI entry point
├── prompts.py                 # System prompt for the model
├── call_function.py           # Tool registry and dispatcher
├── config.py                  # Runtime configuration
├── functions/
│   ├── get_files_info.py      # List files in the sandbox
│   ├── get_file_content.py    # Read file contents in the sandbox
│   ├── run_python_file.py     # Execute Python files in the sandbox
│   └── write_file.py          # Write files in the sandbox
├── calculator/                # Sample codebase exposed to the agent
└── test_*.py                  # Simple test scripts for tool functions
```

## Requirements

- Python `3.13+`
- A Google AI API key with access to the Gemini API

## Installation

This project uses `uv`, but a normal virtual environment also works.

```bash
uv sync
```

Or with `venv`:

```bash
python3.13 -m venv .venv
source .venv/bin/activate
pip install -e .
```

## Environment Variables

Create a `.env` file in the project root:

```env
GEMINI_API_KEY=your_api_key_here
```

## Configuration

Runtime settings live in `config.py`:

- `WORKING_DIR`: sandbox directory the model can access, currently `./calculator`
- `MAX_CHARS`: maximum number of characters returned by file reads
- `MAX_ITERS`: maximum tool-calling loop iterations before the program exits

## Usage

Run the assistant from the project root:

```bash
python main.py "what files are in this project?"
```

Verbose mode prints the prompt, token counts, and tool call details:

```bash
python main.py "inspect the calculator app and explain how it works" --verbose
```

## Available Tools

The model can call these functions:

1. `get_files_info(directory=".")`
2. `get_file_content(file_path)`
3. `run_python_file(file_path, args=None)`
4. `write_file(file_path, content)`

Each tool resolves paths relative to `WORKING_DIR` and rejects access outside that directory.

## Sample Sandbox Project

The bundled `calculator` project is a simple infix-expression calculator. For example:

```bash
cd calculator
python main.py "3 * 4 + 5"
```

Its tests can be run with:

```bash
cd calculator
python tests.py
```

## Development

There are lightweight test scripts for each tool in the repository root:

```bash
python test_get_files_info.py
python test_get_file_content.py
python test_run_python_file.py
python test_write_file.py
```

## How It Works

1. `main.py` loads `GEMINI_API_KEY` from `.env`
2. The user prompt is sent to Gemini together with the system prompt in `prompts.py`
3. Gemini may respond with one or more function calls
4. `call_function.py` dispatches each call to a local Python function
5. Tool responses are appended to the conversation and sent back to Gemini
6. The loop ends when Gemini returns a normal text response without tool calls

## Notes

- The current implementation is designed for learning and experimentation, not hardened production use
- `write_file` overwrites existing files
- `run_python_file` only executes `.py` files and uses a 30 second timeout
