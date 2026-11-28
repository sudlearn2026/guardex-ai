# Contributing to GuardEx

Thank you for your interest in contributing to GuardEx! This guide outlines how you can help improve the project, from reporting bugs to submitting code changes.

---

## Table of Contents

- [Getting Started](#getting-started)
- [Development Setup](#development-setup)
- [How to Contribute](#how-to-contribute)
  - [Reporting Bugs](#reporting-bugs)
  - [Suggesting Features](#suggesting-features)
  - [Submitting Pull Requests](#submitting-pull-requests)
- [Coding Standards](#coding-standards)
- [Commit Message Guidelines](#commit-message-guidelines)
- [Review Process](#review-process)
- [Code of Conduct](#code-of-conduct)
- [License](#license)

---

## Getting Started

1. **Fork the repository** on GitHub.
2. **Clone your fork** locally:
   ```bash
   git clone https://github.com/<your-username>/guardex-ai.git
   cd guardex-ai
   ```
3. **Create a new branch** for your work:
   ```bash
   git checkout -b <descriptive-branch-name>
   ```
   Use a clear name like `fix/typo-readme` or `feat/add-logging`.

---

## Development Setup

### Prerequisites

- Python 3.10 or newer
- Git

### Install dependencies

```bash
# Create a virtual environment (recommended)
python -m venv .venv
source .venv/bin/activate   # macOS/Linux
# .venv\Scripts\activate    # Windows

# Install the project in editable mode with development extras
pip install -e ".[dev,local]"
```

Run the test suite to ensure everything is working:

```bash
pytest -q
```

---

## How to Contribute

### Reporting Bugs

- Search existing issues to avoid duplicates.
- Open a new issue using the provided template.
- Include:
  - Python version and GuardEx version
  - Steps to reproduce the bug
  - Expected vs. actual behavior
  - Any relevant logs or traceback

### Suggesting Features

- Open an issue with the "feature request" label.
- Clearly describe the use case, expected behavior, and any design considerations.
- Attach examples or mock-ups if helpful.

### Submitting Pull Requests

1. **Make your changes** on the branch you created.
2. **Run tests** and ensure they pass.
3. **Format and lint** your code:
   ```bash
   black .
   ruff .
   ```
4. **Commit** with a clear, concise message (see guidelines below).
5. **Push** your branch to your fork:
   ```bash
   git push origin <branch-name>
   ```
6. **Open a Pull Request** against the `main` branch of the upstream repository.
   - Fill out the PR template.
   - Link any related issue using `closes #<issue-number>`.

---

## Coding Standards

- **Formatting**: `black` (default settings).
- **Linting**: `ruff` (default settings).
- **Type hints**: Required for all public functions and methods.
- **Docstrings**: Google style, required for all public classes and methods.
- **Tests**: Add unit tests for new functionality or bug fixes. Aim for high coverage.

---

## Commit Message Guidelines

- Use the imperative mood (e.g., `Add support for X`).
- Keep the subject line ≤ 50 characters.
- Separate subject from body with a blank line.
- Explain **what** and **why** in the body if not obvious.
- Reference issues: `Fix #123` or `Closes #456`.

Example:

```
Add login endpoint

Implemented the `/login` endpoint with JWT authentication.
Closes #78
```

---

## Review Process

- Maintainers will review your PR and may request changes.
- Respond promptly to feedback.
- Once approved, the PR will be merged.

---

## Code of Conduct

Please read and follow our [Code of Conduct](CODE_OF_CONDUCT.md).

---

## License

By contributing, you agree that your contributions will be licensed under the Apache License 2.0, as defined in the `LICENSE` file.
