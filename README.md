# PGLN website

A responsive, static portfolio site for PGLN, built with HTML, CSS, and a small JavaScript menu controller.

## Live site

https://dj50rmzbflk1j.cloudfront.net/

## Files

- `index.html` — portfolio and packages
- `styles.css` — responsive layout, artwork, and motion
- `script.js` — mobile navigation and reveal transitions
- `privacy.html` — privacy policy
- `pgln-logo.png` — PGLN 26 logo asset

The project showcase links to live work. The privacy policy reflects the current site behavior and should be updated if analytics, forms, or other data collection are added.

## Hosting

The site is hosted in a private S3 bucket in `af-south-1`, with CloudFront providing HTTPS and redirecting HTTP visitors. Upload files with AWS CLI using the configured deployment profile:

```powershell
aws s3 sync . s3://pgln-website-2026-af-south-904560149590 --exclude ".git/*" --exclude ".git"
```

