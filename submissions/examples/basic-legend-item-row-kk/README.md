# Basic Legend Item Row

## What it does

This submission adds a simple CSS-only legend item row for charts, status keys, dashboards, reports, and compact data summaries.

It aligns a color marker, legend label, supporting description, and optional count in one reusable row.

## How to use it

Add the utility class to a row containing a marker, copy, and optional count:

```html
<div class="basic-legend-item-row">
  <span class="legend-dot is-success" aria-hidden="true"></span>
  <div class="legend-copy">
    <strong>Completed</strong>
    <p>Items that passed review successfully.</p>
  </div>
  <span class="legend-count">42</span>
</div>
```

## Why it fits EaseMotion CSS

It fits EaseMotion CSS because it is human-readable, composable, and useful across dashboards, report panels, status cards, chart summaries, and admin interfaces. It keeps legend information easy to scan with pure HTML and CSS.

## Included features

- Color marker, label, helper copy, and count layout
- Success, warning, and info marker examples
- Divider support between rows
- Text truncation for long helper copy
- Responsive spacing on small screens
- Pure HTML and CSS implementation

## Files

- `demo.html` - self-contained browser demo
- `style.css` - raw CSS for the legend item row
- `README.md` - usage and contribution context
