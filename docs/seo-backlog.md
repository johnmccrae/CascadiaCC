# Florigon SEO & Launch Readiness Backlog

## Critical Priority

- [x] Configure Google Search Console and Bing Webmaster Tools
- [ ] Configure website analytics
- [x] Verify contact form functionality
- [ ] Configure conversion tracking

## High Priority

- [x] SEO-001: Optimize page titles
- [x] SEO-002: Review heading hierarchy
- [x] SEO-003: Optimize meta descriptions
- [x] SEO-004: Create robots.txt
- [x] SEO-005: Create sitemap.xml
- [ ] SEO-006: Correct homepage copy errors
- [ ] SEO-007: Implement canonical URLs
- [ ] SEO-008: Implement Organization JSON-LD
- [x] SEO-012: Configure Bing Webmaster Tools
- [ ] SEO-015: Establish eligible business profiles
- [ ] MKT-001: Develop MSP partnership landing page
- [ ] MKT-002: Develop About Us page
- [ ] MKT-003: Improve calls to action
- [ ] MKT-004: Add privacy policy
- [ ] PERF-001: Conduct Lighthouse audit

## Medium Priority

- [ ] SEO-009: Implement Service structured data
- [ ] SEO-010: Implement Open Graph metadata
- [ ] SEO-016: Implement IndexNow
- [ ] DEV-001: Implement Lighthouse CI
- [ ] DEV-002: Automate accessibility testing
- [ ] DEV-003: Automate broken link detection

## Content Marketing & Technical Authority

### High Priority

- CNT-001 — Create Insights section
- CNT-002 — Develop reusable article template
- CNT-003 — Implement structured data
- CNT-004 — Integrate articles into sitemap
- CNT-005 — Implement SEO and social metadata
- CNT-007 — Establish publication calendar
- CNT-008 — Publish initial eight articles

### Medium Priority
- CNT-006 — Create author profiles
- CNT-009 — Establish distribution process
- CNT-010 — Track content performance
- CNT-011 — Establish content review process
- CNT-012 — Implement categories and related articles

## Acceptance Criteria

- No accessibility regressions.
- No broken internal links.
- No unintended indexing restrictions.
- Valid HTML and structured data.
- Responsive mobile layout.
- Clear customer conversion paths.
- Minimal recurring operational costs.

## Notes

Google Search Console and Bing Webmaster Tools setup was confirmed on
December 3, 2026. Initial crawling is pending.

SEO-001 through SEO-003 were verified locally on all 12 sitemap pages.

SEO-004 and SEO-005 were verified locally. After deployment, verify that
`/robots.txt`, `/sitemap.xml`, and the listed URLs resolve on the production
hostname before submitting the sitemap to Google and Bing.

This backlog originated from a preliminary external
website audit. Verify each item against the existing
source code before implementing changes.
