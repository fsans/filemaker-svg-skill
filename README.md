# FileMaker SVG Icon Builder Skill

[![Version](https://img.shields.io/badge/version-1.0.2-blue.svg)](https://github.com/fsans/filemaker-svg-skill)
[![AgentSkills](https://img.shields.io/badge/AgentSkills-compatible-brightgreen.svg)](https://agentskills.io/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

An [AgentSkills.io](https://agentskills.io/) compatible skill for building, healing, and validating SVG icons for FileMaker Pro button icons and button bars according to the FileMaker Pro 14 SVG Grammar specification.

**Created:** January 15, 2026
**Standard:** AgentSkills.io v1.0

## Features

✓ **Create** FileMaker-compliant SVG icons from scratch
✓ **Heal** existing SVGs to fix compatibility issues automatically
✓ **Validate** against FileMaker Pro 14 SVG Grammar
✓ **Theme integration** support (fm_fill)
✓ **Pre-built templates** for common patterns
✓ **Python scripts** for healing and validation
✓ **Comprehensive documentation** with examples

## Compatible AI Agents & IDEs

This skill follows the [AgentSkills.io](https://agentskills.io/) standard and works with:

- **Claude Desktop** - Anthropic's desktop application
- **Claude Code** (Console) - Web-based coding assistant at claude.ai/code
- **Windsurf IDE** - AI-powered IDE with agent support
- **Cursor** - AI-first code editor
- **Cline** - VS Code extension for AI coding
- **Kilo** - AI coding assistant
- And other AgentSkills-compatible agents

## Available Formats

### 1. `filemaker-svg-builder.skill` (19 KB)
- Packaged skill file for direct installation
- File format: `.skill` (zip with .skill extension)

### 2. `filemaker-svg-builder.zip` (21 KB)
- Standard ZIP archive of the skill
- Can be extracted and installed manually

Both files contain identical content with the same directory structure.

## Installation

Installation varies by agent/IDE. Choose the method for your environment:

### Claude Desktop

1. Open Claude Desktop
2. Go to Settings → Skills
3. Click "Add Skill" or "Install from file"
4. Upload `filemaker-svg-builder.skill` or `filemaker-svg-builder.zip`

### Claude Code (Console - claude.ai/code)

1. Navigate to claude.ai/code
2. Access Skills/Settings panel
3. Upload the `filemaker-svg-builder.zip` file
4. The skill will be installed and ready to use

### Windsurf IDE

1. Open Windsurf IDE
2. Access the Skills panel (View → Skills)
3. Click "Install Skill"
4. Select `filemaker-svg-builder.skill` or extract and point to the `filemaker-svg-builder/` directory

### Cursor

1. Open Cursor
2. Open Command Palette (Cmd/Ctrl+Shift+P)
3. Search for "Install Agent Skill"
4. Browse to `filemaker-svg-builder.skill` or the extracted directory

### Cline (VS Code Extension)

1. Open VS Code with Cline extension installed
2. Open Cline panel
3. Go to Skills section
4. Click "Add Skill" and select the `.skill` file or directory

### Manual Installation (Universal)

For any AgentSkills-compatible agent:

1. Extract `filemaker-svg-builder.zip`
2. Copy the `filemaker-svg-builder/` directory to your agent's skills folder:
   - **Claude Desktop**: `~/.claude/skills/`
   - **Windsurf**: `~/.windsurf/skills/`
   - **Cursor**: `~/.cursor/skills/`
   - **VS Code (Cline)**: `~/.vscode/skills/` or workspace `.vscode/skills/`
3. Restart your agent/IDE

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

After installing the skill, trigger it by asking your AI agent:
- "Create a FileMaker SVG icon for a button"
- "Build a theme-compatible FileMaker button bar icon"
- "Validate this SVG for FileMaker Pro"
- "Help me create a FileMaker-compatible icon"
- "Fix my SVG to be FileMaker-compatible"
- "Heal this SVG file for FileMaker"

The skill will automatically activate and guide you through the process.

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
- [Open an issue](https://github.com/fsans/filemaker-svg-skill/issues) on GitHub

## About AgentSkills.io

This skill follows the [AgentSkills.io](https://agentskills.io/) standard, which enables:
- **Portability** - Use the same skill across different AI agents and IDEs
- **Consistency** - Standardized skill format and structure
- **Interoperability** - Works with any AgentSkills-compatible agent
- **Reusability** - Share skills across teams and projects

Learn more about creating and using agent skills at [agentskills.io](https://agentskills.io/).

## License

This skill is based on the FileMaker Pro 14 SVG Grammar specification published by Claris International Inc.

**Official documentation:** https://help.claris.com/en/pro-svg-grammar-for-button-icons/

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## Changelog

### v1.0.2 (2026-01-15)
- Updated to AgentSkills.io standard compliance
- Added compatibility information for multiple AI agents and IDEs
- Added installation instructions for Claude Desktop, Claude Code, Windsurf, Cursor, Cline
- Updated all documentation to be agent-agnostic
- Added AgentSkills.io badge and references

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
