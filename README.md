# Dio Nanda Pratama Hidayat — Portfolio

Personal portfolio website. A single static page: no build step, no backend, and no external requests at runtime apart from the LinkedIn link.

## Structure

```
index.html                       the whole page (HTML, CSS, JS)
assets/
  images/
    portrait.jpg                 hero portrait (336 × 336)
    og-image.jpg                 social sharing preview (1200 × 630)
    favicon.svg                  browser tab icon
    apple-touch-icon.png         home-screen icon
  fonts/                         IBM Plex Sans and Mono (WOFF2, self-hosted)
    OFL.txt                      font licence (SIL Open Font License 1.1)
  docs/
    CV_Dio_Nanda_Pratama_Hidayat.pdf   public CV (phone number omitted)
README.md
```

All paths are relative, so the site works at `https://<username>.github.io/<repository>/`.

## After the first deployment

1. **Social preview image.** In `index.html`, change
   `<meta property="og:image" content="assets/images/og-image.jpg">`
   to the full address, for example
   `https://<username>.github.io/<repository>/assets/images/og-image.jpg`.
2. **Canonical URL (optional).** Add inside `<head>`:
   `<link rel="canonical" href="https://<username>.github.io/<repository>/">`
   and `<meta property="og:url" content="https://<username>.github.io/<repository>/">`.

## Updating the CV

Replace `assets/docs/CV_Dio_Nanda_Pratama_Hidayat.pdf` with a new file of the same name and commit.
The `CONTACT` list near the bottom of `index.html` controls the contact rows; the CV entry accepts either an `https://` link or a PDF inside `assets/docs/`. An entry with an empty value is hidden.

## Credits

Typeface: IBM Plex, © IBM Corp., licensed under the SIL Open Font License 1.1 (see `assets/fonts/OFL.txt`).
