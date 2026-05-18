# colorful‑cli

**A tiny command‑line utility**

- Convert a CSS color name (e.g., `steelblue`) to its HEX value (`#4682B4`).
- No external libraries; works with any Python 3.x installation.

## Installation
```bash
# Clone (or copy) the single file
curl -O https://raw.githubusercontent.com/your‑repo/colorful-cli/main/colorful_cli.py
chmod +x colorful_cli.py
```

## Usage
```bash
# Basic usage
./colorful_cli.py steelblue
# => #4682B4

# Use piped input
echo "tomato" | ./colorful_cli.py
# => #FF6347
```

## License
MIT – see the LICENSE file in the repo.
