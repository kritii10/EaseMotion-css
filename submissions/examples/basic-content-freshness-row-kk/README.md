# Basic Content Freshness Row

## What it does

This submission adds a simple CSS-only content freshness row for documentation
pages, help centers, knowledge bases, changelog notes, and content maintenance
dashboards.

It displays a freshness marker, content title, helper copy, last updated date,
and freshness state in one compact row.

## How to use it

Add the base row class with marker, copy, date, and state:

```html
<article class="basic-content-freshness-row">
  <span class="freshness-mark is-fresh" aria-hidden="true"></span>
  <div class="freshness-copy">
    <strong>Getting started guide</strong>
    <p>Recently reviewed and safe to use for new contributors.</p>
  </div>
  <span class="freshness-date">Aug 13</span>
  <span class="freshness-state is-fresh">Fresh</span>
</article>
```

## Why it fits EaseMotion CSS

It fits EaseMotion CSS because it is readable, composable, and useful across
documentation and content-heavy interfaces. The row can be used inside docs
cards, knowledge bases, changelogs, and maintenance dashboards while staying
lightweight and CSS-only.

## Included features

- Fresh, review, and stale content states
- Glowing freshness marker
- Content title, helper copy, date pill, and state pill layout
- Text truncation for long helper descriptions
- Subtle hover lift interaction
- Responsive two-column wrapping on small screens
- Pure HTML and CSS implementation

## Files

- `demo.html` - self-contained browser demo
- `style.css` - raw CSS for the content freshness row
- `README.md` - usage and contribution context
