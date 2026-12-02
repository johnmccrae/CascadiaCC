# Florigon — Content Marketing & Technical Authority

Implementation handoff | November 29, 2026

## Purpose

Make technical content a permanent SEO and marketing workstream. The first eight articles are an initial milestone, not the end of the program. Build organic search visibility, demonstrate firsthand engineering expertise, generate qualified leads, and develop MSP partnerships without adding unnecessary hosting or software costs.

Target audiences:
- Small and medium-sized businesses needing managed IT, networking, security, automation and AI support.
- MSPs and technology companies needing supplemental cloud, DevOps, infrastructure automation and AI engineering expertise.

## 1. Append to `docs/SEO-BACKLOG.md`

### Content Marketing & Technical Authority

| ID | Task | Priority | Acceptance criteria |
|---|---|---|---|
| CNT-001 | Create Insights section | High | Accessible from main navigation; article index links to individual articles. |
| CNT-002 | Develop reusable article template | High | Matches existing design; responsive; WCAG 2.2 AA; supports byline, dates, headings, code and CTA. |
| CNT-003 | Implement structured data | High | Valid Article and BreadcrumbList JSON-LD matching visible content. |
| CNT-004 | Integrate articles into sitemap.xml | High | Published canonical URLs included; drafts excluded. |
| CNT-005 | Implement SEO and social metadata | High | Unique title, description, canonical URL, Open Graph and social preview metadata per article. |
| CNT-006 | Create founder author profiles | Medium | Accurate biographies and relevant expertise; linked from bylines. |
| CNT-007 | Establish publication calendar | High | Eight topics, proposed dates, owners and status tracked in CONTENT-STRATEGY.md. |
| CNT-008 | Publish initial eight articles | High | Each article reviewed, validated, deployed and linked from relevant service pages. |
| CNT-009 | Establish distribution process | Medium | Channel-specific summaries and links; comply with community rules. |
| CNT-010 | Track content performance | Medium | Measure search impressions, clicks, engagement and contact conversions using approved analytics. |
| CNT-011 | Establish content review process | Medium | Quarterly review of accuracy, broken links, relevance and performance. |
| CNT-012 | Implement categories and related articles | Medium | Useful navigation and contextual internal links without unnecessary complexity. |

All tasks inherit existing accessibility, security, performance, low-cost and automated deployment requirements. Verify existing implementation before making changes. Reconcile IDs with the current backlog and avoid duplicating completed work.

## 2. Proposed `docs/CONTENT-STRATEGY.md`

### Editorial calendar

Proposed cadence: two articles per month. Founder assignments remain open for agreement.

| Article | Audience | Author | Target | Status | Secondary channels |
|---|---|---|---|---|---|
| Is Your Small Business Too Small for Managed IT? | SMB | TBD | Dec 2026 | Planned | LinkedIn |
| Why We Recommend UniFi for Small Business Networks | SMB | TBD | Dec 2026 | Planned | LinkedIn, relevant Reddit discussions |
| Five Business Processes You Could Automate Today | SMB | TBD | Jan 2027 | Planned | LinkedIn |
| Building Secure Self-Hosted GitHub Actions Runners in Azure | Engineering/MSP | TBD | Jan 2027 | Planned | DEV.to, GitHub, LinkedIn |
| How AI Can Make Your Company's Internal Knowledge Accessible | SMB | TBD | Feb 2027 | Planned | LinkedIn |
| Automating Azure Infrastructure with Infrastructure as Code | Engineering/MSP | TBD | Feb 2027 | Planned | DEV.to, GitHub |
| When Your MSP Needs a DevOps Engineer but Can't Justify Hiring One | MSP | TBD | Mar 2027 | Planned | LinkedIn |
| Building Private AI Knowledge Systems with RAG | Engineering/MSP | TBD | Mar 2027 | Planned | DEV.to, LinkedIn |

### Publishing and distribution

| Channel | Approach | Priority |
|---|---|---|
| Florigon website | Publish full original articles in Insights; primary canonical destination. | Essential |
| LinkedIn company page | Publish useful summaries linking to original articles. | High |
| Founders' LinkedIn profiles | Share personal perspectives and firsthand lessons with article links. | High |
| DEV.to | Adapt deeply technical articles; use canonical attribution when republishing. | Medium |
| Reddit | Participate in relevant MSP, UniFi and Azure discussions; share links only when useful and permitted. | Medium |
| GitHub | Publish sanitized companion code and demonstrations; link to original articles. | Medium |
| Medium | Optional selected adaptations; avoid unnecessary duplication. | Low |

