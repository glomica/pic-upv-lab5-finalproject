# Laboratory 5. Final Project

## Prerequisites (Windows + WSL)

- Windows 10/11 with WSL 2 enabled.
- A Linux distribution installed via WSL (e.g., Ubuntu 22.04).
- VS Code with the WSL extension installed.
- Python 3.10+ available inside WSL.

If you have not configured WSL yet, follow the official Microsoft setup guide and then open VS Code connected to WSL.

## Open the project

1. Open a terminal.
2. Fork the repo using GitHub Web.
3. Navigate to the repo folder (or clone it):
   - `git clone https://github.com/glomica/pic-upv-lab5-finalproject`
   - `cd pic-upv-lab5-finalproject`
4. Open the folder in VS Code.

## Create and select a Python environment

From the VS Code window:

1. Ensure `uv` is installed.
2. Sync dependencies from `pyproject.toml`:
   - `uv sync`
3. Select the interpreter in VS Code:
   - Command Palette -> Python: Select Interpreter -> choose the `.venv` created by `uv` (if prompted).

## Install dependencies

Use the repo's `pyproject.toml` via `uv`:

```bash
uv sync
```

## Troubleshooting

- Email: [gloria.mico@upv.es](mailto:gloria.mico@upv.es)
