# Basic Deadline Reminder Chip

## What it does

This submission adds a simple CSS-only deadline reminder chip for task cards,
project dashboards, assignment lists, event schedules, and review queues.

It helps users quickly scan whether an item is due today, coming soon, or
overdue.

## How to use it

Add the base chip class with a state modifier:

```html
<span class="basic-deadline-chip is-today">
  <span class="deadline-dot" aria-hidden="true"></span>
  Due today
</span>
```

## Why it fits EaseMotion CSS

It fits EaseMotion CSS because it is human-readable, composable, and useful in
common frontend layouts. The component adds a subtle visual signal and hover
motion while staying lightweight, reusable, and CSS-only.

## Included features

- Today, soon, and overdue deadline states
- Compact pill layout
- Glowing status dot
- Task row examples
- Subtle hover lift interaction
- Responsive stacking on small screens
- Pure HTML and CSS implementation

## Files

- `demo.html` - self-contained browser demo
- `style.css` - raw CSS for the deadline reminder chip
- `README.md` - usage and contribution context
