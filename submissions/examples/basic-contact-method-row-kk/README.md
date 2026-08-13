# Basic Contact Method Row

## What it does

This submission adds a simple CSS-only contact method row for account settings,
profile panels, onboarding forms, admin review screens, and verification pages.

It presents a contact icon, method label, contact value, and state pill in one
compact row.

## How to use it

Add the base row class with contact copy and an optional state modifier:

```html
<article class="basic-contact-method-row">
  <span class="contact-icon" aria-hidden="true">@</span>
  <div class="contact-copy">
    <strong>Primary email</strong>
    <p>kriti@example.com</p>
  </div>
  <span class="contact-state is-verified">Verified</span>
</article>
```

## Why it fits EaseMotion CSS

It fits EaseMotion CSS because it is readable, composable, and useful across
common account and profile interfaces. The component keeps contact details easy
to scan while using a subtle hover motion and pure CSS.

## Included features

- Email, phone, and backup contact examples
- Verified, pending, and optional state pills
- Compact icon and copy layout
- Text truncation for long contact values
- Subtle hover lift interaction
- Responsive wrapping on small screens
- Pure HTML and CSS implementation

## Files

- `demo.html` - self-contained browser demo
- `style.css` - raw CSS for the contact method row
- `README.md` - usage and contribution context
