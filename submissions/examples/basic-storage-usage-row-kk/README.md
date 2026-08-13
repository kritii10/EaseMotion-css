# Basic Storage Usage Row

## What it does

This submission adds a simple CSS-only storage usage row for account settings,
cloud dashboards, quota panels, admin pages, and project usage screens.

It presents a storage category icon, category name, helper text, progress meter,
usage percentage, and capacity state in one compact reusable row.

## How to use it

Add the base row class with an icon, copy area, meter, value label, and state
pill:

```html
<article class="basic-storage-usage-row">
  <span class="storage-icon is-safe" aria-hidden="true">IM</span>
  <div class="storage-copy">
    <strong>Images</strong>
    <p>1.8 GB used from uploaded media files.</p>
    <span class="storage-meter">
      <span class="storage-fill is-safe"></span>
    </span>
  </div>
  <span class="storage-value">36%</span>
  <span class="storage-state is-safe">Healthy</span>
</article>
```

## Why it fits EaseMotion CSS

It fits EaseMotion CSS because it is readable, composable, and useful in common
dashboard and account interfaces. The row can be reused inside usage cards,
quota panels, storage dashboards, and admin settings while staying lightweight
and CSS-only.

## Included features

- Safe, watch, and almost-full storage states
- Inline progress meter for usage percentage
- Storage category icon and quota metadata
- Long text truncation for usage descriptions
- Subtle hover slide and side accent
- Responsive wrapping on smaller screens
- Pure HTML and CSS implementation

## Files

- `demo.html` - self-contained browser demo
- `style.css` - raw CSS for the storage usage row
- `README.md` - usage and contribution context
