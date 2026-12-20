# AGENTS.md

Guidance for AI coding agents working in this repository.
This repo (`leoyehai/leoyehai.github.io`, the only portfolio repo) is
Xin-Kuan Yeh's LinkedIn portfolio page for the AAIF Ambassador Program.
He is applying for the January 2027 intake; do not claim a conferred
ambassador title, AAIF membership, or maintainership.

## Repository layout

- `README.md` — portfolio summary shown on the repo page
- `index.html` — single self-contained GitHub Pages site; no build step,
  no external dependencies, no tracking
- `DEPLOY.md` — publishing instructions and polish checklist

## Rules

- **Public-safe only.** Never add customer data, internal project codenames,
  tenant names, IP addresses, credentials, tokens, or internal screenshots.
- **Honest status.** AAIF project status (Building / Practicing / Evaluating /
  Studying / Watching) must reflect real hands-on work. Do not claim AAIF
  membership, maintainership, or upstream contributions that do not exist.
- **No fake data.** No invented repositories, stars, metrics, employers,
  titles, or certifications. If a fact is unverified, leave it out.
- **Simple and clear.** White background, IBM-style blue (`#0f62fe`),
  square corners, anomalies-and-next-steps information hierarchy.
  Mobile must not overflow or cut off button text.
- **Accessibility.** Semantic HTML, sufficient contrast, works without
  JavaScript.
- Keep the LinkedIn link (`https://www.linkedin.com/in/xinkuan`) as the
  primary contact path.

## Verification before committing

1. Open `index.html` at desktop and mobile widths; check for overflow.
2. Grep the repo for secrets and internal codenames.
3. Confirm every external link resolves.
