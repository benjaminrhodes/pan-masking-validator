# PAN Masking Validator

Check whether a displayed primary account number (PAN) is masked in the first-six / last-four pattern used by PCI DSS requirement 3.3.

This repository is a small Python library and command-line checker. It inspects a PAN string that has already been masked. It does not mask card numbers, talk to payment systems, or store cardholder data.

## Why it matters

When a card number is shown on a screen, receipt, or report, PCI DSS 3.3 limits display to at most the first six and last four digits, except for people with a documented business need to see more. A full PAN on a display is enough for fraud. This checker gives a repeatable yes/no answer for that display format, which is useful in tests, log reviews, and UI checks.

Use synthetic values only. Every example in this README is a made-up number.

## What it checks

A value is accepted when all of the following are true:

- The string is not empty.
- Every character is a digit, an asterisk (`*`), a space, or a hyphen.
- Exactly 10 digits remain visible.
- Those visible digits are the first 6 and last 4 of the digit-and-asterisk sequence.
- Hidden positions use `*`.

Spaces and hyphens are ignored, so `123456******1234`, `1234 56** **** 1234`, and `1234-56**-****-1234` are treated the same way. A 15-digit layout such as `123456*******1234` is also accepted when the first six and last four digits are visible.

On success the library returns `True`. On failure it raises `MaskingError` with a short reason.

## Install from a clone

The package is not published on PyPI. Install it from this repository.

Requirements: Python 3.9 or newer.

```bash
git clone https://github.com/benjaminrhodes/pan-masking-validator.git
cd pan-masking-validator
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
```

On Windows, activate the virtual environment with `.venv\Scripts\activate`.

The runtime library has no third-party dependencies. The `dev` extra installs pytest and Ruff for tests and linting.

## Usage

From the repository root, after install:

```bash
python -m src.cli '123456******1234'
```

The same module also runs from the repository root without installing the package, because `src` is importable from that directory:

```bash
python3 -m src.cli '123456******1234'
```

The command-line help text names the program `pan-validate`. This project does not currently install a `pan-validate` executable, so use `python -m src.cli`.

### Sample output

Valid masked value:

```text
$ python -m src.cli '123456******1234'
Valid: PAN is properly masked
```

The process exits with status `0`.

Unmasked synthetic value:

```text
$ python -m src.cli '1234567890123456'
Invalid: Too many visible digits: must show at most first 6 and last 4
```

The process exits with status `1`.

No argument:

```text
$ python -m src.cli
Usage: pan-validate <pan>
Validate PAN masking according to PCI DSS 3.3
Example: pan-validate '123456******1234'
```

The process exits with status `1`.

### Python API

```python
from src.validator import MaskingError, validate_pan_masking

validate_pan_masking("123456******1234")  # True

try:
    validate_pan_masking("1234567890123456")
except MaskingError as exc:
    print(exc)
    # Too many visible digits: must show at most first 6 and last 4
```

## Tests

```bash
pytest tests/ -v
```

The suite covers accepted formats (plain, spaced, hyphenated, 15-digit, and 16-digit), rejected formats (unmasked, first six only, last four only, too many visible digits, non-asterisk masks, empty input), the CLI exit codes, and `MaskingError`.

A GitHub Actions workflow in `.github/workflows/ci.yml` is set up to install the package and run `pytest tests/ -v` on Python 3.9.

## Limitations

- The checker validates an existing string. It does not mask a full PAN for you.
- PCI DSS 3.3 allows showing fewer than the first six and last four digits when that is enough for the job. This checker requires both the first six and the last four to be visible, so last-four-only displays such as `************1234` are rejected.
- PCI DSS 4.0 requirement 3.4.1 allows displaying the BIN, which can be eight digits, plus the last four. This checker still uses the older first-six / last-four rule, so `12345678****1234` is rejected.
- It does not check PAN length, card brand, or the Luhn checksum. A 10-digit string such as `1234561234` is accepted because the first six and last four digits are visible and no extra digits remain.
- Only `*` is accepted as the mask character. Letters such as `X` are rejected.
- Only one PAN is read, from the first command-line argument. Extra arguments are ignored.
- Passing this check is not a PCI DSS assessment or certification.

## Security

Use synthetic or test data only. Do not paste real card numbers into the command line, tests, issues, or logs.

## License

MIT. See [LICENSE](LICENSE).
