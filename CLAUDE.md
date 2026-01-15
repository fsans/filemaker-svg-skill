# CLAUDE.md

This file provides guidance to AI coding agents (Claude Code, Windsurf, Cursor, Cline, etc.) when working with code in this repository.

## Repository Purpose

This repository contains documentation for building FileMaker SVG icons compatible with FileMaker Pro button icons and button bars. It defines the FileMaker Pro 14 SVG Grammar specification, which is a subset of the W3C SVG standard.

## Repository Structure

- `filemaker_svg_skill.md` - Core skill documentation defining the SVG grammar specification, supported elements, validation rules, and best practices
- `filemaker_svg_references.md` - Comprehensive list of official Claris documentation URLs and external resources

## Key Concepts

### FileMaker SVG Grammar
This is a **restricted subset** of W3C SVG specifically designed for FileMaker Pro. Not all SVG features are supported.

### Critical Requirements
1. **UTF-8 encoding only** (UTF-16 not supported)
2. **Width and height must be specified** on root `<svg>` element
3. **User coordinate units only** (no unit symbols like px, pt, etc.)
4. **Required namespace declarations**: `xmlns="http://www.w3.org/2000/svg"` and `xmlns:xlink="http://www.w3.org/1999/xlink"`

### Theme Integration (fm_fill)
FileMaker automatically wraps SVG content in a `<g class="fm_fill">` element. To create theme-compatible icons that respond to FileMaker's conditional formatting and theme colors:
- **Omit explicit fill colors** on elements that should inherit theme colors
- Elements without explicit fills will inherit the `fm_fill` color
- Elements can override with explicit colors when needed

### Coordinate System
- Origin at top-left corner
- Positive x-axis points right
- Positive y-axis points down

## Supported Element Categories

### Basic Shapes
`<line>`, `<rect>`, `<circle>`, `<ellipse>` - Simple geometric primitives

### Complex Shapes
`<polyline>`, `<polygon>`, `<path>` - For complex or irregular shapes

### Grouping
`<g>`, `<svg>`, `<symbol>`, `<use>` - For organization and reusability

### Definitions
`<defs>` - Container for reusable elements (should be first child of root `<svg>`)

### Gradients
`<linearGradient>`, `<radialGradient>`, `<stop>` - For color transitions

## Common Transformations

All applied via `transform` attribute:
- `matrix(a,b,c,d,e,f)` - 3x3 transformation matrix
- `translate(tx ty)` - Translation
- `scale(sx sy)` - Scaling
- `rotate(angle cx cy)` - Rotation in **radians** (not degrees)
- `skewX(angle)`, `skewY(angle)` - Skewing in **radians**

Note: Rotation and skew use **radians**, not degrees.

## Validation Checklist

When creating or reviewing FileMaker SVG icons:
1. XML declaration present with UTF-8 encoding
2. Root `<svg>` has `width` and `height` attributes
3. Namespace declarations present
4. No unit symbols in coordinates
5. All radius values ≥ 0
6. Points attributes have even number of coordinates
7. Consider omitting fill colors for theme compatibility
8. `<defs>` as first child of root `<svg>` (if used)

## Style Syntax

Two options (both valid):
1. **Attribute style**: `fill="red" stroke="blue" stroke-width="3"`
2. **CSS2 style**: `style="fill:red;stroke:blue;stroke-width:3"`

## Documentation References

All official Claris documentation URLs are catalogued in `filemaker_svg_references.md` for quick reference when validating against the specification.
