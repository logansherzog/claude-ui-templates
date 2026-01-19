# Report Components

Use these components when generating reports. Optimized for both screen and print.

## Key Metric (for grid)

```html
<div class="bg-surface-1 border border-surface-2 rounded-xl p-5 text-center">
  <div class="text-2xl font-semibold">{{VALUE}}</div>
  <div class="text-sm text-zinc-400 mt-1">{{LABEL}}</div>
  <div class="text-xs text-{{COLOR}} mt-2">{{CHANGE}}</div>
</div>
```

Colors: `success`, `danger`, `zinc-500`

## Section

```html
<section class="mb-12">
  <h2 class="text-lg font-semibold mb-4">{{SECTION_TITLE}}</h2>
  {{SECTION_CONTENT}}
</section>
```

## Paragraph

```html
<p class="text-zinc-300 leading-relaxed mb-4">{{TEXT}}</p>
```

## Bullet List

```html
<ul class="space-y-2 text-zinc-300 mb-6">
  <li class="flex items-start gap-2">
    <span class="text-accent mt-1">•</span>
    <span>{{ITEM}}</span>
  </li>
</ul>
```

## Numbered List

```html
<ol class="space-y-2 text-zinc-300 mb-6 list-decimal list-inside">
  <li>{{ITEM}}</li>
</ol>
```

## Data Table

```html
<div class="bg-surface-1 border border-surface-2 rounded-xl overflow-hidden mb-6">
  <table class="w-full">
    <thead>
      <tr class="border-b border-surface-2 bg-surface-2/30">
        <th class="text-left px-4 py-3 text-sm font-medium text-zinc-400">{{COL1}}</th>
        <th class="text-left px-4 py-3 text-sm font-medium text-zinc-400">{{COL2}}</th>
        <th class="text-right px-4 py-3 text-sm font-medium text-zinc-400">{{COL3}}</th>
      </tr>
    </thead>
    <tbody class="divide-y divide-surface-2">
      {{ROWS}}
    </tbody>
  </table>
</div>
```

**Table Row:**
```html
<tr>
  <td class="px-4 py-3 text-sm">{{VAL1}}</td>
  <td class="px-4 py-3 text-sm text-zinc-400">{{VAL2}}</td>
  <td class="px-4 py-3 text-sm text-right">{{VAL3}}</td>
</tr>
```

**Table Footer Row (totals):**
```html
<tr class="bg-surface-2/30 font-medium">
  <td class="px-4 py-3 text-sm">{{LABEL}}</td>
  <td class="px-4 py-3 text-sm"></td>
  <td class="px-4 py-3 text-sm text-right">{{TOTAL}}</td>
</tr>
```

## Callout Box

```html
<div class="bg-accent/5 border border-accent/20 rounded-xl p-5 mb-6">
  <div class="flex items-start gap-3">
    <span class="text-accent text-xl">💡</span>
    <div>
      <p class="font-medium mb-1">{{TITLE}}</p>
      <p class="text-sm text-zinc-400">{{CONTENT}}</p>
    </div>
  </div>
</div>
```

**Variants:**
- Info (default): `bg-accent/5 border-accent/20`
- Success: `bg-success/5 border-success/20`
- Warning: `bg-warning/5 border-warning/20`
- Danger: `bg-danger/5 border-danger/20`

## Quote / Highlight

```html
<blockquote class="border-l-4 border-accent pl-4 py-2 my-6 italic text-zinc-300">
  "{{QUOTE}}"
  <cite class="block text-sm text-zinc-500 mt-2 not-italic">— {{ATTRIBUTION}}</cite>
</blockquote>
```

## Comparison (Before/After, This/Last)

```html
<div class="grid grid-cols-2 gap-4 mb-6">
  <div class="bg-surface-1 border border-surface-2 rounded-xl p-5">
    <div class="text-sm text-zinc-500 mb-2">{{LABEL_1}}</div>
    <div class="text-2xl font-semibold">{{VALUE_1}}</div>
  </div>
  <div class="bg-surface-1 border border-surface-2 rounded-xl p-5">
    <div class="text-sm text-zinc-500 mb-2">{{LABEL_2}}</div>
    <div class="text-2xl font-semibold text-success">{{VALUE_2}}</div>
  </div>
</div>
```

## Simple Chart (CSS-based bar chart)

```html
<div class="bg-surface-1 border border-surface-2 rounded-xl p-5 mb-6">
  <h4 class="text-sm font-medium mb-4">{{CHART_TITLE}}</h4>
  <div class="space-y-3">
    {{CHART_BARS}}
  </div>
</div>
```

**Chart Bar:**
```html
<div>
  <div class="flex justify-between text-sm mb-1">
    <span class="text-zinc-400">{{LABEL}}</span>
    <span>{{VALUE}}</span>
  </div>
  <div class="h-3 bg-surface-2 rounded-full overflow-hidden">
    <div class="h-full bg-accent rounded-full" style="width: {{PERCENTAGE}}%"></div>
  </div>
</div>
```

## Page Break (for print)

```html
<div class="print-break"></div>
```

## Two Column Layout

```html
<div class="grid grid-cols-2 gap-8 mb-6">
  <div>{{LEFT_CONTENT}}</div>
  <div>{{RIGHT_CONTENT}}</div>
</div>
```

## Timeline

```html
<div class="space-y-4 mb-6">
  {{TIMELINE_ITEMS}}
</div>
```

**Timeline Item:**
```html
<div class="flex gap-4">
  <div class="flex flex-col items-center">
    <div class="w-3 h-3 rounded-full bg-accent"></div>
    <div class="w-0.5 h-full bg-surface-2"></div>
  </div>
  <div class="pb-6">
    <p class="text-sm text-zinc-500 mb-1">{{DATE}}</p>
    <p class="font-medium">{{TITLE}}</p>
    <p class="text-sm text-zinc-400 mt-1">{{DESCRIPTION}}</p>
  </div>
</div>
```

## Recommendations / Next Steps

```html
<div class="bg-surface-1 border border-surface-2 rounded-xl p-6 mb-6">
  <h3 class="font-medium mb-4">Recommendations</h3>
  <div class="space-y-3">
    {{RECOMMENDATION_ITEMS}}
  </div>
</div>
```

**Recommendation Item:**
```html
<div class="flex items-start gap-3">
  <span class="w-6 h-6 rounded-full bg-accent/10 text-accent text-sm flex items-center justify-center flex-shrink-0">{{NUMBER}}</span>
  <div>
    <p class="font-medium">{{TITLE}}</p>
    <p class="text-sm text-zinc-400 mt-1">{{DESCRIPTION}}</p>
  </div>
</div>
```
