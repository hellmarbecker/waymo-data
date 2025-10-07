# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Python package for processing and analyzing Waymo data. The codebase follows a standard Python project structure with source code in `src/waymo_data/` and tests in `tests/`.

## Setup

```bash
# Create and activate virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Install development dependencies
pip install -r requirements-dev.txt

# Install package in editable mode
pip install -e .
```

## Common Commands

### Testing
```bash
# Run all tests
pytest

# Run specific test file
pytest tests/test_filename.py

# Run with verbose output
pytest -v

# Run with coverage
pytest --cov=src/waymo_data
```

### Code Quality
```bash
# Check code style and linting
ruff check .

# Auto-fix issues
ruff check --fix .

# Format code
ruff format .
```

## Architecture

- `src/waymo_data/`: Main package source code
- `tests/`: Test files (mirrors structure of src/)
- Configuration is managed through `pyproject.toml`
- Uses Ruff for both linting and formatting (replacing multiple tools)

## Project Configuration

- Python version: >=3.9
- Line length: 100 characters
- Package metadata and tool configurations are in `pyproject.toml`
