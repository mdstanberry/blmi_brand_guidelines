# BLMI Brand Guidelines

Brand guidelines and assets repository for the Building Lifecycle Management Initiative (BLMI).

## Overview

This repository contains all brand assets, guidelines, and documentation for the Building Lifecycle Management Initiative. It serves as a comprehensive resource for designers, developers, and marketers who need to create materials that align with the BLMI brand.

## Quick Start

1. **Clone this repository:**
   ```bash
   git clone [repository-url]
   cd blmi-brand-guidelines
   ```

2. **Browse the documentation:**
   - [Brand Story](docs/brand-story.md) - Learn about BLMI's mission, vision, and values
   - [Usage Guidelines](docs/usage-guidelines.md) - Logo usage, colors, typography, and file formats
   - [Voice & Tone](docs/voice-and-tone.md) - Communication guidelines and messaging principles

3. **Access assets:**
   - **Logos:** `assets/logos/` - Organized by primary, secondary, and variations
   - **Icons:** `assets/icons/` - Icon assets including hexagon icon
   - **Colors:** `assets/colors/palette.json` - Color palette with CMYK, RGB, and HEX values
   - **Typography:** `assets/typography/` - Font files and type scale
   - **Templates:** `templates/` - Document and presentation templates

## Repository Structure

```
blmi-brand-guidelines/
├── docs/                    # Documentation files
│   ├── brand-story.md      # Brand story, mission, and values
│   ├── voice-and-tone.md   # Communication guidelines
│   └── usage-guidelines.md # Logo, color, and typography usage
├── assets/                  # Brand assets
│   ├── logos/              # Logo files organized by type
│   │   ├── primary/        # Full logo variations
│   │   ├── secondary/      # Caps Only variations
│   │   └── variations/     # Small Title, White, Grayscale
│   ├── icons/              # Icon assets
│   │   └── svg/            # SVG icon files
│   ├── colors/             # Color palette
│   │   └── palette.json    # Color values (CMYK, RGB, HEX)
│   ├── typography/         # Typography assets
│   │   ├── fonts/          # Font files (Mulish, Montserrat)
│   │   └── type-scale.json # Typography scale definitions
│   └── images/             # Image assets
│       ├── photography/    # Photography assets
│       └── illustrations/  # Illustration assets
├── templates/              # Document templates
│   ├── presentations/      # Presentation templates
│   ├── documents/          # Document templates
│   └── social-media/       # Social media templates
└── tokens/                 # Design tokens
    ├── colors.json         # Color tokens
    ├── spacing.json        # Spacing scale
    └── typography.json     # Typography tokens
```

## Logo Usage

### Quick Reference

- **Primary Logo:** Use the full logo (`assets/logos/primary/`) whenever possible
- **Secondary Logo:** Use Caps Only (`assets/logos/secondary/`) when space is limited
- **Variations:** Use Small Title, White, or Grayscale (`assets/logos/variations/`) based on context

### File Formats

- **EPS:** For print materials (vector, scalable)
- **PNG:** For digital use (raster, with transparency)
- **SVG:** For web use (vector, scalable)

### Color Spaces

- **CMYK:** For print materials
- **RGB:** For digital applications

**Important:** Always use the logo files provided. Do not recreate or modify logos.

See [Usage Guidelines](docs/usage-guidelines.md) for complete logo usage rules.

## Colors

Color values are available in `assets/colors/palette.json` with CMYK, RGB, and HEX formats.

**Key Points:**
- Use CMYK for print materials
- Use RGB for digital applications
- CMYK colors may appear different on screen but will print correctly

See [Usage Guidelines - Color Usage](docs/usage-guidelines.md#color-usage) for details.

## Typography

### Fonts

- **Montserrat** - Headlines and small caps subtitles
  - Source: [Google Fonts](https://fonts.google.com/specimen/Montserrat)
- **Mulish** - Subtitles and body copy
  - Source: [Google Fonts](https://fonts.google.com/specimen/Mulish)

Font files are available in `assets/typography/fonts/` and type scale definitions are in `assets/typography/type-scale.json`.

See [Usage Guidelines - Typography](docs/usage-guidelines.md#typography) for complete typography guidelines.

## Design Tokens

Design tokens are available in the `tokens/` directory:

- `colors.json` - Color tokens referencing the palette
- `spacing.json` - Spacing scale for consistent layouts
- `typography.json` - Typography tokens referencing the type scale

These tokens use a simple JSON structure for easy integration into design systems and development workflows.

## Templates

Document and presentation templates are available in the `templates/` directory:

- **Presentations:** PowerPoint templates for BLMI presentations
- **Documents:** Word templates for letters, reports, and other documents
- **Social Media:** Templates for social media graphics

## Brand Guidelines

For complete brand guidelines, see:

- [Brand Story](docs/brand-story.md) - Understanding BLMI's mission and values
- [Voice & Tone](docs/voice-and-tone.md) - How to communicate in the BLMI voice
- [Usage Guidelines](docs/usage-guidelines.md) - Detailed rules for logo, color, and typography usage

## Important Notes

### Logo Usage
- **Always use provided logo files** - Never recreate or modify logos
- **Maintain clear space** - Ensure adequate space around logos
- **Don't stretch or distort** - Maintain original proportions
- **Don't add effects** - Use logos as provided

### Color Usage
- **Use appropriate format** - CMYK for print, RGB for digital
- **CMYK may look different on screen** - This is normal and expected

### File Formats
- **EPS** - For print (vector, scalable)
- **PNG** - For digital (raster, with transparency)
- **SVG** - For web (vector, scalable)
- **Avoid JPG** - Not recommended for logos

## Contributing

When contributing to this repository:

1. Follow the existing folder structure
2. Maintain consistency with existing files
3. Update documentation when adding new assets
4. Ensure all logo files are from the official logo pack

## Questions?

For questions about brand usage or to request additional assets, please contact the BLMI brand team.

## License

Brand assets and guidelines are provided for use in materials related to the Building Lifecycle Management Initiative. See individual asset files for specific licensing information.

---

**Building Lifecycle Management Initiative**

Last updated: January 2025
