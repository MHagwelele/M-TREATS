# M Treats — Brand Guidelines

Version 1.0 | Proposed identity approved as a direction; final client assets remain editable.

## Positioning
M Treats is welcoming, warm, modern and suitable for a broad audience. Start with baked goods, then expand to other products without rebranding. Avoid overly feminine styling, excessive decoration, or cake-only imagery as the permanent identity. Working tagline: “More Than Cakes. Food, Treats & So Much More.” Make it editable.

## Visual system
| Token | Value | Use |
|---|---|---|
| Primary | #F47721 | Orange brand accents, selected states, highlights |
| Secondary | #4B2D28 | Chocolate headings and dark surfaces |
| Accent | #626632 | Olive accents and secondary actions |
| Background | #FFF6E9 | Warm cream page surfaces |
| Surface | #FFFFFF | Cards and clean content areas |

These values are from the approved visual direction, not immutable brand rules. Use dark text on orange where necessary for contrast; test text and interactive states against WCAG AA. Keep semantic error/success colors distinguishable and use text/icons alongside color. Centralize tokens through CSS variables; validate future theme settings for contrast.

## Typography and imagery
Use elegant serif display headings and a legible modern sans-serif body. Proposed fallback stacks: Georgia/serif and system-ui/sans-serif. Select final font families after reviewing references and licensing. Use clear hierarchy, comfortable spacing, consistent rounded cards and restrained shadows. Use authentic product photography, consistent aspect ratios and descriptive alternative text. Placeholder images must be marked as demo; use owned or licensed images only.

## Logo and brand management
The chef-hat concept is a provisional reference, not a permanent requirement. Support a replaceable logo, text fallback, light/dark-compatible variants where supplied, and configurable favicon. Preserve aspect ratio and clear space. Admin users should be able to replace logos, colors, tagline, banners and promotional content without a code change (Phase 3). Validate uploads; prefer safe raster assets or sanitized SVG. Keep default tokens and rollback/fallback behavior. Do not bake logos or important text into UI screenshots.

## Layout and experience
Mobile-first; use a responsive desktop header and mobile navigation. Reference navigation: Home, Explore, AI, Orders, Profile. Features not yet implemented must be clearly labeled or hidden, not pretend to work. Use prominent product photography, clear prices or quotation labels, and straightforward fulfilment choices. Admin screens should share brand tokens but prioritize readability, tables, filters and status clarity. Avoid copying reference screenshot artifacts or nonfunctional controls.

## Reference precedence
Review `references/ui-design/`, `references/brand-inspiration/`, `references/logo/` and any existing `design-references/`. The broader brand concept takes precedence over earlier cake-only examples. Report any unavailable references and use this document as the fallback. Client approval is required before public launch.
