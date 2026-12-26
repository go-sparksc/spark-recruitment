# Spark SC Recruitment Platform

Applicant review and selection for Spark SC, USC's oldest student entrepreneurship organization. Replaces a 36-sheet Excel workbook where applicants were keyed by name across eight sheets and a single typo could silently orphan a record.

**Status:** Live. In its first recruitment cycle (Fall 2026), 45 reviewers used it to evaluate 200 applicants.

**My role:** I'm Kai Lincoln, President of Spark SC. I gathered reviewer pain points, wrote the PRD, made the product and architecture decisions, and directed the build across nine phases using Claude Code. I verified it through automated tests and full browser walkthroughs.

**What it does**

- Runs all three rounds: written review, first-round interviews, and second-round deliberation
- Gives reviewers a phone-first scoring dashboard
- Supports fair evaluation through field visibility controls and live demographic tracking
- Exports a full cycle to JSON, with restore tested from the file alone

**Tested for handoff:** A board member who had never used the tool completed a full mock cycle from the admin guide alone.

**Documentation:** **[ADMIN_GUIDE.md](ADMIN_GUIDE.md)** walks one complete cycle, screen
by screen, for whoever is running applications this semester. **[REVIEWER_GUIDE.md](REVIEWER_GUIDE.md)**
is the one-page version to paste into Slack alongside the access code.
**[ARCHITECTURE.md](ARCHITECTURE.md)** is for the next person to maintain the code.

**[PRD.md](PRD.md)** has the full specification, including the permissions model and the
119 numbered decisions recording what was chosen and why. **[BUILD_PLAN.md](BUILD_PLAN.md)**
has the phased execution plan, and **[plans/](plans/)** is the design history, one file
per phase, including what each gate found.

No real applicant data lives in this repository. Development runs against a deterministic
synthetic seed of 150 generated applicants that reproduces the structural quirks of the
real export, including realistic score distributions across reviewers. `npm run seed:demo`
adds a 25-applicant training file and a finished cycle to practise against, so a new admin
can click through a complete cycle without touching anything real.

Next.js, TypeScript, Postgres via Prisma. Deployed on Vercel, where the build command is
`prisma migrate deploy && next build` — so the deploy that needs a migration is the deploy
that applies it, and a migration that fails fails the build instead of shipping code to a
schema that cannot serve it.
