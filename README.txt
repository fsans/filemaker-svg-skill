FileMaker SVG Icon Builder Skill
=================================

Created: January 15, 2026

AVAILABLE FORMATS
-----------------

1. filemaker-svg-builder.skill (14 KB)
   - Packaged skill file for direct installation
   - File format: .skill (zip with .skill extension)

2. filemaker-svg-builder.zip (15 KB)
   - Standard ZIP archive of the skill
   - Can be extracted and installed manually

Both files contain identical content with the same directory structure.


INSTALLATION
------------

Option 1: Using the .skill file
   Install directly in Claude Code by loading the .skill file

Option 2: Using the .zip file
   1. Extract filemaker-svg-builder.zip
   2. Install the extracted filemaker-svg-builder directory


CONTENTS
--------

filemaker-svg-builder/
├── SKILL.md                                    Main skill documentation
├── assets/
│   ├── basic_template.svg                     Minimal template
│   ├── theme_button.svg                       Theme-compatible button
│   ├── gradient_icon.svg                      Gradient examples
│   ├── reusable_symbol.svg                    Symbol/use pattern
│   └── common_shapes.svg                      All basic shapes reference
├── references/
│   ├── svg_grammar.md                         Complete specification
│   └── documentation_links.md                 Official Claris docs URLs
└── scripts/
    ├── heal_filemaker_svg.py                  Auto-fix compatibility issues
    └── validate_filemaker_svg.py              Validation script


SKILL FEATURES
--------------

✓ Creates FileMaker-compliant SVG icons
✓ Heals existing SVGs to fix compatibility issues automatically
✓ Validates against FileMaker Pro 14 SVG Grammar
✓ Theme integration support (fm_fill)
✓ Pre-built templates for common patterns
✓ Python healing and validation scripts included
✓ Comprehensive documentation with examples


QUICK START
-----------

After installing the skill, trigger it by asking:
- "Create a FileMaker SVG icon for a button"
- "Build a theme-compatible FileMaker button bar icon"
- "Validate this SVG for FileMaker Pro"
- "Help me create a FileMaker-compatible icon"


PYTHON SCRIPTS USAGE
--------------------

HEALING SCRIPT (Auto-fix compatibility issues):

python3 scripts/heal_filemaker_svg.py input.svg output.svg

Or overwrite original:
python3 scripts/heal_filemaker_svg.py myicon.svg

The healer automatically fixes:
- Missing XML declaration
- Missing namespace declarations
- Missing width/height attributes
- Unit symbols in coordinates (px, pt, cm, etc.)
- Negative radius values
- Odd number of coordinates in points
- Degrees to radians conversion
- UTF-16 to UTF-8 encoding

VALIDATION SCRIPT (Check compliance):

python3 scripts/validate_filemaker_svg.py your_icon.svg

The validator checks:
- UTF-8 encoding
- Required XML declaration
- Namespace declarations
- Width/height attributes
- No unit symbols in coordinates
- Valid radius values
- Proper element structure

RECOMMENDED WORKFLOW:

1. Heal the file:
   python3 scripts/heal_filemaker_svg.py original.svg healed.svg

2. Validate the result:
   python3 scripts/validate_filemaker_svg.py healed.svg


DOCUMENTATION
-------------

Complete FileMaker Pro 14 SVG Grammar specification included in:
references/svg_grammar.md

Official Claris documentation links in:
references/documentation_links.md


SUPPORT
-------

For issues or questions about this skill:
- Review SKILL.md for complete usage instructions
- Check references/ for detailed specification
- Test icons with the validation script before deployment


LICENSE
-------

This skill is based on the FileMaker Pro 14 SVG Grammar specification
published by Claris International Inc.

Official documentation: https://help.claris.com/en/pro-svg-grammar-for-button-icons/
