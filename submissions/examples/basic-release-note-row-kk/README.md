# Basic Release Note Row

## What it does

This submission adds a simple CSS-only release note row for changelog pages,
documentation updates, product release notes, dashboard announcements, and
update feeds.

It displays a release marker, update title, helper copy, release type, and
publish date in one compact row.

## How to use it

Add the base row class with marker, copy, type, and date:

```html
<article class="basic-release-note-row">
  <span class="release-mark is-feature" aria-hidden="true">F</span>
  <div class="release-copy">
    <strong>New dashboard filters</strong>
    <p>Added saved views for faster analytics review.</p>
  </div>
  <span class="release-type is-feature">Feature</span>
  <span class="release-date">Aug 13</span>
</article>
```

## Why it fits EaseMotion CSS

It fits EaseMotion CSS because it is readable, composable, and useful across
documentation and product update interfaces. The row can be used in changelogs,
release notes, dashboard announcements, and docs pages while staying
lightweight and CSS-only.

## Included features

- Feature, fix, and improvement release states
- Release marker, update copy, type pill, and date pill layout
- Text truncation for long release descriptions
- Subtle hover lift interaction
- Responsive two-column wrapping on small screens
- Pure HTML and CSS implementation

## Files

- `demo.html` - self-contained browser demo
- `style.css` - raw CSS for the release note row
- `README.md` - usage and contribution context
