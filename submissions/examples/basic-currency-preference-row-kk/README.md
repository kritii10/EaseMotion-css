# Basic Currency Preference Row

## What it does

This submission adds a simple CSS-only currency preference row for billing
settings, checkout pages, invoice panels, account preferences, and subscription
configuration screens.

It displays a currency marker, currency name, helper copy, and preference state
in one compact row.

## How to use it

Add the base row class with a currency marker, copy, and state pill:

```html
<article class="basic-currency-preference-row is-selected">
  <span class="currency-mark" aria-hidden="true">INR</span>
  <div class="currency-copy">
    <strong>Indian Rupee</strong>
    <p>Used for invoices, taxes, and local billing summaries.</p>
  </div>
  <span class="currency-state">Default</span>
</article>
```

## Why it fits EaseMotion CSS

It fits EaseMotion CSS because it is readable, composable, and useful across
common billing and account settings interfaces. The row can be used inside
checkout cards, invoice panels, subscription settings, and account preferences
while staying lightweight and CSS-only.

## Included features

- Default, available, and beta currency states
- INR, USD, and EUR currency examples
- Currency marker, helper copy, and state pill layout
- Selected row styling
- Text truncation for long helper copy
- Subtle hover lift interaction
- Responsive wrapping on small screens
- Pure HTML and CSS implementation

## Files

- `demo.html` - self-contained browser demo
- `style.css` - raw CSS for the currency preference row
- `README.md` - usage and contribution context
