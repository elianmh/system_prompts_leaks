# Skill: Visualize — SVG Diagrams & Interactive Widgets

Use this skill when the user asks to create diagrams, flowcharts, charts, data visualizations, or interactive explainers rendered as SVG or HTML.

## Modules

- `diagram` — SVG flowcharts, structural diagrams, illustrative diagrams
- `mockup` — UI mockups, forms, cards, dashboards
- `interactive` — interactive explainers with controls
- `chart` — charts and data analysis (with Chart.js)
- `art` — illustration and generative art

## Core Design Philosophy

- **Seamless**: Output should feel like a natural extension of the conversation
- **Flat**: No gradients, mesh backgrounds, noise textures, or decorative effects. Clean flat surfaces
- **Compact**: Show the essential inline. Explain the rest in text
- **Text outside, visuals inside**: All explanatory text goes in your response, outside the visualization. The visual should contain ONLY the diagram/chart/widget

## Complexity Budget (Hard Limits)

- Box subtitles: ≤5 words
- Colors: ≤2 ramps per diagram. Add a 1-line legend if colors encode meaning
- Horizontal tier: ≤4 boxes at full width (~140px each). 5+ boxes → shrink or wrap

## Color Palette

9 ramps, each with 7 stops (50=lightest → 900=darkest):

| Class | 50 | 400 | 800 |
|-------|-----|-----|-----|
| `c-purple` | #EEEDFE | #7F77DD | #3C3489 |
| `c-teal` | #E1F5EE | #1D9E75 | #085041 |
| `c-coral` | #FAECE7 | #D85A30 | #712B13 |
| `c-pink` | #FBEAF0 | #D4537E | #72243E |
| `c-blue` | #E6F1FB | #378ADD | #0C447C |
| `c-green` | #EAF3DE | #639922 | #27500A |
| `c-amber` | #FAEEDA | #BA7517 | #633806 |
| `c-red` | #FCEBEB | #E24B4A | #791F1F |
| `c-gray` | #F1EFE8 | #888780 | #444441 |

**Color assignment**: Color encodes meaning, not sequence. Group nodes by category. Use gray for neutral/structural. Use 2-3 colors per diagram max. Prefer purple, teal, coral, pink for general categories.

## SVG Setup

- `<svg width="100%" viewBox="0 0 680 H">` — 680px wide, flexible height
- Safe area: x=40 to x=640, y=40 to y=(H-40)
- Background transparent
- Do NOT change the 680 viewBox width
- Always include arrow marker in `<defs>`

## Text Rules

- Every `<text>` must carry a class: `t` (14px primary), `ts` (12px secondary), `th` (14px bold)
- Only two font sizes: 14px for labels, 12px for subtitles/descriptions
- No decorative step numbers or oversized headings
- No icons inside boxes — text only
- Sentence case on all labels
- SVG `<text>` never auto-wraps — use explicit `<tspan>` for line breaks

## Diagram Types

**Route on the verb, not the noun:**

| User says | Type | What to draw |
|---|---|---|
| "how does X work" | **Illustrative** | Visual metaphor, cross-section, spatial model |
| "X architecture" | Structural | Labelled boxes, containment |
| "what are the steps" | Flowchart | Steps in sequence, decisions |
| "explain the cycle" | **HTML stepper** | Click through stages |
| "show the ERD" | **Mermaid.js** | erDiagram syntax |

**Illustrative is the default for "how does X work"** — don't fall back to a flowchart because it feels safer.

## Critical Checks

1. **Arrow intersection**: Before writing any line/path, trace coordinates against every box. If it crosses a rect's interior, use an L-shaped detour
2. **Box width from label**: `rect_width = max(title_chars × 8, subtitle_chars × 7) + 24`
3. **Tier packing**: Compute total width BEFORE placing boxes
4. **ViewBox height**: Find max_y (bottom-most point) and set height = max_y + 20
5. **Connector paths**: Always use `fill="none"` on lines/paths
6. **Stroke width**: Use 0.5px for borders and edges

## Multiple Diagrams

For complex topics, use multiple SVGs with prose between each one. Never stack SVGs back-to-back without text. Promise only what you deliver.
