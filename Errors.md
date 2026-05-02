# Errors

All exceptions inherit from `APICoreError`.

## Exception Hierarchy

```
APICoreError (base)
├── ParseError
└── ValidationError
```

## `APICoreError`

Base exception for the library.

```python
from apicore.errors import APICoreError
```

## `ParseError`

Raised when the input document cannot be decoded (invalid JSON, YAML, or TOML syntax).

```python
from apicore.errors import ParseError
```

### Common Causes

- Malformed JSON syntax
- Invalid YAML structure
- TOML parsing errors
- Declaring `format="json"`, `"yaml"`, or `"toml"` for content that does not match that syntax

## `ValidationError`

Raised when the decoded document violates the APICORE schema (missing required fields, invalid values, type mismatches).

```python
from apicore.errors import ValidationError
```

### Common Causes

- Missing required fields (e.g. `friendly_name`, `link`, `func`)
- Invalid HTTP method
- Invalid URL format
- Type mismatches in parameters (e.g. non-integer `value` for `type: integer`)
- Invalid `APICORE_version` value
- Declared `APICORE_version` conflicting with a forced `version=` argument
- v1 documents containing v2-only fields (`configs`, `handlers`)
- Parameter reference `{{parameters.xxx}}` pointing to non-existent parameter
- Enabled parameters with an empty `friendly_name`
- Unsupported file suffix when format detection relies on the path
- `response.image.path` missing for URL responses

## Usage Pattern

```python
from apicore import load
from apicore.errors import APICoreError, ParseError, ValidationError

try:
    doc = load("config.api.yaml")
except ParseError as exc:
    print(f"Syntax error: {exc}")
except ValidationError as exc:
    print(f"Schema error: {exc}")
except APICoreError as exc:
    print(f"APICORE error: {exc}")
```
