# Scripts Guide

This document provides an overview of the scripts available in the Intelligent LLM Agent project.

## Development Scripts

### `setup_venv.bat`

Sets up a Python virtual environment for the project, installs dependencies, and creates a `.env` file if it doesn't exist.

```bash
setup_venv.bat
```

### `run_in_venv.bat`

Runs the application in the virtual environment.

```bash
run_in_venv.bat
```

### `run_all_tests.bat`

Runs all tests in the virtual environment, including project validation, linting checks, and unit tests.

```bash
run_all_tests.bat
```

### `run_tests.bat`

Runs unit tests for the project.

```bash
run_tests.bat
```

### `run_lint.bat`

Runs linting checks for the project using flake8, black, and isort.

```bash
run_lint.bat
```

### `format_code.bat`

Formats the code using black and isort.

```bash
format_code.bat
```

### `run_app.bat`

Runs the application locally.

```bash
run_app.bat
```

### `check_dependencies.py`

Checks the installed dependencies and their versions.

```bash
python check_dependencies.py
```

### `validate_project.py`

Validates the project structure, imports, and configuration.

```bash
python validate_project.py
```

## Deployment Scripts

### `deploy_from_venv.bat`

Deploys the application to AWS using Terraform from the virtual environment.

```bash
deploy_from_venv.bat
```

## Cleanup Scripts

### `clean_project.bat`

Cleans up the project by removing Python cache files, test cache files, build files, and Terraform cache files.

```bash
clean_project.bat
```

## Makefile

The project also includes a Makefile for Unix-based systems with the following targets:

- `make setup`: Sets up the development environment
- `make test`: Runs tests
- `make lint`: Runs linting checks
- `make format`: Formats the code
- `make clean`: Cleans up the project
- `make deploy`: Deploys to AWS

```bash
make setup
make test
make lint
make format
make clean
make deploy
```

## CI/CD

The project includes a GitHub Actions workflow for CI/CD in the `ci-cd/github-actions-workflow.yml` file. This workflow runs tests, linting checks, and deploys to AWS when code is pushed to the main branch.
