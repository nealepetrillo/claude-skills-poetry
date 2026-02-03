---
name: poetry
description: Manage Python projects with Poetry for dependency management, packaging, and publishing. Use when users want to create pyproject.toml files, add/remove dependencies, configure virtual environments, build packages, or publish to PyPI. Generates working configuration files and shell commands.
---

# Poetry Python Package Manager Skill

Manage Python projects using Poetry for dependency management, virtual environments, packaging, and publishing. Follow Python packaging standards (PEP 621, PEP 735) for maximum compatibility.

**Version**: Poetry 2.x | Requires: Python 3.9+

## Installation

```bash
# Using pipx (Recommended)
pipx install poetry

# Official installer (Linux/macOS/WSL)
curl -sSL https://install.python-poetry.org | python3 -

# Official installer (Windows PowerShell)
(Invoke-WebRequest -Uri https://install.python-poetry.org -UseBasicParsing).Content | py -
```

## Core Concepts

### Project Modes

**Package Mode (default):** For libraries and applications to be distributed.
- Requires `name` and `version` in pyproject.toml
- Creates distributable packages with `poetry build`

**Non-Package Mode:** For dependency management only.
```toml
[tool.poetry]
package-mode = false
```

### Virtual Environments

Poetry automatically creates isolated virtual environments:
```bash
poetry install              # Create/update venv and install deps
poetry run python script.py # Run command in venv
poetry env info             # Show venv information
poetry env use 3.11         # Switch Python version
```

## pyproject.toml Structure

### Minimal Configuration
```toml
[build-system]
requires = ["poetry-core>=2.0.0,<3.0.0"]
build-backend = "poetry.core.masonry.api"

[project]
name = "my-package"
version = "0.1.0"
description = "A Python package"
readme = "README.md"
requires-python = ">=3.9"
license = "MIT"
authors = [{ name = "Your Name", email = "you@example.com" }]
dependencies = [
    "requests>=2.28.0",
]

[project.optional-dependencies]
dev = ["pytest>=7.0", "black>=23.0"]
```

### Full Configuration
See `references/pyproject-toml.md` for complete reference.

## Dependency Management

### Adding Dependencies
```bash
poetry add requests                    # Add to main dependencies
poetry add "requests>=2.28.0"          # With version constraint
poetry add pytest --group test         # Add to test group
poetry add black --group dev           # Add to dev group
poetry add ./local-package             # Add local package
poetry add git+https://github.com/...  # Add from git
```

### Removing Dependencies
```bash
poetry remove requests
poetry remove pytest --group test
```

### Updating Dependencies
```bash
poetry update              # Update all
poetry update requests     # Update specific package
poetry lock               # Update lock file only
```

### Installing Dependencies
```bash
poetry install                    # Install all deps
poetry install --with dev,test    # Include optional groups
poetry install --without docs     # Exclude groups
poetry install --only main        # Only main deps
poetry install --no-root          # Skip project install
poetry sync                       # Sync exactly with lock file
```

## Version Constraints

| Syntax | Meaning | Example |
|--------|---------|---------|
| `>=1.2.3` | Greater or equal | `"requests>=2.28.0"` |
| `<2.0.0` | Less than | `"requests<3.0.0"` |
| `>=1.2,<2.0` | Range | `"requests>=2.28.0,<3.0.0"` |
| `==1.2.3` | Exact | `"requests==2.28.0"` |
| `~=1.2.3` | Compatible | `"requests~=2.28.0"` (>=2.28.0,<2.29.0) |

### Poetry-specific (tool.poetry only)
```toml
[tool.poetry.dependencies]
requests = "^2.28.0"   # Caret: >=2.28.0 <3.0.0
requests = "~2.28.0"   # Tilde: >=2.28.0 <2.29.0
```

## Dependency Groups

```toml
[project]
dependencies = ["requests>=2.28.0"]

[project.optional-dependencies]
dev = ["black>=23.0", "mypy>=1.0"]
test = ["pytest>=7.0", "pytest-cov>=4.0"]
docs = ["mkdocs>=1.5"]

# Or using Poetry format
[tool.poetry.group.dev.dependencies]
black = ">=23.0.0"

[tool.poetry.group.docs]
optional = true  # Must explicitly install with --with docs

[tool.poetry.group.docs.dependencies]
mkdocs = ">=1.5.0"
```

## Special Dependencies

### Git Dependencies
```toml
[tool.poetry.dependencies]
package = { git = "https://github.com/user/repo.git" }
package = { git = "https://github.com/user/repo.git", branch = "main" }
package = { git = "https://github.com/user/repo.git", tag = "v1.0.0" }
```

### Path Dependencies
```toml
[tool.poetry.dependencies]
local-pkg = { path = "../my-package", develop = true }
```

### Platform-specific
```toml
[project]
dependencies = [
    "pywin32>=300; sys_platform == 'win32'",
    "tomli>=2.0; python_version < '3.11'",
]
```

## Common Commands

| Command | Description |
|---------|-------------|
| `poetry new <name>` | Create new project |
| `poetry init` | Initialize in existing directory |
| `poetry install` | Install dependencies |
| `poetry add <pkg>` | Add dependency |
| `poetry remove <pkg>` | Remove dependency |
| `poetry update` | Update dependencies |
| `poetry show` | List packages |
| `poetry show --tree` | Dependency tree |
| `poetry run <cmd>` | Run in venv |
| `poetry build` | Build package |
| `poetry publish` | Publish to PyPI |
| `poetry lock` | Update lock file |
| `poetry check` | Validate pyproject.toml |
| `poetry version` | Show/bump version |

See `references/cli-reference.md` for complete CLI documentation.

## Building and Publishing

### Build Package
```bash
poetry build                # Build sdist and wheel
poetry build --format wheel # Only wheel
```

### Publish to PyPI
```bash
poetry config pypi-token.pypi <your-token>
poetry publish
poetry publish --build  # Build and publish
```

### Private Repository
```bash
poetry config repositories.private https://pypi.example.com/simple/
poetry config http-basic.private username password
poetry publish --repository private
```

## Environment Management

```bash
poetry env info              # Show environment info
poetry env list              # List all environments
poetry env use 3.11          # Use specific Python
poetry env remove python3.10 # Remove environment
poetry env remove --all      # Remove all environments
```

### Configuration
```bash
poetry config virtualenvs.in-project true  # Create .venv in project
poetry config virtualenvs.create false     # Disable auto-creation
```

## Pre-commit Hooks

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/python-poetry/poetry
    rev: '2.0.0'
    hooks:
      - id: poetry-check
      - id: poetry-lock
        args: ["--check"]
```

## Best Practices

1. **Commit poetry.lock** for applications (reproducible builds)
2. **Consider not committing poetry.lock** for libraries (let users resolve)
3. **Use dependency groups** to organize dev, test, docs dependencies
4. **Pin major versions** with `>=X.Y,<X+1` for stability
5. **Run `poetry check`** before commits to validate configuration
6. **Use `poetry sync`** in CI for exact reproducibility

## Resources

- Documentation: https://python-poetry.org/docs/
- CLI Reference: https://python-poetry.org/docs/cli/
- pyproject.toml: https://python-poetry.org/docs/pyproject/
- PEP 621: https://peps.python.org/pep-0621/

See `references/pyproject-toml.md` for complete pyproject.toml reference.
See `references/cli-reference.md` for all CLI commands.
