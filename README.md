# pdf-compressor

English | [正體中文](README.zh-TW.md)

A zero-dependency Python CLI tool for compressing artbooks, scanned e-books, and large PDFs using Ghostscript.

## Requirements

- Python 3.9+
- [Ghostscript](https://www.ghostscript.com/) (`brew install ghostscript`)
- [qpdf](https://qpdf.sourceforge.io/) *(optional, used for `--inspect` and post-compression integrity checks: `brew install qpdf`)*

## Presets (`-p` / `--preset`)

| Preset | Description | Default Suffix |
| :--- | :--- | :--- |
| `archive` *(default)* | Preserves original resolution + high-quality JPEG (`QFactor=0.25`, 4:4:4 chroma subsampling). Ideal for artbook archiving. | `_高畫質瘦身` |
| `balanced` | Downsamples to 200 DPI + medium-high JPEG (`QFactor=0.40`). Great for tablet / desktop reading. | `_200dpi` |
| `compact` | Downsamples to 150 DPI + standard JPEG (`QFactor=0.60`). Best for mobile viewing or sharing. | `_150dpi` |

## Usage

```bash
# Inspect PDF page count, image resolutions, and compression formats (no changes made)
./pdf_compressor.py --inspect book.pdf

# Archive mode (default: keeps original resolution, saves as a new file)
./pdf_compressor.py book.pdf

# Balanced (200 DPI) or Compact (150 DPI) mode
./pdf_compressor.py book.pdf -p balanced
./pdf_compressor.py book.pdf -p compact

# Batch process multiple PDFs or an entire directory
./pdf_compressor.py *.pdf -p archive
./pdf_compressor.py ./folder_path -p balanced

# Custom DPI, JPEG quality, and output filename
./pdf_compressor.py book.pdf --dpi 250 --qfactor 0.30 -o output.pdf
```

## Features

- **Non-destructive**: Always writes to a new file by default and skips existing targets unless `-f` / `--force` is passed.
- **Atomic writes**: Compresses to a temporary file first and cleans it up automatically on interruption (`Ctrl+C`) or error, preventing corrupted PDFs.
- **Automatic verification**: If `qpdf` is installed, automatically checks page count and file integrity after compression.

## License

[MIT](LICENSE)
