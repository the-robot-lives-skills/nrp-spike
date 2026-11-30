# nrp-site-walkthrough

Executable run plan that fingerprints a site (stack, routes, auth shape), registers its pages and named user goals as YAML under .npl/sites/<domain>/, generates one walkthrough script per goal from that registry, executes each walkthrough against the live site with browser automation, and records a per-goal PASS / FALLBACK-USED verdict with evidence — closing with a report whose verdict is ALL-PASS, PASS-WITH-FALLBACKS, or ESCALATED with the quoted failing step.

## Install

**1. Clone — the repo root IS the skill directory, so this works directly:**

```bash
git clone https://github.com/the-robot-lives-skills/nrp-site-walkthrough ~/.claude/skills/nrp-site-walkthrough
```

**2. Copy:** copy this directory's contents into `~/.claude/skills/nrp-site-walkthrough/`.

**3. Plugin / marketplace:** aggregation of the `the-robot-lives-skills` organization
into a plugin/marketplace package is planned — no date promised.

---

*Mirror of a subtree in the-robot-lives/skills — development happens upstream; PRs here are absorbed via subtree pull.*
