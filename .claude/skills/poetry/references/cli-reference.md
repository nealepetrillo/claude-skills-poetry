# Poetry CLI Complete Reference

## Table of Contents

- [Global Options](#global-options)
- [Project Initialization](#project-initialization) — `new`, `init`
- [Dependency Management](#dependency-management) — `add`, `remove`, `update`, `lock`
- [Installation](#installation) — `install`, `sync`
- [Package Information](#package-information) — `show`, `search`
- [Build & Publish](#build--publish) — `build`, `publish`
- [Environment Management](#environment-management) — `env`, `run`, `shell`
- [Configuration](#configuration) — `config`, `source`
- [Utilities](#utilities) — `check`, `version`, `about`, `list`, `help`
- [Cache Management](#cache-management) — `cache`
- [Debug Tools](#debug-tools) — `debug`
- [Self Management](#self-management) — `self`
- [Environment Variables](#environment-variables)

## Global Options

Available with all commands:

| Option | Description |
|--------|-------------|
| `-v`, `-vv`, `-vvv` | Increase verbosity |
| `-q, --quiet` | Suppress output |
| `-n, --no-interaction` | Non-interactive mode |
| `-h, --help` | Show help |
| `-V, --version` | Show version |
| `--ansi` / `--no-ansi` | Force/disable ANSI output |
| `--no-plugins` | Disable plugins |
| `--no-cache` | Disable caching |
| `-C, --directory <dir>` | Set working directory |
| `-P, --project <dir>` | Set project directory |

---

## Project Initialization

### poetry new

Create a new Poetry project.

```bash
poetry new my-package
poetry new my-package --name package-name    # Different package name
poetry new --flat my-package                 # No src/ directory
poetry new --src my-package                  # Use src/ layout
poetry new -i my-package                     # Interactive mode
```

**Options:**
- `--name <name>` - Package name (if different from directory)
- `--flat` - Do not create subdirectory for package
- `--src` - Use src/ layout
- `-i, --interactive` - Interactive mode
- `--readme <format>` - README format (md, rst)
- `--description <desc>` - Package description
- `--author <author>` - Author name
- `--python <version>` - Python version constraint
- `--dependency <dep>` - Add dependency
- `--dev-dependency <dep>` - Add dev dependency

### poetry init

Initialize Poetry in existing directory.

```bash
poetry init
poetry init -n                 # Non-interactive with defaults
poetry init --name my-package  # Specify name
```

**Options:**
- `--name <name>` - Package name
- `--description <desc>` - Description
- `--author <author>` - Author
- `--python <version>` - Python constraint
- `--dependency <dep>` - Add dependency
- `--dev-dependency <dep>` - Add dev dependency

---

## Dependency Management

### poetry add

Add dependencies to project.

```bash
# Basic usage
poetry add requests
poetry add requests pendulum              # Multiple packages
poetry add "requests>=2.28.0"             # With constraint
poetry add "requests>=2.28.0,<3.0.0"      # Range constraint

# Version specifiers
poetry add requests@latest                # Latest version
poetry add requests@^2.28.0               # Caret constraint
poetry add requests@~2.28.0               # Tilde constraint

# Dependency groups
poetry add pytest --group test
poetry add black --group dev
poetry add mkdocs --group docs
poetry add sphinx -G docs                 # Short form

# Development dependencies (shorthand for --group dev)
poetry add pytest --dev
poetry add pytest -D

# Extras
poetry add "fastapi[all]"
poetry add "httpx[http2,socks]"

# From Git
poetry add git+https://github.com/user/repo.git
poetry add git+https://github.com/user/repo.git#branch=main
poetry add git+https://github.com/user/repo.git#tag=v1.0.0
poetry add git+https://github.com/user/repo.git#rev=abc123
poetry add git+ssh://git@github.com/user/repo.git

# From path
poetry add ./path/to/package
poetry add ../sibling-package
poetry add --editable ./path/to/package   # Editable install

# From URL
poetry add https://example.com/package-1.0.0.tar.gz

# Options
poetry add requests --dry-run             # Preview without installing
poetry add requests --lock                # Only update lock file
poetry add requests --optional            # Add as optional dependency
poetry add requests --python ">=3.10"     # Python constraint
poetry add requests --platform linux      # Platform constraint
poetry add requests --source private      # From specific source
poetry add requests --allow-prereleases   # Allow pre-releases
```

**Options:**
- `-G, --group <group>` - Dependency group
- `-D, --dev` - Add to dev group
- `-e, --editable` - Editable install
- `-E, --extras <extras>` - Package extras
- `--optional` - Mark as optional
- `--python <constraint>` - Python version constraint
- `--platform <platform>` - Platform constraint
- `--markers <markers>` - PEP 508 markers
- `--source <source>` - Package source
- `--allow-prereleases` - Allow pre-release versions
- `--dry-run` - Preview without changes
- `--lock` - Only update lock file

### poetry remove

Remove dependencies.

```bash
poetry remove requests
poetry remove pytest --group test
poetry remove black -G dev
poetry remove sphinx --dev

poetry remove requests --dry-run          # Preview
poetry remove requests --lock             # Only update lock
```

**Options:**
- `-G, --group <group>` - From specific group
- `-D, --dev` - From dev group
- `--dry-run` - Preview without changes
- `--lock` - Only update lock file

### poetry update

Update dependencies to latest versions.

```bash
poetry update                             # Update all
poetry update requests                    # Update specific
poetry update requests click              # Update multiple

poetry update --dry-run                   # Preview
poetry update --lock                      # Only update lock
poetry update --sync                      # Sync environment after

poetry update --with docs                 # Include optional group
poetry update --without test              # Exclude group
poetry update --only main                 # Only main deps
```

**Options:**
- `--without <groups>` - Exclude groups
- `--with <groups>` - Include optional groups
- `--only <groups>` - Only specific groups
- `--dry-run` - Preview without changes
- `--lock` - Only update lock file
- `--sync` - Sync environment

### poetry lock

Generate/update lock file without installing.

```bash
poetry lock
poetry lock --regenerate                  # Full regeneration
poetry lock --no-update                   # Don't update versions
poetry lock --check                       # Check if lock is current
```

**Options:**
- `--regenerate` - Regenerate from scratch
- `--no-update` - Don't update package versions
- `--check` - Verify lock file is current

---

## Installation

### poetry install

Install project dependencies.

```bash
poetry install                            # Install all deps
poetry install --no-root                  # Skip project install
poetry install --only-root                # Only install project

# Group selection
poetry install --with dev,test            # Include optional groups
poetry install --without docs             # Exclude groups
poetry install --only main                # Only main dependencies
poetry install --only dev                 # Only dev group
poetry install --all-groups               # All groups

# Extras
poetry install --extras "mysql postgres"
poetry install -E mysql -E postgres
poetry install --all-extras

# Options
poetry install --dry-run                  # Preview
poetry install --sync                     # Sync exactly with lock
poetry install --compile                  # Compile bytecode
poetry install --no-directory             # Don't install directory deps
```

**Options:**
- `--without <groups>` - Exclude groups
- `--with <groups>` - Include optional groups
- `--only <groups>` - Only specific groups
- `--no-root` - Don't install project
- `--only-root` - Only install project
- `--all-groups` - Install all groups
- `-E, --extras <extras>` - Install extras
- `--all-extras` - Install all extras
- `--sync` - Sync with lock file
- `--compile` - Compile Python bytecode
- `--no-directory` - Skip directory dependencies
- `--dry-run` - Preview without installing

### poetry sync

Sync environment exactly with lock file.

```bash
poetry sync                               # Sync all
poetry sync --with docs                   # Include optional
poetry sync --without dev                 # Exclude group
poetry sync --only main                   # Only main deps
poetry sync --all-extras                  # Include all extras
poetry sync --compile                     # Compile bytecode
poetry sync --dry-run                     # Preview
```

---

## Package Information

### poetry show

Display package information.

```bash
poetry show                               # List all packages
poetry show requests                      # Show package details
poetry show requests --all                # Show all versions

# Display options
poetry show --tree                        # Dependency tree
poetry show --latest                      # Show latest versions
poetry show --outdated                    # Show outdated packages
poetry show --top-level                   # Only direct deps
poetry show -T                            # Short for --top-level

# Filtering
poetry show --without dev                 # Exclude groups
poetry show --with docs                   # Include optional
poetry show --only main                   # Only main deps

# Why is package installed?
poetry show --why requests                # Show reverse deps

# Output formats
poetry show --format json                 # JSON output
poetry show --no-truncate                 # Full output
```

**Options:**
- `--without <groups>` - Exclude groups
- `--with <groups>` - Include optional groups
- `--only <groups>` - Only specific groups
- `--tree` - Show as tree
- `-l, --latest` - Show latest versions
- `-o, --outdated` - Only outdated packages
- `-a, --all` - Show all versions
- `-T, --top-level` - Only direct dependencies
- `--why` - Show why package is installed
- `-f, --format <format>` - Output format
- `--no-truncate` - Don't truncate output

### poetry search

Search for packages (limited due to PyPI restrictions).

```bash
poetry search requests
```

---

## Build & Publish

### poetry build

Build distribution packages.

```bash
poetry build                              # Build sdist and wheel
poetry build --format wheel               # Only wheel
poetry build --format sdist               # Only source dist
poetry build --clean                      # Clean before build
poetry build -o dist/                     # Custom output dir
```

**Options:**
- `-f, --format <format>` - Build format (wheel, sdist)
- `--clean` - Clean output before building
- `-o, --output <dir>` - Output directory
- `-l, --local-version <suffix>` - Add local version suffix
- `-c, --config-settings <key=value>` - Backend config

### poetry publish

Publish to package repository.

```bash
poetry publish                            # Publish to PyPI
poetry publish --build                    # Build then publish
poetry publish --dry-run                  # Preview

# Authentication
poetry publish -u username -p password
poetry publish --cert /path/to/cert
poetry publish --client-cert /path/to/client.pem

# Custom repository
poetry publish -r private
poetry publish --repository private

# Skip existing
poetry publish --skip-existing            # Don't fail if exists
```

**Options:**
- `-r, --repository <name>` - Target repository
- `-u, --username <user>` - Username
- `-p, --password <pass>` - Password
- `--cert <path>` - CA certificate
- `--client-cert <path>` - Client certificate
- `--dist-dir <dir>` - Distribution directory
- `--build` - Build before publishing
- `--dry-run` - Preview without publishing
- `--skip-existing` - Skip existing versions

---

## Environment Management

### poetry env

Manage virtual environments.

```bash
# Show environment info
poetry env info
poetry env info --path                    # Only path
poetry env info -p                        # Short form
poetry env info --executable              # Python executable
poetry env info -e                        # Short form

# List environments
poetry env list
poetry env list --full-path               # Show full paths

# Use specific Python
poetry env use python3.11
poetry env use 3.11
poetry env use /usr/bin/python3.11
poetry env use system                     # Revert to default

# Remove environments
poetry env remove python3.10
poetry env remove 3.10
poetry env remove my-project-py3.10
poetry env remove --all                   # Remove all

# Activate (get activation command)
poetry env activate                       # Show activation command
eval $(poetry env activate)               # Bash/Zsh
eval (poetry env activate)                # Fish
```

### poetry run

Run command in virtual environment.

```bash
poetry run python script.py
poetry run pytest
poetry run python -c "print('hello')"
poetry run my-cli-command
```

### poetry shell (plugin)

Activate shell in environment (requires poetry-plugin-shell).

```bash
poetry self add poetry-plugin-shell
poetry shell
```

---

## Configuration

### poetry config

Manage configuration.

```bash
# List all settings
poetry config --list

# Get specific setting
poetry config virtualenvs.in-project

# Set settings
poetry config virtualenvs.in-project true
poetry config virtualenvs.create false
poetry config virtualenvs.path /path/to/venvs
poetry config installer.parallel true
poetry config installer.max-workers 4

# Unset setting
poetry config virtualenvs.in-project --unset

# Local project settings
poetry config --local virtualenvs.in-project true

# Repository configuration
poetry config repositories.private https://pypi.example.com/simple/

# Credentials
poetry config http-basic.private username password
poetry config pypi-token.pypi pypi-xxx-token
poetry config pypi-token.private token-xxx

# Certificates
poetry config certificates.private.cert /path/to/ca.pem
poetry config certificates.private.client-cert /path/to/client.pem

# Migration
poetry config --migrate                   # Migrate deprecated settings
```

**Key Settings:**
- `virtualenvs.create` - Auto-create venvs (default: true)
- `virtualenvs.in-project` - Create .venv in project (default: null)
- `virtualenvs.path` - Custom venv location
- `virtualenvs.prompt` - Shell prompt format
- `installer.parallel` - Parallel installation (default: true)
- `installer.max-workers` - Worker threads

### poetry source

Manage package sources.

```bash
# Add source
poetry source add private https://pypi.example.com/simple/
poetry source add --priority=supplemental private https://...
poetry source add --priority=explicit private https://...

# Show sources
poetry source show
poetry source show private

# Remove source
poetry source remove private
```

**Priorities:**
- `primary` - Searched first, replaces PyPI if any primary exists
- `supplemental` - Searched if primary yields nothing
- `explicit` - Only for packages that specify this source

---

## Utilities

### poetry check

Validate pyproject.toml.

```bash
poetry check                              # Validate config
poetry check --lock                       # Also check lock file
poetry check --strict                     # Fail on warnings
```

### poetry version

Show or update version.

```bash
poetry version                            # Show current version
poetry version --short                    # Only version number

# Bump version
poetry version patch                      # 1.0.0 -> 1.0.1
poetry version minor                      # 1.0.0 -> 1.1.0
poetry version major                      # 1.0.0 -> 2.0.0
poetry version prepatch                   # 1.0.0 -> 1.0.1a0
poetry version preminor                   # 1.0.0 -> 1.1.0a0
poetry version premajor                   # 1.0.0 -> 2.0.0a0
poetry version prerelease                 # 1.0.0a0 -> 1.0.0a1
poetry version 2.0.0                      # Set specific version

poetry version --dry-run patch            # Preview
poetry version --next-phase               # Move to next phase
```

### poetry about

Show Poetry information.

```bash
poetry about
```

### poetry list

List available commands.

```bash
poetry list
```

### poetry help

Show help.

```bash
poetry help
poetry help install
poetry help add
```

---

## Cache Management

### poetry cache

Manage Poetry caches.

```bash
# List caches
poetry cache list

# Clear cache
poetry cache clear --all                  # Clear all
poetry cache clear PyPI --all             # Clear specific
poetry cache clear pypi:requests:2.28.0   # Clear specific version
```

---

## Debug Tools

### poetry debug

Debug utilities.

```bash
poetry debug info                         # System information
poetry debug resolve                      # Debug resolution
poetry debug tags                         # Show packaging tags
```

---

## Self Management

### poetry self

Manage Poetry installation.

```bash
# Update Poetry
poetry self update
poetry self update --preview              # Include pre-releases
poetry self update --dry-run              # Preview

# Install plugins
poetry self add poetry-plugin-export
poetry self add poetry-plugin-shell

# Remove plugins
poetry self remove poetry-plugin-export

# Show installed
poetry self show
poetry self show --addons                 # Only addons
poetry self show plugins                  # List plugins
poetry self show --tree                   # Dependency tree
poetry self show --outdated               # Outdated packages

# Sync runtime environment
poetry self sync
poetry self lock                          # Lock self dependencies
```

---

## Environment Variables

| Variable | Description |
|----------|-------------|
| `POETRY_HOME` | Poetry installation directory |
| `POETRY_CONFIG_DIR` | Configuration directory |
| `POETRY_DATA_DIR` | Data directory |
| `POETRY_CACHE_DIR` | Cache directory |
| `POETRY_VIRTUALENVS_CREATE` | Auto-create venvs |
| `POETRY_VIRTUALENVS_IN_PROJECT` | Create .venv in project |
| `POETRY_VIRTUALENVS_PATH` | Custom venv location |
| `POETRY_INSTALLER_PARALLEL` | Parallel installation |
| `POETRY_INSTALLER_MAX_WORKERS` | Worker threads |
| `POETRY_HTTP_BASIC_<NAME>_USERNAME` | HTTP auth username |
| `POETRY_HTTP_BASIC_<NAME>_PASSWORD` | HTTP auth password |
| `POETRY_PYPI_TOKEN_<NAME>` | PyPI token |
