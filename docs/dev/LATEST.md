# Latest Dev — content2html

**CI mode: `DEPLOY_ONLY`.**

The current GitHub Pages workflow builds the Astro site and publishes on `main`. It is both a build/deployment path, not a separate pull-request validation gate.

For candidate work, run the repository's build/check locally or in the available Agent environment before merge. Do not add another hosted provider unless a real Preview/validation need justifies it.

Feature goals and current/better design: [Feature Design](../design/features/README.md). This is part of Design, not a separate governance owner.

## Recurring engineering and performance review

Every **30 calendar days**, review current reliability, duplicated work, loading and interaction performance, media transfer, and build/maintenance costs; every **90 days**, deepen the review with representative user journeys and comparable measurements. Investigate confirmed regressions promptly. Implement only evidence-backed improvements; preserve content accuracy, accessibility, privacy, existing tests and release gates. Record measured results (or a justified no-change outcome) and next review date separately from delivered changes. Do not force code changes, new dependencies, hosted builds or deployments merely to satisfy the cadence.
