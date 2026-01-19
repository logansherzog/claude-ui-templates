# Form Components

Use these components when generating forms. Copy and customize as needed.

## Text Input

```html
<div>
  <label class="block text-sm font-medium mb-2">{{LABEL}}</label>
  <input
    type="text"
    name="{{NAME}}"
    placeholder="{{PLACEHOLDER}}"
    class="w-full bg-surface-0 border border-surface-2 rounded-lg px-4 py-3 text-sm transition-all"
    {{REQUIRED}}
  />
  <p class="text-xs text-zinc-500 mt-1.5">{{HELPER_TEXT}}</p>
</div>
```

## Email Input

```html
<div>
  <label class="block text-sm font-medium mb-2">{{LABEL}}</label>
  <input
    type="email"
    name="{{NAME}}"
    placeholder="you@example.com"
    class="w-full bg-surface-0 border border-surface-2 rounded-lg px-4 py-3 text-sm transition-all"
    {{REQUIRED}}
  />
</div>
```

## Textarea

```html
<div>
  <label class="block text-sm font-medium mb-2">{{LABEL}}</label>
  <textarea
    name="{{NAME}}"
    rows="4"
    placeholder="{{PLACEHOLDER}}"
    class="w-full bg-surface-0 border border-surface-2 rounded-lg px-4 py-3 text-sm transition-all resize-none"
    {{REQUIRED}}
  ></textarea>
</div>
```

## Select Dropdown

```html
<div>
  <label class="block text-sm font-medium mb-2">{{LABEL}}</label>
  <select
    name="{{NAME}}"
    class="w-full bg-surface-0 border border-surface-2 rounded-lg px-4 py-3 text-sm transition-all"
    {{REQUIRED}}
  >
    <option value="" disabled selected>{{PLACEHOLDER}}</option>
    {{OPTIONS}}
  </select>
</div>
```

**Option:**
```html
<option value="{{VALUE}}">{{LABEL}}</option>
```

## Checkbox

```html
<div class="flex items-start gap-3">
  <input
    type="checkbox"
    id="{{ID}}"
    name="{{NAME}}"
    class="mt-1 w-4 h-4 rounded border-surface-2 bg-surface-0 text-accent focus:ring-accent focus:ring-offset-0"
  />
  <label for="{{ID}}" class="text-sm text-zinc-300">
    {{LABEL}}
  </label>
</div>
```

## Radio Group

```html
<div>
  <label class="block text-sm font-medium mb-3">{{GROUP_LABEL}}</label>
  <div class="space-y-3">
    {{RADIO_OPTIONS}}
  </div>
</div>
```

**Radio Option:**
```html
<div class="flex items-center gap-3">
  <input
    type="radio"
    id="{{ID}}"
    name="{{NAME}}"
    value="{{VALUE}}"
    class="w-4 h-4 border-surface-2 bg-surface-0 text-accent focus:ring-accent focus:ring-offset-0"
  />
  <label for="{{ID}}" class="text-sm text-zinc-300">{{LABEL}}</label>
</div>
```

## Number Input

```html
<div>
  <label class="block text-sm font-medium mb-2">{{LABEL}}</label>
  <input
    type="number"
    name="{{NAME}}"
    placeholder="{{PLACEHOLDER}}"
    min="{{MIN}}"
    max="{{MAX}}"
    class="w-full bg-surface-0 border border-surface-2 rounded-lg px-4 py-3 text-sm transition-all"
    {{REQUIRED}}
  />
</div>
```

## Date Input

```html
<div>
  <label class="block text-sm font-medium mb-2">{{LABEL}}</label>
  <input
    type="date"
    name="{{NAME}}"
    class="w-full bg-surface-0 border border-surface-2 rounded-lg px-4 py-3 text-sm transition-all"
    {{REQUIRED}}
  />
</div>
```

## File Upload

```html
<div>
  <label class="block text-sm font-medium mb-2">{{LABEL}}</label>
  <div class="border-2 border-dashed border-surface-2 rounded-lg p-8 text-center hover:border-accent/50 transition-colors">
    <input type="file" name="{{NAME}}" class="hidden" id="{{ID}}" {{ACCEPT}} />
    <label for="{{ID}}" class="cursor-pointer">
      <div class="text-2xl mb-2">📁</div>
      <p class="text-sm text-zinc-400">Click to upload or drag and drop</p>
      <p class="text-xs text-zinc-500 mt-1">{{FILE_TYPES}}</p>
    </label>
  </div>
</div>
```

## Form Section Divider

```html
<div class="border-t border-surface-2 pt-6 mt-6">
  <h3 class="text-sm font-medium text-zinc-400 uppercase tracking-wider mb-4">{{SECTION_TITLE}}</h3>
</div>
```

## Two Column Layout

```html
<div class="grid grid-cols-2 gap-4">
  {{FIELD_1}}
  {{FIELD_2}}
</div>
```

## Error State

Add to any input:
```html
class="... border-danger focus:border-danger"
```

Error message:
```html
<p class="text-xs text-danger mt-1.5">{{ERROR_MESSAGE}}</p>
```

## Success Message (post-submit)

```html
<div class="bg-success/10 border border-success/20 rounded-lg p-4 text-center">
  <div class="text-2xl mb-2">✓</div>
  <p class="text-success font-medium">{{SUCCESS_TITLE}}</p>
  <p class="text-sm text-zinc-400 mt-1">{{SUCCESS_MESSAGE}}</p>
</div>
```
