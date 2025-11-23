# Development Container

A containerized development environment with Python, Node.js, and essential tools for a smooth development workflow.

## Features

- **Python 3.11** - Latest stable Python version
- **Node.js 24.x LTS** - For JavaScript/TypeScript development
- **UV Package Manager** - Fast Python package installer and resolver
- **Non-root User** - Secure development environment
- **Optimized for VSCode** - Pre-configured with essential extensions

## Included Tools

- **Python Tools**
  - UV package manager
  - Latest pip

- **Node.js Tools**
  - npm (comes with Node.js)

## Development Setup

The development container is pre-configured with the following VSCode extensions:
- Python (ms-python.python)
- Ruff (charliermarsh.ruff) - Fast Python linter and code formatter
- ESLint (dbaeumer.vscode-eslint) - JavaScript/TypeScript linting

## Environment Variables

- `PYTHONUNBUFFERED=1` - Ensures Python output is sent straight to terminal
- `PYTHONDONTWRITEBYTECODE=1` - Prevents creation of .pyc files
- `DEBIAN_FRONTEND=noninteractive` - Prevents interactive prompts during package installation

## Workspace

The working directory is set to `/workspace` with appropriate permissions for the non-root user.
