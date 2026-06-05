# Best Man Speech Generator AI - Support Site

Static support pages for the Best Man Speech Generator AI iOS app.

## Pages

- `index.html` - Support/Contact page
- `privacy.html` - Privacy Policy
- `terms.html` - Terms of Service

## Deployment

This site is deployed via GitHub Pages.

**URLs:**
- Support: `https://meharpalbasi.github.io/bestman-speech-app/`
- Privacy: `https://meharpalbasi.github.io/bestman-speech-app/privacy.html`
- Terms: `https://meharpalbasi.github.io/bestman-speech-app/terms.html`

## App Store Connect

Use these URLs in App Store Connect:
- **Support URL:** `https://meharpalbasi.github.io/bestman-speech-app/`
- **Privacy Policy URL:** `https://meharpalbasi.github.io/bestman-speech-app/privacy.html`

## Maintenance Checklist

Before changing App Store metadata, purchase copy, or AI disclosure text:

- Confirm support, privacy, and terms URLs still load on GitHub Pages.
- Keep purchase pricing in `terms.html` aligned with App Store Connect.
- Keep AI processing language in `privacy.html` aligned with the live app.
- Mention RevenueCat/Apple restore-purchase behaviour anywhere purchase support is described.
- Validate the static pages locally:

```bash
tidy -qe index.html privacy.html terms.html
```

`tidy` may warn about HTML5 meta/style attributes; treat new structural errors as blockers.
