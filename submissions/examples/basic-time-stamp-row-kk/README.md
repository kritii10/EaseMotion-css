# Basic Time Stamp Row

## What it does

This submission adds a simple CSS-only timestamp row for showing an event title, short description, and time label in one compact layout.

It works well in activity feeds, notification panels, audit logs, project updates, message previews, and dashboard timelines.

## How to use it

Add the utility class to a row containing event text and a time label:

```html
<div class="basic-time-stamp-row">
  <div>
    <strong>Project updated</strong>
    <p>New files were added to the workspace.</p>
  </div>
  <time datetime="2026-08-12">Today</time>
</div>
```

## Why it fits EaseMotion CSS

It fits EaseMotion CSS because it is human-readable, composable, and solves a common frontend layout need. Developers can reuse the same row pattern inside cards, lists, sidebars, dashboards, and profile sections without JavaScript or external libraries.

## Included features

- Event title, description, and timestamp layout
- Right-side pill-style time label
- Divider support between rows
- Responsive stacked layout on small screens
- Semantic `time` element usage
- Pure HTML and CSS implementation

## Files

- `demo.html` - self-contained browser demo
- `style.css` - raw CSS for the timestamp row
- `README.md` - usage and contribution context
