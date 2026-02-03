# Poetry Skill for Claude Code

A Claude Code skill for managing Python projects with Poetry. This skill enables Claude to generate production-ready Python project configurations, manage dependencies, configure virtual environments, and publish packages.

## Features

- **Complete dependency management**: Add, remove, update, and sync dependencies with groups
- **pyproject.toml generation**: Create and modify project configuration files following PEP 621 standards
- **Virtual environment handling**: Create, manage, and switch between Python environments
- **Package publishing**: Build and publish to PyPI or private repositories
- **Lock file management**: Ensure reproducible builds across environments
- **Pre-commit hooks**: Integrate Poetry validation into git workflows

## Installation

### 1. Clone or download this repository

```bash
git clone https://github.com/nealepetrillo/claude-skills-poetry.git
```

### 2. Add to your Claude Code skills

Copy the `.claude/skills/poetry` folder to your project's `.claude/skills/` directory:

```bash
# From your project root
mkdir -p .claude/skills
cp -r /path/to/claude-skills-poetry/.claude/skills/poetry .claude/skills/
```

Or add it globally to `~/.claude/skills/` for access in all projects:

```bash
mkdir -p ~/.claude/skills
cp -r /path/to/claude-skills-poetry/.claude/skills/poetry ~/.claude/skills/
```

## Usage

Once installed, invoke the skill in Claude Code by asking for Poetry-related tasks:

```
Create a new Python project with Poetry
```

```
Add pytest and black as dev dependencies
```

```
Generate a pyproject.toml for a FastAPI application
```

For explicit invocation, use:

```
/poetry Initialize a new library project with CI configuration
```

## What the Skill Provides

### Project Configuration (Automatically Applied)

- **PEP 621 compliant**: Uses standard `[project]` section for metadata
- **Proper build system**: Includes `poetry-core` as build backend
- **Dependency groups**: Organizes dev, test, and docs dependencies
- **Version constraints**: Recommends appropriate version specifiers

### Default Project Structure

```
my-project/
├── pyproject.toml          # Project configuration
├── poetry.lock             # Locked dependencies
├── README.md
├── src/
│   └── my_package/
│       └── __init__.py
└── tests/
    └── test_example.py
```

### Common Workflows

**New Project:**
```bash
poetry new my-project
cd my-project
poetry add requests click
poetry add pytest black --group dev
```

**Existing Project:**
```bash
poetry init
poetry add <dependencies>
poetry install
```

**Development:**
```bash
poetry install --with dev
poetry run pytest
poetry run black .
```

**Publishing:**
```bash
poetry version patch
poetry build
poetry publish
```

## Example Output

```toml
[build-system]
requires = ["poetry-core>=2.0.0,<3.0.0"]
build-backend = "poetry.core.masonry.api"

[project]
name = "my-package"
version = "0.1.0"
description = "A sample Python package"
readme = "README.md"
requires-python = ">=3.9"
license = "MIT"
authors = [
    { name = "Your Name", email = "you@example.com" }
]
dependencies = [
    "requests>=2.28.0",
    "click>=8.0.0",
]

[project.optional-dependencies]
dev = [
    "pytest>=7.0.0",
    "black>=23.0.0",
]

[project.scripts]
my-cli = "my_package.cli:main"
```

## Skill Structure

```
.claude/skills/poetry/
├── SKILL.md                    # Main skill definition
└── references/
    ├── pyproject-toml.md       # Complete pyproject.toml reference
    └── cli-reference.md        # All Poetry CLI commands
```

## Requirements

- Poetry 2.x (requires Python 3.9+)
- Claude Code CLI

## Installing Poetry

```bash
# Using pipx (Recommended)
pipx install poetry

# Official installer (Linux/macOS/WSL)
curl -sSL https://install.python-poetry.org | python3 -

# Official installer (Windows PowerShell)
(Invoke-WebRequest -Uri https://install.python-poetry.org -UseBasicParsing).Content | py -
```

## Resources

- [Poetry Documentation](https://python-poetry.org/docs/)
- [Poetry CLI Reference](https://python-poetry.org/docs/cli/)
- [pyproject.toml Specification](https://packaging.python.org/en/latest/guides/writing-pyproject-toml/)
- [PEP 621 - Project Metadata](https://peps.python.org/pep-0621/)
- [PEP 735 - Dependency Groups](https://peps.python.org/pep-0735/)

## License

MIT License - see [LICENSE](LICENSE) for details.
