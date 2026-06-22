---
name: "thesis-page-fixer"
description: "Fixes page numbering issues in Chinese academic theses/documents. Corrects WPS-Word compatibility problems, sets up multi-section page numbering (cover/TOC no page numbers, abstract Roman numerals, body Arabic numerals). Invoke when user needs to fix thesis page numbering issues."
---

# Thesis Page Number Fixer

## Overview

This skill automatically fixes page numbering issues in Chinese academic theses, particularly when documents created in WPS exhibit compatibility problems when opened in Microsoft Word. It sets up proper multi-section page numbering:

- **Section 1 (Cover + Declaration)**: No page numbers (blank footer)
- **Section 2 (Abstracts - Chinese & English)**: Roman numerals (I, II, III...) starting from 1
- **Section 3 (Table of Contents)**: No page numbers (blank footer)
- **Section 4 (Main Body)**: Arabic numerals (1, 2, 3...) starting from 1

## Prerequisites

- Python 3.x available in the environment
- Target document must be a `.docx` file

## Project Structure

```
.trae/skills/thesis-page-fixer/
├── SKILL.md
└── scripts/
    ├── analyze_docx.py    # Document structure analyzer
    └── fix_page_numbers.py # Main fix script
```

## Usage

### Step 1: Unpack the Document

First, unpack the target `.docx` file using the unpack script from `docx-page-numbers` skill:

```bash
python .trae/skills/docx-page-numbers/scripts/office/unpack.py input.docx unpacked/
```

### Step 2: Analyze Document Structure

Run the analysis script to identify key section boundaries:

```bash
python .trae/skills/thesis-page-fixer/scripts/analyze_docx.py unpacked/word/document.xml
```

This will output:
- Total paragraphs count
- Key text positions (cover, declaration, abstract, TOC, body)
- Current section break positions
- Existing footer files
- **Recommended configuration** for fix_page_numbers.py

### Step 3: Configure Section Boundaries

Modify the CONFIG section in `fix_page_numbers.py` based on the analysis results:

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
python .trae/skills/thesis-page-fixer/scripts/fix_page_numbers.py
```

Or specify a custom unpacked directory:

```bash
python .trae/skills/thesis-page-fixer/scripts/fix_page_numbers.py /path/to/unpacked
```

The script will:
1. Create new footer files (blank, Roman numeral, Arabic numeral)
2. Register footer relationships in `document.xml.rels`
3. Add content types in `[Content_Types].xml`
4. Insert section breaks with proper page numbering configuration

### Step 5: Repack the Document

Repack the modified files into a new `.docx` file:

```bash
python .trae/skills/docx-page-numbers/scripts/office/pack.py unpacked/ output.docx
```

## Scripts

### analyze_docx.py

Analyzes the document structure to identify:
- Key text positions (abstract, TOC, chapter headings)
- Existing section breaks
- Footer files
- Header references
- **Recommended configuration** for the fix script

**Usage:**
```bash
python analyze_docx.py <document.xml path>
```

### fix_page_numbers.py

Main script that:
- Creates standard footer files compatible with both WPS and Microsoft Word
- Updates section properties with proper page numbering configuration
- Ensures compatibility across different Word processors

**Configuration Options:**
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

## Key Features

1. **WPS-Word Compatibility**: Removes WPS-specific elements (`wpsCustomData`) that cause rendering issues in Microsoft Word
2. **Multi-section Numbering**: Supports different page number formats per section
3. **Automatic Relationship Management**: Handles rId assignment and content type registration
4. **Preserves Layout**: Maintains original page size, margins, and grid settings
5. **Smart Footer Naming**: Automatically finds the next available footer file number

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

## Example Workflow

```bash
# 1. Unpack document
python .trae/skills/docx-page-numbers/scripts/office/unpack.py thesis.docx unpacked/

# 2. Analyze structure
python .trae/skills/thesis-page-fixer/scripts/analyze_docx.py unpacked/word/document.xml

# 3. Edit CONFIG in fix_page_numbers.py based on analysis

# 4. Apply fix
python .trae/skills/thesis-page-fixer/scripts/fix_page_numbers.py

# 5. Repack document
python .trae/skills/docx-page-numbers/scripts/office/pack.py unpacked/ thesis_fixed.docx
```