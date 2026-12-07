# QBitBridge

QBitBridge is a Python framework for orchestrating hybrid workflows that combine CPU, GPU, and quantum-processing tasks on HPC systems. It uses Prefect for workflow orchestration and Dask for distributed and Slurm-backed execution. Shared event files coordinate work across processes. Integrations include Quantum Brilliance virtual QPUs, with additional QPU integrations such as AWS Braket and QuEra.

## Project setup and management

- Python 3.11 or newer is required (`pyproject.toml` sets `requires-python = ">=3.11"`).
- Install the package with `python -m pip install .`.
- For editable development with the development, test, and documentation tools, use `python -m pip install -e ".[dev]"`.
- Optional integrations have separate extras in `pyproject.toml`, including `braket`, `quera`, `qiskit`, and `cudaq`.
- Package metadata, dependencies, optional extras, and tool configuration are maintained in `pyproject.toml`.

## Project structure

- `qbitbridge/`: The installable Python package, including workflow, QPU integration, cluster, and utility modules.
- `workflow/`: Example cluster configurations, circuit and vQPU templates, and integration tests.
- `examples/`: Example Prefect workflows, Python tasks, remote backend configurations, and launch scripts.
- `scripts/`: Helper scripts for starting Prefect and its supporting services, plus cluster startup utilities.
- `docs/`: Sphinx documentation and related figures.
- `pyproject.toml`: Build configuration, package metadata, dependencies, and Python tooling settings.

## Coding conventions

- Follow the existing Python style: four-space indentation, Black formatting with a 120-character line length, and isort's Black profile.
- Keep code compatible with Python 3.11+, the minimum supported version, and follow the Ruff configuration in `pyproject.toml`.
- Use `snake_case` for modules, functions, and variables; use `CapWords` for classes. Add type hints to public interfaces and new non-trivial functions.
- Keep changes focused, preserve existing Prefect task/flow and asynchronous behavior, and avoid adding dependencies unless needed.
- Add or update focused tests for behavior changes. Keep tests aligned with the existing package and workflow test structure.

## Contributor workflow

- Start each change from `main` and work on a branch named `feature/<name>`.
- Use [Conventional Commits](https://www.conventionalcommits.org/) for commit messages, such as `feat: add workflow option` or `fix: handle missing config`.
- Stage only the changes related to the task so they are ready for review.
- Do not commit directly to `main`. Leave changes staged and uncommitted unless asked to commit.
- Do not push changes unless explicitly asked.
