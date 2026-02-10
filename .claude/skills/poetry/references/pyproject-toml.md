# pyproject.toml Complete Reference

## Table of Contents

- [Overview](#overview)
- [Complete Example](#complete-example)
- [\[build-system\] Section](#build-system-section)
- [\[project\] Section (PEP 621)](#project-section-pep-621) — Required fields, metadata, readme, license, classifiers
- [Dependencies](#dependencies) — Version constraints, optional deps, environment markers
- [Entry Points](#entry-points) — Console scripts, GUI scripts, plugins
- [\[project.urls\]](#projecturls)
- [\[tool.poetry\] Section](#toolpoetry-section) — Package config, Poetry deps, groups, scripts, extras, plugins
- [Other Tool Configurations](#other-tool-configurations) — pytest, black, ruff, mypy, coverage
- [Version Constraint Reference](#version-constraint-reference)

## Overview

The `pyproject.toml` file is the standard configuration file for Python projects (PEP 518, PEP 621). Poetry uses this file for all project configuration.

## Complete Example

```toml
[build-system]
requires = ["poetry-core>=2.0.0,<3.0.0"]
build-backend = "poetry.core.masonry.api"

[project]
name = "my-package"
version = "1.0.0"
description = "A comprehensive Python package"
readme = "README.md"
requires-python = ">=3.9"
license = "MIT"
license-files = ["LICENSE*"]
authors = [
    { name = "Author Name", email = "author@example.com" }
]
maintainers = [
    { name = "Maintainer Name", email = "maintainer@example.com" }
]
keywords = ["python", "package", "example"]
classifiers = [
    "Development Status :: 4 - Beta",
    "Intended Audience :: Developers",
    "License :: OSI Approved :: MIT License",
    "Operating System :: OS Independent",
    "Programming Language :: Python :: 3",
    "Programming Language :: Python :: 3.9",
    "Programming Language :: Python :: 3.10",
    "Programming Language :: Python :: 3.11",
    "Programming Language :: Python :: 3.12",
    "Typing :: Typed",
]

dependencies = [
    "requests>=2.28.0,<3.0.0",
    "pydantic>=2.0.0",
    "click>=8.0.0",
]

[project.optional-dependencies]
dev = [
    "pytest>=7.0.0",
    "pytest-cov>=4.0.0",
    "black>=23.0.0",
    "mypy>=1.0.0",
    "ruff>=0.1.0",
]
docs = [
    "mkdocs>=1.5.0",
    "mkdocs-material>=9.0.0",
    "mkdocstrings[python]>=0.24.0",
]

[project.scripts]
my-cli = "my_package.cli:main"
my-tool = "my_package.tools:run"

[project.gui-scripts]
my-gui = "my_package.gui:main"

[project.entry-points."my_package.plugins"]
plugin1 = "my_package.plugins:Plugin1"
plugin2 = "my_package.plugins:Plugin2"

[project.urls]
Homepage = "https://example.com"
Documentation = "https://docs.example.com"
Repository = "https://github.com/user/my-package"
Issues = "https://github.com/user/my-package/issues"
Changelog = "https://github.com/user/my-package/blob/main/CHANGELOG.md"

# Poetry-specific configuration
[tool.poetry]
packages = [
    { include = "my_package", from = "src" }
]
include = ["CHANGELOG.md", "py.typed"]
exclude = ["tests/*", "docs/*"]

[tool.poetry.group.test.dependencies]
pytest = ">=7.0.0"
pytest-asyncio = ">=0.21.0"
httpx = ">=0.24.0"

[tool.poetry.group.lint]
optional = true

[tool.poetry.group.lint.dependencies]
ruff = ">=0.1.0"
mypy = ">=1.0.0"
```

## [build-system] Section

**Required for building packages.**

```toml
[build-system]
requires = ["poetry-core>=2.0.0,<3.0.0"]
build-backend = "poetry.core.masonry.api"
```

Other build backends:
- `setuptools`: `requires = ["setuptools>=77.0"]`
- `hatchling`: `requires = ["hatchling>=1.26"]`
- `flit-core`: `requires = ["flit_core>=3.12"]`

## [project] Section (PEP 621)

### Required Fields

| Field | Description |
|-------|-------------|
| `name` | Package name (lowercase, hyphens OK) |
| `version` | PEP 440 version string |

### Metadata Fields

| Field | Type | Description |
|-------|------|-------------|
| `description` | string | One-line summary |
| `readme` | string/table | Path to README or inline content |
| `requires-python` | string | Python version constraint |
| `license` | string | SPDX identifier |
| `license-files` | array | Glob patterns for license files |
| `authors` | array | List of {name, email} objects |
| `maintainers` | array | List of {name, email} objects |
| `keywords` | array | Search keywords |
| `classifiers` | array | PyPI trove classifiers |

### readme Formats

```toml
# Simple path
readme = "README.md"

# Multiple files
readme = { file = ["README.md", "HISTORY.md"], content-type = "text/markdown" }

# Inline content
readme = { text = "Package description", content-type = "text/plain" }
```

### License Options

```toml
# SPDX identifier
license = "MIT"
license = "Apache-2.0"
license = "GPL-3.0-or-later"
license = "BSD-3-Clause"

# Compound licenses
license = "MIT OR Apache-2.0"
license = "MIT AND CC-BY-4.0"

# Custom license
license = "LicenseRef-Proprietary"
license-files = ["LICENSE"]
```

### Common Classifiers

```toml
classifiers = [
    # Development Status
    "Development Status :: 1 - Planning",
    "Development Status :: 2 - Pre-Alpha",
    "Development Status :: 3 - Alpha",
    "Development Status :: 4 - Beta",
    "Development Status :: 5 - Production/Stable",
    "Development Status :: 6 - Mature",

    # Audience
    "Intended Audience :: Developers",
    "Intended Audience :: End Users/Desktop",
    "Intended Audience :: Science/Research",

    # License
    "License :: OSI Approved :: MIT License",
    "License :: OSI Approved :: Apache Software License",

    # Python versions
    "Programming Language :: Python :: 3",
    "Programming Language :: Python :: 3.9",
    "Programming Language :: Python :: 3.10",
    "Programming Language :: Python :: 3.11",
    "Programming Language :: Python :: 3.12",

    # Type hints
    "Typing :: Typed",

    # Framework
    "Framework :: FastAPI",
    "Framework :: Django",
    "Framework :: Flask",
]
```

## Dependencies

### [project.dependencies]

```toml
dependencies = [
    # Version constraints
    "requests>=2.28.0",
    "requests>=2.28.0,<3.0.0",
    "requests~=2.28.0",        # >=2.28.0, <2.29.0
    "requests==2.28.0",        # Exact

    # With extras
    "fastapi[all]>=0.100.0",
    "httpx[http2]>=0.24.0",

    # Environment markers
    "tomli>=2.0; python_version < '3.11'",
    "pywin32>=300; sys_platform == 'win32'",
    "uvloop>=0.17.0; sys_platform != 'win32'",

    # Complex markers
    "package>=1.0; python_version >= '3.10' and sys_platform == 'linux'",
]
```

### [project.optional-dependencies]

```toml
[project.optional-dependencies]
# Users install with: pip install package[dev]
dev = [
    "pytest>=7.0.0",
    "black>=23.0.0",
]

# Multiple extras
all = [
    "package[dev,docs,test]",  # Include other extras
]
```

### Environment Markers

| Marker | Example Values |
|--------|----------------|
| `python_version` | `'3.9'`, `'3.10'`, `'3.11'` |
| `python_full_version` | `'3.11.4'` |
| `sys_platform` | `'linux'`, `'darwin'`, `'win32'` |
| `platform_system` | `'Linux'`, `'Darwin'`, `'Windows'` |
| `platform_machine` | `'x86_64'`, `'arm64'` |
| `implementation_name` | `'cpython'`, `'pypy'` |
| `os_name` | `'posix'`, `'nt'` |

## Entry Points

### Console Scripts

```toml
[project.scripts]
# Format: command-name = "module.path:function"
my-cli = "my_package.cli:main"
my-tool = "my_package.tools:run"
```

### GUI Scripts (Windows)

```toml
[project.gui-scripts]
my-gui = "my_package.gui:main"
```

### Plugin Entry Points

```toml
[project.entry-points."group.name"]
plugin-name = "my_package.plugins:PluginClass"

# Examples
[project.entry-points."pytest11"]
my_plugin = "my_package.pytest_plugin"

[project.entry-points."flask.commands"]
my_command = "my_package.flask:cli"
```

## [project.urls]

```toml
[project.urls]
Homepage = "https://example.com"
Documentation = "https://docs.example.com"
Repository = "https://github.com/user/repo"
Issues = "https://github.com/user/repo/issues"
Changelog = "https://github.com/user/repo/blob/main/CHANGELOG.md"
Funding = "https://github.com/sponsors/user"
```

## [tool.poetry] Section

### Package Configuration

```toml
[tool.poetry]
# Disable package mode (dependency management only)
package-mode = false

# Specify packages to include
packages = [
    { include = "my_package" },
    { include = "my_package", from = "src" },
    { include = "scripts", format = "sdist" },
]

# Include/exclude files
include = ["CHANGELOG.md", "py.typed", "data/*.json"]
exclude = ["tests/*", "docs/*", "*.pyc"]
```

### Poetry Dependencies (Alternative Format)

```toml
[tool.poetry.dependencies]
python = ">=3.9"
requests = "^2.28.0"        # Caret: >=2.28.0 <3.0.0
click = "~8.0.0"            # Tilde: >=8.0.0 <8.1.0

# Complex dependencies
package = { version = ">=1.0", python = ">=3.10" }
package = { version = ">=1.0", markers = "sys_platform == 'linux'" }
package = { version = ">=1.0", extras = ["feature1", "feature2"] }

# Git dependencies
package = { git = "https://github.com/user/repo.git" }
package = { git = "https://github.com/user/repo.git", branch = "main" }
package = { git = "https://github.com/user/repo.git", tag = "v1.0.0" }
package = { git = "https://github.com/user/repo.git", rev = "abc123" }

# Path dependencies
package = { path = "../local-package" }
package = { path = "../local-package", develop = true }

# URL dependencies
package = { url = "https://example.com/package-1.0.0.tar.gz" }
```

### Dependency Groups

```toml
# Non-optional group (installed by default)
[tool.poetry.group.dev.dependencies]
pytest = ">=7.0.0"
black = ">=23.0.0"

# Optional group (install with --with docs)
[tool.poetry.group.docs]
optional = true

[tool.poetry.group.docs.dependencies]
mkdocs = ">=1.5.0"
```

### Scripts

```toml
[tool.poetry.scripts]
my-cli = "my_package.cli:main"

# Or with callable
my-cli = { callable = "my_package.cli:main" }

# Reference a script file
my-script = { reference = "scripts/run.py", type = "file" }
```

### Extras

```toml
[tool.poetry.extras]
mysql = ["mysqlclient"]
postgresql = ["psycopg2"]
all = ["mysqlclient", "psycopg2"]
```

### Plugins and Build Requirements

```toml
[tool.poetry]
requires-plugins = ["poetry-plugin-export>=1.0"]
requires-poetry = ">=2.0"
```

## Other Tool Configurations

### pytest

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
python_files = ["test_*.py"]
python_functions = ["test_*"]
addopts = "-v --cov=my_package --cov-report=term-missing"
```

### black

```toml
[tool.black]
line-length = 88
target-version = ["py39", "py310", "py311"]
include = '\.pyi?$'
exclude = '''
/(
    \.git
    | \.venv
    | build
    | dist
)/
'''
```

### ruff

```toml
[tool.ruff]
line-length = 88
target-version = "py39"

[tool.ruff.lint]
select = ["E", "F", "I", "N", "W", "UP"]
ignore = ["E501"]

[tool.ruff.lint.isort]
known-first-party = ["my_package"]
```

### mypy

```toml
[tool.mypy]
python_version = "3.9"
strict = true
warn_return_any = true
warn_unused_configs = true
exclude = ["tests/", "docs/"]

[[tool.mypy.overrides]]
module = "third_party.*"
ignore_missing_imports = true
```

### coverage

```toml
[tool.coverage.run]
source = ["my_package"]
branch = true
omit = ["*/tests/*", "*/__main__.py"]

[tool.coverage.report]
exclude_lines = [
    "pragma: no cover",
    "if TYPE_CHECKING:",
    "if __name__ == .__main__.:",
]
```

## Version Constraint Reference

| Constraint | Meaning | Example |
|------------|---------|---------|
| `>=X.Y.Z` | Greater or equal | `>=2.28.0` |
| `>X.Y.Z` | Greater than | `>2.28.0` |
| `<X.Y.Z` | Less than | `<3.0.0` |
| `<=X.Y.Z` | Less or equal | `<=2.99.0` |
| `==X.Y.Z` | Exact match | `==2.28.0` |
| `!=X.Y.Z` | Not equal | `!=2.28.1` |
| `~=X.Y.Z` | Compatible (PEP 440) | `~=2.28.0` = `>=2.28.0,<2.29.0` |
| `^X.Y.Z` | Caret (Poetry) | `^2.28.0` = `>=2.28.0,<3.0.0` |
| `~X.Y.Z` | Tilde (Poetry) | `~2.28.0` = `>=2.28.0,<2.29.0` |
| `*` | Any version | `*` |
| `X.*` | Major match | `2.*` = `>=2.0.0,<3.0.0` |
