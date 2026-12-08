![pypdf-merge-cli](banners/pypdf-merge-cli.png)

# pypdf-merge-cli

> [!WARNING]
> **Abandoned.** pypdf-merge-cli is replaced by **[pdf-merge-rust](https://github.com/jeffersongoncalves/pdf-merge-rust)**: the same `pypdfmerge` command as one native binary, no Python needed. Install it with `scoop bucket add pdf-merge-rust https://github.com/jeffersongoncalves/pdf-merge-rust` then `scoop install pdf-merge-rust`, with `cargo install pdf-merge-rust`, or download it from its [releases](https://github.com/jeffersongoncalves/pdf-merge-rust/releases). Run `pip uninstall pypdf-merge-cli` first so the two `pypdfmerge` commands don't clash. This repository is archived and gets no more updates.

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-support-FFDD00?style=flat-square&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/jeffersongoncalves)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
![Python](https://img.shields.io/badge/python-3.10%2B-blue)

Tiny CLI to merge PDF files into one. Wraps [pypdf](https://pypi.org/project/pypdf/) (pure Python, no system dependencies).

## Install

```bash
pip install -e .
```

Requires Python 3.10+.

## Usage

```bash
pypdfmerge a.pdf b.pdf c.pdf                  # writes merged.pdf
pypdfmerge a.pdf b.pdf -o combined.pdf        # explicit output path
```

| Argument | Required | Description |
|---|---|---|
| `pdfs` | yes | PDF files to merge, in order (2 or more) |
| `-o`, `--output` | no | Output PDF path (default: `merged.pdf`) |

On success, prints the output path, page count, and file size:

```
merged.pdf (12 pages, 48213 bytes)
```

Exits non-zero with an error message if any input file doesn't exist.

## Development

```bash
pip install -e .
python tests/test_merge.py
```

## License

MIT © [Jefferson Gonçalves](https://github.com/jeffersongoncalves)
