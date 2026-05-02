# CLI

The package ships a `apicore-validate` command-line tool for validating APICORE configuration files.

## Usage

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
```
