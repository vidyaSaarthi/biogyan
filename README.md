# BioGyan Classes website

Landing page for Dr. V.S. Raghuvanshi's BioGyan Classes (NEET / Board Biology).

## Deployment

Every push to `master` runs `.github/workflows/deploy.yml`, which uploads the
site to Hostinger (`public_html` of raghuvanshivs.com) over FTP. Only changed
files are uploaded. Progress is visible in the repo's **Actions** tab.

Required repo secrets: `FTP_SERVER`, `FTP_USERNAME`, `FTP_PASSWORD`
(an hPanel FTP account whose directory is `public_html`).
`main.py`, `README.md` and `.github/` are not uploaded.
