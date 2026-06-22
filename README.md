# Thesis Page Number Fixer

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A Python tool to fix page numbering issues in Chinese academic theses/documents, particularly when documents created in WPS exhibit compatibility problems when opened in Microsoft Word.

## Features

- **Multi-section Page Numbering**: Supports different page number formats per section
  - Cover + Declaration: No page numbers
  - Abstracts (Chinese & English): Roman numerals (I, II, III...)
  - Table of Contents: No page numbers
  - Main Body: Arabic numerals (1, 2, 3...)
- **WPS-Word Compatibility**: Removes WPS-specific elements (`wpsCustomData`) that cause rendering issues in Microsoft Word
- **Automatic Relationship Management**: Handles rId assignment and content type registration
- **Preserves Layout**: Maintains original page size, margins, and grid settings

## Requirements

- Python 3.x
- Target document must be a `.docx` file

## Installation

```bash
git clone https://github.com/yourusername/thesis-page-fixer.git
cd thesis-page-fixer
```

## Usage

### Step 1: Unpack the Document

First, unpack the target `.docx` file:

```bash
python scripts/unpack.py input.docx unpacked/
```

### Step 2: Analyze Document Structure

Run the analysis script to identify key section boundaries:

```bash
python scripts/analyze_docx.py unpacked/word/document.xml
```

This will output:
- Total paragraphs count
- Key text positions (cover, declaration, abstract, TOC, body)
- Current section break positions
- Existing footer files
- **Recommended configuration** for `fix_page_numbers.py`

### Step 3: Configure Section Boundaries

Modify the CONFIG section in `scripts/fix_page_numbers.py` based on the analysis results:

```python
CONFIG = {
    'unpacked_dir': 'unpacked',
    'word_dir': 'word',
    'cover_end_paragraph': 39,      # End of cover/declaration
    'abstract_end_paragraph': 49,   # End of abstracts
    'toc_end_paragraph': 116,       # End of table of contents
    'header_cover': 'rId3',
    'header_abstract': 'rId5',
    'header_body': 'rId7'
}
```

### Step 4: Run the Fix

Execute the main fix script:

```bash
python scripts/fix_page_numbers.py
```

Or specify a custom unpacked directory:

```bash
python scripts/fix_page_numbers.py /path/to/unpacked
```

### Step 5: Repack the Document

Repack the modified files into a new `.docx` file:

```bash
python scripts/pack.py unpacked/ output.docx
```

## Project Structure

```
thesis-page-fixer/
├── LICENSE
├── README.md
└── scripts/
    ├── analyze_docx.py    # Document structure analyzer
    ├── fix_page_numbers.py # Main fix script
    ├── pack.py            # Repack .docx file
    └── unpack.py          # Unpack .docx file
```

## Scripts

### analyze_docx.py

Analyzes the document structure to identify:
- Key text positions (abstract, TOC, chapter headings)
- Existing section breaks
- Footer files
- Header references
- **Recommended configuration** for the fix script

### fix_page_numbers.py

Main script that:
- Creates standard footer files compatible with both WPS and Microsoft Word
- Updates section properties with proper page numbering configuration
- Ensures compatibility across different Word processors

### pack.py / unpack.py

Helper scripts to pack/unpack `.docx` files (which are essentially ZIP archives).

## Configuration Options

| Option | Description | Default |
|--------|-------------|---------|
| `unpacked_dir` | Path to unpacked document directory | `unpacked` |
| `word_dir` | Subdirectory containing Word files | `word` |
| `cover_end_paragraph` | Paragraph index where cover/declaration ends | `39` |
| `abstract_end_paragraph` | Paragraph index where abstracts end | `49` |
| `toc_end_paragraph` | Paragraph index where TOC ends | `116` |
| `header_cover` | Relationship ID for cover header | `rId3` |
| `header_abstract` | Relationship ID for abstract header | `rId5` |
| `header_body` | Relationship ID for body header | `rId7` |

## Common Issues Fixed

- Page numbers appearing on cover/TOC pages
- Roman numerals not starting from I
- Arabic numerals continuing from front matter
- WPS-specific elements causing garbled text in Microsoft Word
- Missing section breaks between document parts

## Troubleshooting

### Document Won't Open After Fix

- Ensure all footer files are properly registered in `[Content_Types].xml`
- Check that rId values in `document.xml` match relationships in `document.xml.rels`
- Verify no XML syntax errors in modified files

### Page Numbers Not Showing Correctly

- Verify section boundaries are set at correct paragraph indices
- Check that `pgNumType` elements have both `fmt` and `start` attributes
- Ensure footer files contain proper PAGE field codes

### Permission Denied on Repack

- Close the output document if open in Word/WPS
- Use a different output filename

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## Acknowledgments

- Inspired by the need to fix WPS-Word compatibility issues in academic documents
- Built with Python and standard libraries