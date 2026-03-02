# STAT 386: Joining Data Together (Lecture Materials)

## Getting Started

### Prerequisites

- **Python 3.10+** – Check with `python --version`
- **[uv](https://docs.astral.sh/uv/)** – Fast Python package manager (install from https://github.com/astral-sh/uv)

### Setup

1. **Create the environment** (one-time setup):
   ```bash
   uv sync
   ```
   This creates a virtual environment and installs all dependencies.

2. **Select the interpreter in VS Code**:
   - Press `Ctrl+Shift+P` to open the command palette
   - Search for and select **"Python: Select Interpreter"**
   - Choose the interpreter path that includes `.venv` (typically shown as `./venv/Scripts/python.exe`)

3. **Run the notebook**:
   - Open `walkthrough.ipynb` in VS Code
   - The Jupyter extension will use the selected interpreter automatically
   - Click "Run All" or run cells individually

Alternatively, from the terminal:
```bash
uv run jupyter lab
```

## What's Inside

### `walkthrough.ipynb`
The main interactive notebook containing:
- Examples of different join operations (inner, outer, left, right)
- Real-world data joining scenarios
- Step-by-step demonstrations with pandas


## Project Dependencies

- **pandas** – Data manipulation and joining
- **numpy** – Numerical computing
- **jupyter** – Interactive notebooks
- **matplotlib** – Data visualization
- **requests** – HTTP library for data fetching

All dependencies are managed in `pyproject.toml` and automatically installed via `uv sync`.
