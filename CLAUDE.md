# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a static personal portfolio website for Michal Demczyszak (michaldemczyszak.com). The site is a single-page HTML landing page with social media links and a background image. No build process, dependencies, or tests are required.

## Architecture

**Static site**: The site is `index.html` with `styles.css`, `script.js` and `playground.js`. No build tools or JS framework. All icons are inline SVG.

**Assets**:
- `favicon.svg` - Site favicon

**Social Links**: The site displays links to:
- Email (gmail)
- Blog (sharepointdevelopmentblog.wordpress.com)
- LinkedIn
- GitHub
- Instagram

## Deployment

The site is deployed automatically on push to main via **GitHub Pages** (`.github/workflows/static.yml`), which deploys the entire repository root.

Custom domain: `michaldemczyszak.com` (configured in CNAME)

## Development

Since this is a static HTML site:
- Edit `index.html` directly for content/style changes
- Replace image assets as needed
- No build, compile, or test commands required
- Test locally by opening `index.html` in a browser or using a simple HTTP server:
  ```bash
  python3 -m http.server 8000
  ```

## File Structure

- `index.html` - Main HTML page
- `styles.css` - Site styles
- `script.js` - Typed role, scroll reveal, nav toggle, stack filter, terraform-apply contact terminal, background music
- `playground.js` - Worker bots (drag/throw, hire, coffee), hanging/painter/sitter bots, interactive hero shell, big marquee, matrix rain, confetti
- `favicon.svg` - Site favicon ("M_" terminal-style)
- `apple-touch-icon.png` - 180×180 iOS home-screen icon
- `og-image.png` - 1200×630 social link-preview image (referenced by og:image / twitter:image)
- `CNAME` - Custom domain configuration
- `robots.txt`, `sitemap.xml` - SEO
- `.github/workflows/` - CI/CD configurations
