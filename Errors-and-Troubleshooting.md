# Errors And Troubleshooting

## Error Types

### `ParseError`

Raised when JSON, YAML, or TOML syntax cannot be decoded.

### `ValidationError`

Raised after decoding when the document violates APICORE requirements. Messages commonly include paths such as `$.parameters[1].options`.

### `APICoreError`

Base class for package-defined parse and validation errors.

### Filesystem Errors

`load()` and `validate()` allow `FileNotFoundError`, `PermissionError`, and other `OSError` subclasses to propagate. Catch them separately from `APICoreError`.

## Common Problems

### Cannot Infer Format

Use a `.json`, `.yaml`, `.yml`, or `.toml` extension, or pass `format=` explicitly.

### Version Conflict

The `version=` argument conflicts with `APICORE_version` in the document. Remove the override or select the declared version.

### V2.1 Field Rejected

The document explicitly declares 1.0 or 2.0 but contains a v2.1-only field. Update `APICORE_version` after migrating the complete document, or remove the newer field.

### Unknown Parameter Reference

A `{{parameters.name}}` template references a parameter that is not declared with that name.

### Invalid Locale

Use locale keys in `xx` or `xx-XX` form. For example, use `en` or `en-US`, not `en-us`.

### CLI Command Not Found

The published package intentionally installs no CLI command. Clone the repository and run `uv run python tools/cli.py`.

### GUI Does Not Start On Linux

Install your distribution's Tkinter package, commonly `python3-tk`, then run the repository tool again.
