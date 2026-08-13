# Basic Audit Event Row

## What it does

This submission adds a simple CSS-only audit event row for admin activity logs,
security dashboards, workspace settings, permission history, and account review
screens.

It displays actor initials, event title, helper copy, event time, and event
state in one compact row.

## How to use it

Add the base row class with actor, copy, time, and state:

```html
<article class="basic-audit-event-row">
  <span class="audit-avatar" aria-hidden="true">KR</span>
  <div class="audit-copy">
    <strong>Workspace role updated</strong>
    <p>Kriti changed Aman from Viewer to Editor.</p>
  </div>
  <span class="audit-time">2m ago</span>
  <span class="audit-state is-update">Update</span>
</article>
```

## Why it fits EaseMotion CSS

It fits EaseMotion CSS because it is readable, composable, and useful across
common admin and security interfaces. The row can be used inside activity
feeds, audit panels, account review screens, and workspace dashboards while
staying lightweight and CSS-only.

## Included features

- Update, create, and warning event states
- Actor initials and event copy layout
- Time pill and event state pill
- Text truncation for long audit descriptions
- Subtle hover lift interaction
- Responsive two-column wrapping on small screens
- Pure HTML and CSS implementation

## Files

- `demo.html` - self-contained browser demo
- `style.css` - raw CSS for the audit event row
- `README.md` - usage and contribution context
