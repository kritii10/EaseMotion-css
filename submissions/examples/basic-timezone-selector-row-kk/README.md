# Basic Timezone Selector Row

## What it does

This submission adds a CSS-only timezone selector row for profile settings,
team availability pages, scheduling tools, and account preference screens.

It shows a city shortcut, timezone name, region helper text, UTC offset, working
hours, and selected or available state in one compact reusable row.

## How to use it

Add the base row class with optional `is-selected` state:

```html
<article class="basic-timezone-selector-row is-selected">
  <span class="timezone-icon" aria-hidden="true">NY</span>
  <div class="timezone-copy">
    <strong>New York</strong>
    <p>Eastern Time, United States</p>
  </div>
  <span class="timezone-offset">UTC-04:00</span>
  <span class="timezone-hours">9 AM - 5 PM</span>
  <span class="timezone-state">Selected</span>
</article>
```

## Why it fits EaseMotion CSS

It fits EaseMotion CSS because it is human-readable, composable, and useful in
common settings interfaces. Developers can reuse the row in profile forms,
scheduling panels, admin dashboards, and onboarding flows while keeping the
implementation lightweight and CSS-only.

## Included features

- City shortcut icon block
- Timezone name and region helper text
- UTC offset pill
- Working hours pill
- Selected and available state styling
- Subtle hover slide interaction
- Selected side accent
- Long text truncation for compact layouts
- Responsive wrapping on smaller screens
- Pure HTML and CSS implementation

## Files

- `demo.html` - self-contained browser demo
- `style.css` - raw CSS for the timezone selector row
- `README.md` - usage and contribution context
