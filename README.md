# mlproject

![PyPI version](https://img.shields.io/pypi/v/mlproject.svg)

This is the basic end to end ml project

* [GitHub](https://github.com/anuragchaudharytharu/mlproject/) | [PyPI](https://pypi.org/project/mlproject/) | [Documentation](https://anuragchaudharytharu.github.io/mlproject/)
* Created by [Anurag Chaudhary Tharu](https://audrey.feldroy.com/) | GitHub [@anuragchaudharytharu](https://github.com/anuragchaudharytharu) | PyPI [@anuragchaudharytharu](https://pypi.org/user/anuragchaudharytharu/)
* MIT License

## Features

* TODO

## Documentation

Documentation is built with [Zensical](https://zensical.org/) and deployed to GitHub Pages.

* **Live site:** https://anuragchaudharytharu.github.io/mlproject/
* **Preview locally:** `just docs-serve` (serves at http://localhost:8000)
* **Build:** `just docs-build`

API documentation is auto-generated from docstrings using [mkdocstrings](https://mkdocstrings.github.io/).

Docs deploy automatically on push to `main` via GitHub Actions. To enable this, go to your repo's Settings > Pages and set the source to **GitHub Actions**.

## Development

To set up for local development:

```bash
# Clone your fork
git clone git@github.com:your_username/mlproject.git
cd mlproject

# Install in editable mode with live updates
uv tool install --editable .
```

This installs the CLI globally but with live updates - any changes you make to the source code are immediately available when you run `mlproject`.

Run tests:

```bash
uv run pytest
```

Run quality checks (format, lint, type check, test):

```bash
just qa
```

## Author

mlproject was created in 2026 by Anurag Chaudhary Tharu.

Built with [Cookiecutter](https://github.com/cookiecutter/cookiecutter) and the [audreyfeldroy/cookiecutter-pypackage](https://github.com/audreyfeldroy/cookiecutter-pypackage) project template.
