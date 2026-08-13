# Basic Progress Stat Chip

## What it does

This submission adds a small CSS-only progress stat chip for dashboards,
profile summaries, analytics cards, onboarding progress, and task overview
sections.

It combines a label, value, and progress fill in one compact reusable component.

## How to use it

Add the base chip class and one color/state modifier:

```html
<article class="basic-progress-stat-chip is-positive">
  <span class="stat-label">Profile</span>
  <strong>82%</strong>
  <span class="stat-track" aria-hidden="true">
    <span class="stat-fill" style="--value: 82%"></span>
  </span>
</article>
```

## Why it fits EaseMotion CSS

It fits EaseMotion CSS because it is readable, reusable, and animation-first.
Developers can compose it inside cards, dashboards, onboarding panels, and
profile pages while keeping the implementation lightweight and CSS-only.

## Included features

- Positive, warning, and info variants
- Label, metric value, and progress bar layout
- CSS variable-powered fill width
- Hover lift micro-interaction
- Animated progress fill on load
- Responsive single-column layout on small screens
- Pure HTML and CSS implementation

## Files

- `demo.html` - self-contained browser demo
- `style.css` - raw CSS for the progress stat chip
- `README.md` - usage and contribution context
