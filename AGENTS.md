# AGENTS.md

## Cursor Cloud specific instructions

This is a static HTML/CSS portfolio website with no build tools, no package manager, no backend, and no test framework.

### Running the development server

Serve the site with any static HTTP server from the repository root:

```
python3 -m http.server 8080
```

Then open `http://localhost:8080/` in a browser to view the site.

### Key notes

- There is no `package.json`, no build step, no linter, and no automated tests.
- The site uses Google Fonts via CDN (`fonts.googleapis.com`); an internet connection is needed for correct font rendering.
- Some file/directory paths contain spaces (e.g. `learns/nanaco trace/`, `works/gelateria/gelateria mako/`). Always quote these paths when referencing them in shell commands.
- All pages are plain HTML/CSS; two `main.js` files exist under `works/` subdirectories for specific project pages.