Publish on Florigon first. Avoid indiscriminate full-text syndication; where republishing is appropriate, use canonical attribution when supported. Canonical hints do not guarantee search ranking or indexing outcomes.

### Article standards and workflow

- Define target audience, search intent, primary topic and relevant search phrases before drafting. Avoid keyword stuffing.
- Use firsthand experience, practical examples, architectural tradeoffs and lessons learned. Never invent customer outcomes, credentials or case studies.
- Do not disclose former employers' proprietary code, secrets, customer identities or confidential implementation details. Use independently created and sanitized examples.
- Include a descriptive title, summary, author, publication date, updated date when applicable, semantic headings and accessible code samples or images.
- Include unique SEO metadata, canonical URL, structured data and social preview metadata.
- Link to relevant Florigon services and related articles; include a clear, relevant call to action such as requesting a consultation.
- Use the existing static site and GitHub-to-Azure deployment pipeline; do not introduce WordPress or paid infrastructure without approval.
- Workflow: Planned → Drafting → Technical review → Editorial/SEO review → Approved → Published → Distributed → Reviewed.
- Have the other founder review technical accuracy and business claims before publication. Validate accessibility, links, metadata, linting and deployment checks.
- After publication, verify the live page, sitemap and indexing eligibility. Share through appropriate channels and record publication URLs and dates.

### Performance and ongoing maintenance

Review monthly: search impressions, organic clicks, click-through rate, article visits, referral traffic, contact conversions and qualified leads. Establish a baseline before setting numeric targets. Review articles quarterly for outdated guidance, broken links and improvement opportunities. Maintain a rolling editorial calendar beyond the first eight articles.

## 3. Proposed addition to `AGENTS.md`

```markdown
## SEO, marketing and content work

Before undertaking SEO, marketing or content-related changes, consult
`docs/SEO-BACKLOG.md` and `docs/CONTENT-STRATEGY.md`.

- Verify the current repository implementation before changing code.
- Reconcile existing backlog IDs, status and dependencies; avoid duplicate work.
- Treat the content strategy as the editorial source of truth and the SEO backlog
  as the implementation work queue.
- Preserve WCAG 2.2 AA requirements, responsive design, security, performance,
  low operating costs and the existing GitHub-to-Azure deployment workflow.
- Use reusable static article templates and existing tooling where practical.
- Ensure published articles have appropriate metadata, canonical URLs, structured
  data, sitemap entries, internal links and relevant calls to action.
- Do not invent author credentials, client claims or technical experience.
- Do not publish confidential information or unapproved article drafts.
- Run existing validation and linting checks; update backlog status only after
  acceptance criteria have been verified.
- Flag decisions requiring founder approval rather than silently expanding scope.
```

## 4. Proposed repository layout

```text
florigon/
├── AGENTS.md
├── docs/
│   ├── SEO-BACKLOG.md
│   └── CONTENT-STRATEGY.md
├── insights/
│   ├── index.html
│   └── articles/
├── robots.txt
└── sitemap.xml
```

`AGENTS.md` defines how Codex works; `SEO-BACKLOG.md` defines implementation tasks; `CONTENT-STRATEGY.md` defines what, when, where and why we publish.

## 5. Implementation checklist

- [ ] Reconcile and append CNT tasks to the existing SEO backlog.
- [ ] Create CONTENT-STRATEGY.md from the editorial plan above.
- [ ] Merge proposed guidance into AGENTS.md without replacing existing instructions.
- [ ] Build and validate Insights index and article template.
- [ ] Establish or verify Florigon LinkedIn company page.
- [ ] Agree on founder assignments and publication dates.
- [ ] Draft and review the first two articles.
- [ ] Publish through existing deployment pipeline and verify live pages.
- [ ] Distribute articles and measure results.
- [ ] Maintain the calendar and review content quarterly.

## Assumptions and open decisions

The current repository and latest SEO backlog were not inspected for this handoff. Task IDs, paths, priorities, article titles and dates are proposals to reconcile with the actual codebase and founder availability. No repository changes or external publications have been made. Analytics tooling, author assignments and final editorial approval remain to be agreed. The proposed approach assumes the existing static website and Azure deployment pipeline can support article pages without additional paid services.
