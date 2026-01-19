# UI Generator Skill

Generate custom UIs on demand using base templates. Outputs single-file HTML with Tailwind CSS.

## When to Use

Trigger when user asks for:
- A dashboard, report, or form UI
- "Generate a UI for..."
- "Create an interface that shows..."
- "Build me a page for..."

## How It Works

1. **Identify the type**: Dashboard, Form, or Report
2. **Read the base template** from `templates/{type}/base.html`
3. **Read components** from `templates/{type}/components.md`
4. **Customize** by replacing placeholders with user's content
5. **Output** the complete HTML file

## Template Types

### Dashboard
Best for: Metrics overview, activity feeds, status monitoring, admin panels

Key placeholders:
- `{{TITLE}}` - Page title
- `{{HEADER_TITLE}}` - Header text
- `{{METRICS_GRID}}` - Key metric cards
- `{{MAIN_CONTENT}}` - Primary content area
- `{{SIDEBAR_CONTENT}}` - Secondary content

### Form
Best for: Data entry, settings, user input, multi-step wizards

Key placeholders:
- `{{TITLE}}` - Page title
- `{{FORM_TITLE}}` - Form heading
- `{{FORM_DESCRIPTION}}` - Helper text
- `{{FORM_FIELDS}}` - Input components
- `{{SUBMIT_TEXT}}` - Button label

### Report
Best for: Printable documents, summaries, analysis, exports

Key placeholders:
- `{{TITLE}}` - Document title
- `{{SUBTITLE}}` - Document subtitle
- `{{DATE}}` / `{{AUTHOR}}` - Metadata
- `{{EXECUTIVE_SUMMARY}}` - Key takeaways
- `{{KEY_METRICS}}` - Metric cards
- `{{REPORT_SECTIONS}}` - Main content

## Design System

All templates use this color system:

```
Surface layers (dark to light):
- surface-0: #09090b (page background)
- surface-1: #18181b (cards, panels)
- surface-2: #27272a (borders, dividers)
- surface-3: #3f3f46 (hover states)

Accent: #3b82f6 (blue) - primary actions, highlights
Success: #22c55e (green) - positive states
Warning: #eab308 (yellow) - caution states
Danger: #ef4444 (red) - errors, destructive actions

Text:
- zinc-100: Primary text
- zinc-400: Secondary text
- zinc-500: Muted text
```

## Output Format

Always output as a single, complete HTML file that:
- Works standalone (no external dependencies except Tailwind CDN)
- Is mobile-responsive
- Has dark mode enabled by default
- Can be opened directly in a browser

## Example Usage

**User:** "Create a dashboard showing our sales metrics"

**Process:**
1. Read `templates/dashboard/base.html`
2. Read `templates/dashboard/components.md`
3. Replace `{{TITLE}}` with "Sales Dashboard"
4. Build metric cards for revenue, orders, conversion rate
5. Add a data table with recent sales
6. Output complete HTML

## Customization Guidelines

- Keep the design system consistent (use the defined colors)
- Add components from the components.md file as needed
- Adjust grid layouts (2, 3, or 4 columns) based on content
- For reports, consider print styling (page breaks, no-print elements)
- For forms, include appropriate validation states

## File Output

When generating, save the file to a location the user can access, or output the full HTML so they can copy it.

Suggested naming: `{type}-{context}.html`
- `dashboard-sales.html`
- `form-contact.html`
- `report-quarterly.html`
