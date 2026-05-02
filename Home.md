# APICORE Python

High-performance APICORE parser and validator for APICORE v1 and v2.

## Quick Links

- [[API Reference]]
- [[CLI]]
- [[Models]]
- [[Errors]]
- [[Changelog]]

## Installation

```bash
uv add APICORE_Python
```

or

```bash
pip install APICORE_Python
```

## Quick Start

```python
from apicore import __version__, load, loads

print(__version__)

document = load("example.api.yaml")
print(document.apicore_version)

inline = loads("""
friendly_name: Demo
link: https://api.example.com/v2/generate
func: POST
parameters:
	- name: api_key
		type: string
		friendly_name: API Key
		value: ''
response:
	image:
		content_type: URL
		path: data.output.url
""", format="yaml")
```

## About

A collaboration by [小树工作室 (Little Tree Studio)](https://github.com/Little-Tree-Studio) and [SR思锐团队 (SRInternet Studio)](https://github.com/SRInternet-Studio).
