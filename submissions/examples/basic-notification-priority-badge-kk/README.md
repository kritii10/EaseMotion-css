# Basic Notification Priority Badge

## What it does

This submission adds a simple CSS-only priority badge for notification lists,
alert panels, inbox rows, admin queues, and dashboard updates.

It gives developers a compact way to show high, medium, low, and informational
priority states without JavaScript or external dependencies.

## How to use it

Add the base badge class with one priority modifier:

```html
<span class="basic-priority-badge priority-high">High</span>
```

## Why it fits EaseMotion CSS

It fits EaseMotion CSS because the class names are readable, the component is
easy to compose with cards and list rows, and the hover lift adds a small
motion-first interaction without making the UI complicated.

## Included features

- High, medium, low, and neutral priority states
- Compact pill badge layout
- Notification row examples
- Subtle hover lift for scan-friendly motion
- Responsive stacking on small screens
- Pure HTML and CSS implementation

## Files

- `demo.html` - self-contained browser demo
- `style.css` - raw CSS for the priority badge
- `README.md` - usage and contribution context
