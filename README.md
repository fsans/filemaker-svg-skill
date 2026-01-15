# FileMaker SVG Icon Builder Skill

[![Version](https://img.shields.io/badge/version-1.0.1-blue.svg)](https://github.com/yourusername/filemaker-svg-skill)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

Build, heal, and validate SVG icons for FileMaker Pro button icons and button bars according to the FileMaker Pro 14 SVG Grammar specification.

**Created:** January 15, 2026

## Features

✓ **Create** FileMaker-compliant SVG icons from scratch
✓ **Heal** existing SVGs to fix compatibility issues automatically
✓ **Validate** against FileMaker Pro 14 SVG Grammar
✓ **Theme integration** support (fm_fill)
✓ **Pre-built templates** for common patterns
✓ **Python scripts** for healing and validation
✓ **Comprehensive documentation** with examples

## Available Formats

### 1. `filemaker-svg-builder.skill` (19 KB)
- Packaged skill file for direct installation
- File format: `.skill` (zip with .skill extension)

### 2. `filemaker-svg-builder.zip` (21 KB)
- Standard ZIP archive of the skill
- Can be extracted and installed manually

Both files contain identical content with the same directory structure.

## Installation

### Option 1: Using the .skill file
Install directly in Claude Code by loading the `.skill` file

### Option 2: Using the .zip file
1. Extract `filemaker-svg-builder.zip`
2. Install the extracted `filemaker-svg-builder` directory

## Contents

```
filemaker-svg-builder/
├── SKILL.md                          # Main skill documentation
├── assets/
│   ├── basic_template.svg           # Minimal template
│   ├── theme_button.svg             # Theme-compatible button
│   ├── gradient_icon.svg            # Gradient examples
│   ├── reusable_symbol.svg          # Symbol/use pattern
│   └── common_shapes.svg            # All basic shapes reference
├── references/
│   ├── svg_grammar.md               # Complete specification
│   └── documentation_links.md       # Official Claris docs URLs
└── scripts/
    ├── heal_filemaker_svg.py        # Auto-fix compatibility issues
    └── validate_filemaker_svg.py    # Validation script
```

## Quick Start

After installing the skill, trigger it by asking:
- "Create a FileMaker SVG icon for a button"
- "Build a theme-compatible FileMaker button bar icon"
- "Validate this SVG for FileMaker Pro"
- "Help me create a FileMaker-compatible icon"
- "Fix my SVG to be FileMaker-compatible"

## Python Scripts Usage

### Healing Script (Auto-fix compatibility issues)

```bash
# Save to new file
python3 scripts/heal_filemaker_svg.py input.svg output.svg

# Overwrite original
python3 scripts/heal_filemaker_svg.py myicon.svg
```

**The healer automatically fixes:**
- Missing XML declaration
- Missing namespace declarations
- Missing width/height attributes
- Unit symbols in coordinates (px, pt, cm, etc.)
- Negative radius values
- Odd number of coordinates in points
- Degrees to radians conversion
- UTF-16 to UTF-8 encoding

### Validation Script (Check compliance)

```bash
python3 scripts/validate_filemaker_svg.py your_icon.svg
```

**The validator checks:**
- UTF-8 encoding
- Required XML declaration
- Namespace declarations
- Width/height attributes
- No unit symbols in coordinates
- Valid radius values
- Proper element structure

### Recommended Workflow

```bash
# 1. Heal the file
python3 scripts/heal_filemaker_svg.py original.svg healed.svg

# 2. Validate the result
python3 scripts/validate_filemaker_svg.py healed.svg
```

## Documentation

**Complete FileMaker Pro 14 SVG Grammar specification:**
`references/svg_grammar.md`

**Official Claris documentation links:**
`references/documentation_links.md`

## Support

For issues or questions about this skill:
- Review `SKILL.md` for complete usage instructions
- Check `references/` for detailed specification
- Test icons with the validation script before deployment
- [Open an issue](https://github.com/yourusername/filemaker-svg-skill/issues) on GitHub

## License

This skill is based on the FileMaker Pro 14 SVG Grammar specification published by Claris International Inc.

**Official documentation:** https://help.claris.com/en/pro-svg-grammar-for-button-icons/

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## Changelog

### v1.0.1 (2026-01-15)
- Added SVG healing script (`heal_filemaker_svg.py`)
- Automatic conversion of degrees to radians
- Auto-fix for common compatibility issues
- Enhanced documentation with healing workflows
- Updated skill triggers for healing/fixing operations

### v1.0.0 (2026-01-15)
- Initial release
- SVG validation script
- Template assets
- Complete FileMaker SVG Grammar documentation
- Theme integration support
