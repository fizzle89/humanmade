# Human made

Certificates for work you made yourself. Fingerprint a deliverable, record a declaration, and get a certificate and badge that anyone can check.

Live: https://fizzle89.github.io/humanmade/

## What it does

- Fingerprints a file in the browser, records your declaration (name, date, statement) and issues a certificate page plus a badge.
- `verify.html` re hashes a file and checks it against a certificate, so a recipient can confirm the file has not changed.

## How it works

- Static HTML, CSS and vanilla JavaScript: `index.html`, `verify.html`, `app.js`, `style.css`.
- Hashing and certificate rendering happen in the browser. Files never upload.
- There is no server and no public ledger, so a certificate is self contained: it proves a file matches the fingerprint printed in the certificate, and it proves nothing about who issued it. The value is in the declaration being in writing and the file being checkable later.

## Run

Open `index.html`, or serve the folder with `python3 -m http.server`.

## State

Live. The free tier issues one certificate marked SAMPLE. The paid tier is a link on the page, and there is no backend behind it, so a buyer keeps their own copy of the certificate.
