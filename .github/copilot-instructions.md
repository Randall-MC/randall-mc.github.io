# Copilot instructions for randall-mc.github.io

Summary
- This repository is a simple static personal portfolio site (HTML, CSS, minimal JS) intended for deployment to GitHub Pages.
- Current files: index.html, plan.txt, README.md. Expect additional pages (resources.html), /styles, /scripts, /assets as the project grows.

Build / test / lint
- No build, test or lint commands are configured in this repo.
- Quick local preview: run a simple static server from the repo root:
  - Python 3:  python -m http.server 8000
  - Node (if available):  npx http-server -c-1 .
- Single-file edit preview: open index.html directly in the browser for quick checks.

High-level architecture
- Static site: index.html is the entry point. Add other pages at the repo root (e.g., resources.html).
- Recommended folders (follow these conventions if added):
  - /assets/ — images and static media
  - /styles/ — CSS files (variables, components, layout)
  - /scripts/ — JS modules (keep behavior minimal)
- Deploy: use GitHub Pages (branch: main or gh-pages) — no build step required.

Key conventions for contributors
- Mobile-first, responsive layout and semantic HTML. Use <header>, <main>, <section>, <nav>, <footer>.
- Color theme: prioritize blue tones. Centralize colors in CSS variables (e.g. --color-primary).
- Image handling: include alt text for accessibility. Use optimized images and placeholders when assets are not provided.
- Project entries: each project should have a preview image, short description, and optional link. Name project files consistently: projects/<slug>.

Incorporated docs
- README.md contains only the repo title. No CONTRIBUTING or other assistant configs were found to incorporate.

MCP servers
- Would you like configuration for any MCP servers (e.g., Playwright for UI tests)? Reply if you want setup added.

If you want this adjusted (language, added commands, or more integrations), say which areas to expand.