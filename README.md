# SOLACE — Web IDE Prototype

A polished black-and-white browser-based IDE prototype for **Solace**, an RHN Studios product.

## Included
- Landing page
- Sign up and login flow
- Dashboard and project management
- HTML/CSS/JavaScript, React, Node.js and Python starter projects
- IDE-style workspace with multi-file editing
- Safe browser preview for HTML/CSS/JavaScript
- Output panel and honest Coming Soon AI state
- Settings, Terms and Privacy routes
- Responsive design
- Official Solace logo in `assets/`

## Run / deploy
This is dependency-free. Upload the folder contents to a static host such as Netlify, or test locally with a static server:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Important production note
Authentication and project persistence in this prototype use browser `localStorage` so the ZIP can run without a backend. This is **not production-grade authentication**. Before public launch, replace it with a real backend, secure password hashing, database/project storage, server-side AI proxying, and an isolated code-execution service.

Tagline: **Your development environment. Anywhere.**

Brand credit: **An RHN Studios Product**


## Visual upgrade
- Added a prominent Discord Support button linking to the Solace Discord server.
- Added a floating Discord Support button on the landing page.
- Added subtle entrance animations, hover states, glow effects, focus states, and reduced-motion support.
- Added the supplied Solace logo as the favicon and packaged it under `assets/`.
