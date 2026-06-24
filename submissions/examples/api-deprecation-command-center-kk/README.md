# API Deprecation Command Center Showcase

## What it does

This submission creates a CSS-only API deprecation command center for tracking legacy endpoint sunsets, downstream consumer adoption, migration blockers, and rollout phases. It combines multiple connected sections into one advanced operational showcase for platform, internal tooling, and developer-experience interfaces.

## How to use it

Use endpoint cards with status pills, progress tracks, and supporting panels for compatibility and consumer impact:

```html
<article class="endpoint-card critical">
  <div class="card-top">
    <span class="endpoint-group">Payments API</span>
    <span class="status-pill deprecated">Deprecated</span>
  </div>
  <h3>/v1/charges</h3>
  <p>Legacy endpoint scheduled for removal.</p>
  <div class="progress-track">
    <span style="width: 72%"></span>
  </div>
</article>
```

## Why it fits EaseMotion CSS

It fits EaseMotion CSS because it is human-readable, animation-forward, and composable. The layout uses clear sectioning, status-driven styling, subtle motion, and reusable structural patterns that can be adapted to admin dashboards, platform tooling, deprecation notices, and migration coordination interfaces.

## Included advanced features

- Multi-section command center layout
- Endpoint deprecation status cards
- Consumer impact tracking panel
- Migration progress indicators
- Compatibility and readiness matrix
- Sunset timeline visualization
- Risk and blocker register
- Responsive dashboard-style structure

## Files

- `demo.html` - self-contained demo that opens directly in a browser
- `style.css` - raw CSS for the API deprecation showcase
- `README.md` - usage and contribution context
