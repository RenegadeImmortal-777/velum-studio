# VELUM Studio 2.0 — Editorial Atelier

A fast, **2.1 MB** native C++20 desktop word processor for Windows 10/11 — 100% free, offline-first, zero ads, and zero AI clutter.

## Highlights
- **Universal Publishing:** Native `.docx` import/export, direct Print Preview & PDF export, spec-compliant **EPUB 3** e-book export, and self-contained **AES-256 Encrypted Interactive HTML Readers**.
- **Book & Thesis Binder:** Assemble multi-file chapter folders and compile into `.epub` or `.docx` in one click.
- **Kovrek Live Scribe:** Deep paste sanitizer (strips zero-width markers, Word/PDF tofu glyphs, and hidden placeholders) with timed natural auto-typing.
- **Knowledge & Data Tools:** Live `[[Wiki-Links]]` & Backlinks, Research Scratchpad, Native SVG Flowchart Studio, live `=SUM()`/`=AVG()` table formulas, KaTeX math, and instant `;trigger` text-expander snippets.
- **Security & Accounts:** Windows-style local & Gmail profiles with optional SHA-256 PIN lock, `.velumx` AES-256-GCM encrypted vaults, DPAPI-encrypted free Gmail SMTP sending, and a permission-gated SemVer self-updater.
- **7 Liquid-Glass Studio Themes:** Alabaster Light, Obsidian Dark, Nordic Ink, Midnight Velvet Navy, Emerald Atelier, Amethyst Velvet, and Warm Topaz Ivory.

## Publishing to GitHub Releases + GitHub Pages
1. Upload `VelumStudio-Setup.exe`, `VelumStudio-Portable.zip`, and `update-manifest.json` to **GitHub → Releases → v2.0.0**.
2. Push the contents of `release/site/` (`index.html`, `velum-logo.png`, `velum-phoenix-hero.png`) to your `main` or `gh-pages` branch and enable **Settings → Pages**.
3. The download buttons on `index.html` automatically resolve to your repository's `releases/latest/download/` URLs.
