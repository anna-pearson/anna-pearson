# Hi, I'm Anna

QA Engineer with a background in game AI engineering, pivoting into quality assurance and test automation.

## What I'm building

**[Playwright Test Suite](https://github.com/anna-pearson/playwright-test-suite)** — 1,083 automated tests for a web application, covering:
- Cross-browser E2E testing (Chromium, Firefox, WebKit, mobile)
- API testing with contract validation (zod schemas)
- Security testing (XSS, injection, path traversal, prototype pollution)
- Accessibility auditing (axe-core, WCAG 2.1 AA compliance)
- Performance testing (Core Web Vitals: FCP, LCP, CLS)
- Load and stress testing (k6, up to 200 concurrent users)
- Visual regression testing (screenshot baselines)
- Containerized execution (Docker multi-stage builds)
- CI/CD pipeline (GitHub Actions, 4-job pipeline)
- Professional documentation (test plans, bug reports, coverage matrix)

**[QA Metrics Database](https://github.com/anna-pearson/qa-metrics-db)** — PostgreSQL database modeling test execution data from the Playwright suite above, with 80K+ rows of realistic seed data and 15 analytical SQL queries (CTEs, window functions, PERCENTILE_CONT, NTILE, LAG).

**[Game Test Automation Database](https://github.com/anna-pearson/game-test-db)** — PostgreSQL database modeling automated test execution for a AAA action game across 6 platforms, 23 hardware configs, and 120 builds. 112K+ test results, FPS/memory benchmarks, crash reports, and 15 analytical queries (LAG trend detection, NTILE scoring, rolling averages).

**[QA Agent](https://github.com/anna-pearson/qa-agent)** — AI-powered CLI tool that generates, reviews, and auto-fixes Playwright tests using Claude API with an agentic tool-use loop.

## Tech

Playwright, TypeScript, PostgreSQL, SQL, Docker, GitHub Actions, k6, axe-core, zod, Express, Node.js

## Background

10 years in game development as an AI engineer, now bringing that systems-level thinking to QA. I understand how software breaks because I've built the complex systems that break in interesting ways.
