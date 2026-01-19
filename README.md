# Claude UI Templates

Base HTML templates for generating custom UIs with Claude Code. Single-file outputs with Tailwind CSS.

## Templates

| Type | Use Case |
|------|----------|
| **Dashboard** | Metrics, admin panels, activity feeds |
| **Form** | Data entry, settings, wizards |
| **Report** | Printable docs, summaries, analysis |

## Structure

```
templates/
├── dashboard/
│   ├── base.html        # Full page template
│   └── components.md    # Metric cards, tables, badges
├── form/
│   ├── base.html        # Centered form layout
│   └── components.md    # Inputs, selects, validation
└── report/
    ├── base.html        # Print-optimized layout
    └── components.md    # Tables, charts, callouts
```

## Design System

Dark mode, modern aesthetic. Uses Tailwind CSS via CDN.

**Colors:**
- Surface layers: `surface-0` through `surface-3`
- Accent: Blue (`#3b82f6`)
- Status: Success (green), Warning (yellow), Danger (red)

## How to Use

1. Tell Claude what you need: "Create a dashboard for tracking sales"
2. Claude reads the appropriate template
3. Customizes with your content
4. Outputs a single HTML file you can open in any browser

## Output

All generated UIs are:
- Single-file HTML (no build step)
- Mobile responsive
- Dark mode by default
- Print-friendly (reports)

## Customization

Edit `skill.md` to change how Claude uses these templates. Add new templates by following the existing pattern.
