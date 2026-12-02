# Azure Static Web App Quality Checks

## Goal
Add automated quality checks to a GitHub-connected Azure Static Web App using free, open-source tools.

### Recommended Tools

| Tool | Purpose |
|--------|---------|
| html-validate | HTML validation and best-practice checks |
| stylelint | CSS linting |
| cspell | Spell checking for HTML, CSS, and Markdown |

For a site with fewer than 20 builds per month, the GitHub Actions usage for these checks should be negligible.

---

## Repository Structure

```text
/
├── .github/
│   └── workflows/
│       └── quality.yml
├── cspell.json
├── .stylelintrc.json
├── package.json
├── package-lock.json
├── index.html
└── css/
    └── site.css
```

---

## package.json

Create a package.json in the repository root:

```json
{
  "name": "my-static-site",
  "private": true,
  "scripts": {
    "lint:html": "html-validate \"**/*.html\"",
    "lint:css": "stylelint \"**/*.css\"",
    "spellcheck": "cspell \"**/*.{html,css,md}\""
  },
  "devDependencies": {
    "cspell": "^9",
    "html-validate": "^10",
    "stylelint": "^16",
    "stylelint-config-standard": "^38"
  }
}
```

Install dependencies locally once:

```bash
npm install
```

Commit both:

```text
package.json
package-lock.json
```

---

## Stylelint Configuration

File: `.stylelintrc.json`

```json
{
  "extends": "stylelint-config-standard"
}
```

---

## CSpell Configuration

File: `cspell.json`

```json
{
  "version": "0.2",
  "language": "en",
  "words": [
    "Azure",
    "GitHub",
    "StaticWebApps",
    "CSS",
    "HTML"
  ],
  "ignorePaths": [
    "node_modules",
    ".git"
  ]
}
```

Add any project-specific words to the `words` array as needed.

---

## GitHub Workflow

File: `.github/workflows/quality.yml`

```yaml
name: Quality Checks

on:
  pull_request:
  push:
    branches:
      - main

jobs:
  quality:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm

      - name: Install Dependencies
        run: npm ci

      - name: Validate HTML
        run: npm run lint:html

      - name: Lint CSS
        run: npm run lint:css

      - name: Spell Check
        run: npm run spellcheck
```

---

## Important Note About setup-node

Even after adding `package.json`, you should keep:

```yaml
uses: actions/setup-node@v4
```

The `package.json` file defines your dependencies and scripts, but the GitHub runner still needs a Node.js runtime installed to execute:

```bash
npm ci
npm run lint:html
npm run lint:css
npm run spellcheck
```

The step that is no longer needed is installing each tool individually inside the workflow.

Replace:

```yaml
npm install --save-dev html-validate stylelint stylelint-config-standard cspell
```

with:

```yaml
npm ci
```

---

## Recommended Initial Quality Stack

Start with:

- html-validate
- stylelint
- cspell

Potential future addition:

- Lighthouse CI (accessibility, SEO, performance, and best-practices auditing)

This provides a professional-quality validation pipeline for a simple HTML/CSS Azure Static Web App while remaining fast and essentially free at low build volumes.
