# Reflection Companion Public Pages

This folder contains the static files intended for a small public GitHub Pages repository.

## Files

- `privacy.html`
- `support.html`
- `styles.css`

## GitHub Pages Setup

1. Create a new **public** GitHub repository, for example:

   `reflection-companion-public`

2. Upload the files from this folder to that public repository.
3. In that repository, go to **Settings -> Pages**.
4. Set source to **Deploy from a branch**.
5. Choose branch `main` and folder `/root`.
6. Save and wait for GitHub Pages to publish.

Expected URLs will look like:

```text
https://cmchengit.github.io/reflection-companion-public/privacy.html
https://cmchengit.github.io/reflection-companion-public/support.html
```

Use the privacy URL in Google Play Console's Privacy Policy field. Use the support URL anywhere Play/App Store asks for support or contact URL.

## Before Public Release

- Replace placeholder contact text in `support.html` with the real support email or URL.
- Review `privacy.html` against the exact app build being submitted.
- Update both pages if accounts, cloud sync, ads, payments, analytics, crash reporting, or production AI logging are added.
