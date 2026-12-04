# dotenv-key-audit

**Catch missing configuration keys before they break your app.**

`dotenv-key-audit` is a small, dependency-free Python library and command-line tool that compares a project's `.env.example` against a local `.env` file. It reports configuration drift using variable names and line numbers, not variable values.

Python 3.10+ · MIT · Local execution · Early-stage project (v0.1.0)

## Why use it?

A developer adds a new environment variable. Another developer updates the code but forgets to update their local configuration. The application fails at startup. A simple check can catch this earlier.

- Detect missing, empty, unexpected and duplicate keys.
- Allow explicitly optional or intentionally empty keys.
- Fail CI on unexpected keys with `--strict`.
- Produce deterministic JSON for scripts and automation.
- No runtime dependencies, network requests or telemetry.
- Importable Python API for existing tools.

This is a key inventory checker, not a full dotenv interpreter, secret scanner, or configuration type validator. It does not modify either file.

## Installation

From the repository directory (Python 3.10 or later):

```bash
python -m pip install .
```

For development, use `python -m pip install -e .` instead. A PyPI release is not assumed to exist yet.

## Quick start

Given `.env.example`:

```dotenv
DATABASE_URL=
API_TOKEN=
PORT=8080
```

and a local `.env` (synthetic example):

```dotenv
DATABASE_URL=sqlite:///demo.db
PORT=
DEBUG=true
```

Run:

```bash
dotenv-key-audit
```

Output:

```text
ERROR   missing         template:2 API_TOKEN
ERROR   empty           actual:2 PORT
WARNING unexpected      actual:3 DEBUG
FAIL: 2 error(s), 1 warning(s)
```

Use the included synthetic fixtures for a successful demonstration:

```bash
dotenv-key-audit --template examples/template.env.example --actual examples/local.env.example --strict
```

The tool is also available as `python -m dotenv_key_audit`.

## Command-line options

| Option | Meaning |
| --- | --- |
| `--template PATH` | Reference file, defaults to `.env.example`. |
| `--actual PATH` | Local file, defaults to `.env`. |
| `--optional KEY` | Permit a declared key to be absent; repeat for more keys. |
| `--allow-empty KEY` | Permit a declared key to be empty; repeat for more keys. |
| `--strict` | Treat unexpected keys as errors rather than warnings. |
| `--json` | Emit a machine-readable report. |

A key can be both optional and allowed to be empty. Template values are ignored, including placeholder values. Blank template values do not automatically make a key optional. Option names must be present in the template. Keys are case-sensitive.

### Exit codes

| Code | Meaning |
| --- | --- |
| `0` | Valid configuration, possibly with warnings. |
| `1` | Missing/empty required keys or unexpected keys in strict mode. |
| `2` | Unreadable/invalid input, duplicate keys, malformed options or CLI usage error. |

### JSON output

```json
{
  "ok": false,
  "exit_code": 1,
  "findings": [
    {"code": "missing", "level": "error", "source": "template", "key": "API_TOKEN", "line": 2}
  ]
}
```

`source` is `template`, `actual` or `options`. `key` and `line` can be `null`. Finding codes are `missing`, `empty`, `unexpected`, `duplicate`, `syntax`, `invalid_option`, `unknown_option` and `read_error`. Parse failures stop the comparison rather than presenting a potentially misleading list of missing keys. Ordinary CLI usage errors (e.g. unknown flags) are produced by argparse and are not JSON reports.

## Python API

```python
from dotenv_key_audit import audit

report = audit(
    "API_TOKEN=\nPORT=\nDEBUG=\n",
    "API_TOKEN=example-only\nPORT=8080\n",
    optional=["DEBUG"],
    strict=True,
)
assert report.ok
print(report.as_dict())
```

The `audit()` function accepts dotenv **text**, not paths. Use `parse(text)` to retrieve only key metadata (`Entry.line`, `Entry.nonempty`) plus parse findings. Neither function returns parsed values. `Report`, `Finding` and `Entry` are frozen dataclasses. Finding order is deterministic for the same input and option order.

## Supported syntax and limitations

The parser deliberately implements a small, documented subset of dotenv syntax:

- One `KEY=VALUE` assignment per line; optional `export` prefix.
- ASCII identifiers (`A-Z`, `a-z`, digits after the first character, and underscores).
- Blank lines, comments, whitespace around `=`, UTF-8 files with or without a BOM.
- Single- and double-quoted literals, escaped characters within quoted literals, and trailing comments. For unquoted values, `#` begins a comment only after horizontal whitespace.
- An empty literal (`KEY=`, `KEY=""`, `KEY=''`, or only unquoted whitespace) is empty. Quoted spaces, `0`, `false` and unexpanded `${VAR}` are treated as nonempty.
- No multi-line values, bare keys, shell evaluation, interpolation, escape decoding, value-type validation or merge with process environment variables.

Different dotenv implementations have different rules. Use this checker alongside your actual configuration loader, not as a replacement. Reports omit assignment values but do include key names; do not put secrets in key names. See [SECURITY.md](SECURITY.md) for the threat model.

## CI integration

The repository includes GitHub Actions for tests on Linux and Windows, across Python 3.10–3.13, plus package builds and metadata checks. To integrate this tool into another repository after installing it:

```bash
dotenv-key-audit --template .env.example --actual path/to/synthetic.env --strict --json
```

Use generated or synthetic configuration in CI. Never commit a real `.env` or credentials merely to make a test pass.

## Development

```bash
python -m pip install -e .
python -m unittest discover -s tests -v
```

To build release archives:

```bash
python -m pip install build twine
python -m build
python -m twine check dist/*
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to propose improvements and [CHANGELOG.md](CHANGELOG.md) for release history.

## Roadmap

- Evaluate additional dotenv syntax with real-world fixtures.
- Add integration examples for pre-commit and popular application frameworks.
- Refine the public API based on developer feedback.

These are planned improvements, not shipped features. Issues and contributions are welcome.

## License

[MIT](LICENSE).
