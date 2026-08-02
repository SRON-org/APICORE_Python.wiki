
## Processing Pipeline

1. `load()` reads bytes and infers the serialization format.
2. `loads()` decodes JSON, YAML, or TOML.
3. `parse()` detects the APICORE version and validates the decoded mapping.
4. A typed `V1Document` or `V2Document` is returned.

## Defaults

- Missing `APICORE_version`: APICORE 2.0 unless a v2.1-only field or localized value is detected.
- Missing parameter `enable`: `true`.
- Missing parameter `required`: `true`.
- Missing request body type: `json`.
- Missing request timeout: `30000` ms.
- Missing retry count: `3`.
- Missing retry delay: `10000` ms.
- Missing rate-limit unit: `min`.

## HTTP And URLs

Methods must be uppercase. APICORE 2.1 accepts GET, POST, PUT, DELETE, HEAD, PATCH, and OPTIONS. APICORE 1.0 and 2.0 retain the complete standard method set accepted by earlier package versions, including CONNECT and TRACE. URLs must be absolute HTTP or HTTPS URLs.

APICORE 2.1 permits `{{parameters.name}}` interpolation in the root link path or query. Polling `check_link` values instead permit `{{response.name}}`, because those values come from the initial response. Mixing the two interpolation scopes is rejected. Interpolation in the scheme, user information, hostname, port, or fragment is rejected. Placeholders must use valid identifier names, and referenced root-link parameters must exist.

## Parameters

POST, PUT, PATCH, DELETE, and OPTIONS parameters require a non-empty name. GET and HEAD may use unnamed path values. Standard values are type checked; unknown custom types preserve their additional fields in `Parameter.extra`.

Integer and number bounds must be ordered. Lists require `split_str`. `placeholder` and `text_secret` apply only to strings.

## Enums

APICORE 2.0 and earlier use a list-valued `value` and matching `friendly_value`. APICORE 2.1 uses `options` plus one scalar selected `value`; `friendly_options`, when present, must have the same length. Membership comparisons are type-sensitive.

## Internationalization

APICORE 2.1 UI fields accept a plain string or a non-empty language mapping. Locale keys must use `xx` or `xx-XX`, such as `en` or `zh-CN`.

## Request Bodies And Polling

APICORE 2.1 body types are `json`, `form-data`, `x-www-form-urlencoded`, and `raw`. The APICORE schema does not constrain `body_template` to an object: decoded mappings, arrays, strings, numbers, booleans, and null values are preserved as supplied.

Polling requires positive interval and timeout values, an absolute check URL, status path, and success value. `failed_value` is optional.

## Handlers

APICORE 2.1 handler keys must be `default` or exactly three digits from 100 through 599; leading-zero forms such as `0200` are rejected. APICORE 2.0 retains its legacy digit-string behavior. YAML integer keys are normalized to strings, and normalization collisions are rejected.

Actions enforce their companion fields: browser requires `link`, run requires `script`, retry requires count and delay, and message-producing actions require a message.

## Responses

APICORE 2.1 requires `media` or legacy `image`. If both are present, `media` is preferred. Older versions may also contain `others`-only response mappings for compatibility.

URL content requires a non-empty extraction path. Binary content may use an empty path.

## Unknown Fields

Unknown parameter fields are preserved in `Parameter.extra`. Unknown v2 root fields are preserved in `V2Document.extra`. Unknown fields in other nested structures are not currently retained.

Validation errors use JSON-style locations such as `$.parameters[2].value` to identify the invalid field.
