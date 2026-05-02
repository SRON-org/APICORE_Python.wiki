# CLI

The package ships two desktop-facing tools:

- `apicore-validate` for validating a single APICORE file from the command line.
- `apicore-gui` for browsing and validating multiple APICORE files interactively.

## Validate Command

```bash
apicore-validate path/to/config.api.yaml
apicore-validate path/to/config.api.json --version v1
apicore-validate path/to/config.api.toml --format toml
```

## Options

| Option       | Short | Values              | Description                     |
|--------------|-------|---------------------|---------------------------------|
| `--version`  |       | `v1`, `v2`          | Force a specific APICORE version |
| `--format`   |       | `json`, `yaml`, `toml` | Override format detection    |
| `--help`     | `-h`  |                     | Show help message               |

## Exit Codes

| Code | Meaning                    |
|------|----------------------------|
| `0`  | File is valid              |
| `1`  | Validation failed          |

On success the command prints `Valid APICORE {version} file: {path}`.

## GUI Command

```bash
apicore-gui
```

The GUI supports these workflows:

- Add individual JSON, YAML, or TOML files.
- Add a whole folder and scan supported files recursively.
- Re-run validation for all queued files.
- Inspect parsed document metadata, parameters, response mappings, configs, handlers, and validation errors.

Use the GUI when you want human-readable inspection instead of a shell exit code.

## Programmatic Usage

```python
from apicore.cli import main

exit_code = main(["path/to/config.api.yaml", "--version", "v1"])
```

## Entry Point

Configured in `pyproject.toml`:

```toml
[project.scripts]
apicore-validate = "apicore.cli:main"
apicore-gui = "apicore.gui:main"
```
