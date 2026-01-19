# Dashboard Components

Use these components when generating dashboards. Copy and customize as needed.

## Metric Card

```html
<div class="card bg-surface-1 border border-surface-2 rounded-xl p-5 fade-in">
  <div class="flex items-center justify-between mb-3">
    <span class="text-sm text-zinc-400">{{LABEL}}</span>
    <span class="text-xs px-2 py-1 rounded-full bg-success/10 text-success">{{CHANGE}}</span>
  </div>
  <div class="text-3xl font-semibold">{{VALUE}}</div>
  <div class="text-xs text-zinc-500 mt-1">{{SUBTEXT}}</div>
</div>
```

**Variants:**
- Success change: `bg-success/10 text-success`
- Danger change: `bg-danger/10 text-danger`
- Neutral: `bg-surface-2 text-zinc-400`

## Data Table

```html
<div class="bg-surface-1 border border-surface-2 rounded-xl overflow-hidden fade-in">
  <div class="px-5 py-4 border-b border-surface-2">
    <h3 class="font-medium">{{TABLE_TITLE}}</h3>
  </div>
  <table class="w-full">
    <thead>
      <tr class="border-b border-surface-2 text-xs text-zinc-500 uppercase tracking-wider">
        <th class="text-left px-5 py-3">{{COL1}}</th>
        <th class="text-left px-5 py-3">{{COL2}}</th>
        <th class="text-left px-5 py-3">{{COL3}}</th>
        <th class="text-right px-5 py-3">{{COL4}}</th>
      </tr>
    </thead>
    <tbody class="divide-y divide-surface-2">
      {{TABLE_ROWS}}
    </tbody>
  </table>
</div>
```

**Table Row:**
```html
<tr class="hover:bg-surface-2/50 transition-colors">
  <td class="px-5 py-4 font-medium">{{VAL1}}</td>
  <td class="px-5 py-4 text-zinc-400">{{VAL2}}</td>
  <td class="px-5 py-4">
    <span class="text-xs px-2 py-1 rounded-full bg-accent/10 text-accent">{{STATUS}}</span>
  </td>
  <td class="px-5 py-4 text-right text-zinc-400">{{VAL4}}</td>
</tr>
```

## Activity Feed

```html
<div class="bg-surface-1 border border-surface-2 rounded-xl fade-in">
  <div class="px-5 py-4 border-b border-surface-2">
    <h3 class="font-medium">{{FEED_TITLE}}</h3>
  </div>
  <div class="divide-y divide-surface-2">
    {{FEED_ITEMS}}
  </div>
</div>
```

**Feed Item:**
```html
<div class="px-5 py-4 hover:bg-surface-2/30 transition-colors">
  <div class="flex items-start gap-3">
    <div class="w-8 h-8 rounded-full bg-accent/10 flex items-center justify-center text-accent text-sm flex-shrink-0">
      {{ICON}}
    </div>
    <div class="flex-1 min-w-0">
      <p class="text-sm">{{DESCRIPTION}}</p>
      <p class="text-xs text-zinc-500 mt-1">{{TIMESTAMP}}</p>
    </div>
  </div>
</div>
```

## Quick Actions

```html
<div class="bg-surface-1 border border-surface-2 rounded-xl fade-in">
  <div class="px-5 py-4 border-b border-surface-2">
    <h3 class="font-medium">Quick Actions</h3>
  </div>
  <div class="p-3 space-y-2">
    {{ACTION_BUTTONS}}
  </div>
</div>
```

**Action Button:**
```html
<button class="w-full text-left px-4 py-3 rounded-lg bg-surface-2/50 hover:bg-surface-2 transition-colors text-sm flex items-center gap-3">
  <span class="text-accent">{{ICON}}</span>
  <span>{{LABEL}}</span>
</button>
```

## Status Badge

```html
<!-- Active/Success -->
<span class="text-xs px-2 py-1 rounded-full bg-success/10 text-success">Active</span>

<!-- Warning -->
<span class="text-xs px-2 py-1 rounded-full bg-warning/10 text-warning">Pending</span>

<!-- Danger -->
<span class="text-xs px-2 py-1 rounded-full bg-danger/10 text-danger">Overdue</span>

<!-- Neutral -->
<span class="text-xs px-2 py-1 rounded-full bg-surface-2 text-zinc-400">Draft</span>

<!-- Accent -->
<span class="text-xs px-2 py-1 rounded-full bg-accent/10 text-accent">In Progress</span>
```

## Empty State

```html
<div class="bg-surface-1 border border-surface-2 rounded-xl p-12 text-center fade-in">
  <div class="text-4xl mb-4">{{EMOJI}}</div>
  <h3 class="font-medium mb-2">{{TITLE}}</h3>
  <p class="text-sm text-zinc-500 mb-6">{{DESCRIPTION}}</p>
  <button class="bg-accent hover:bg-accent-hover text-white px-4 py-2 rounded-lg text-sm transition-colors">
    {{BUTTON_TEXT}}
  </button>
</div>
```

## Progress Bar

```html
<div class="space-y-2">
  <div class="flex justify-between text-sm">
    <span class="text-zinc-400">{{LABEL}}</span>
    <span>{{PERCENTAGE}}%</span>
  </div>
  <div class="h-2 bg-surface-2 rounded-full overflow-hidden">
    <div class="h-full bg-accent rounded-full transition-all" style="width: {{PERCENTAGE}}%"></div>
  </div>
</div>
```

## Icons (use emoji or text)

Common icons to use inline:
- Tasks: ✓ or "→"
- Email: ✉
- Calendar: 📅
- Money: $
- Users: 👤
- Warning: ⚠
- Chart: 📈
- Document: 📄
- Search: 🔍
- Add: +

Keep icons simple - emoji or single characters work better than importing icon libraries for quick dashboards.
