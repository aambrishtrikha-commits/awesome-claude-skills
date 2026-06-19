# Awesome Claude Skills [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of [Claude Skills](https://claude.com/skills) — reusable instruction packages that make Claude smarter at specific tasks.

Claude Skills are structured markdown files with YAML frontmatter that Claude loads automatically when relevant. They encode domain expertise, production patterns, and guardrails that improve Claude's output quality for specific use cases.

---

## Contents

- [What Are Claude Skills?](#what-are-claude-skills)
- [Development](#development)
- [Infrastructure](#infrastructure)
- [AI & Agents](#ai--agents)
- [Workflow & Automation](#workflow--automation)
- [Writing & Content](#writing--content)
- [Business](#business)
- [Design](#design)
- [Data](#data)
- [Tooling](#tooling)
- [Guides](#guides)

---

## What Are Claude Skills?

A Claude Skill is a folder containing:
```
skill-name/
├── SKILL.md         # Instructions + YAML frontmatter (name, description)
└── references/      # Supporting docs loaded on demand
```

Upload via: Claude → Settings → Skills → Upload (.zip)

Claude reads the `description` to decide when to activate a skill. The skill then guides Claude's output for that specific task.

---

## Development

- [saas-architect](https://github.com/aambrishtrikha-commits/claude-production-skills/tree/main/skills/saas-architect) — Production SaaS scaffolding with Cloudflare Workers + Hono.js + Supabase. Encodes security patterns (PBKDF2, jose JWT, RLS) that Claude gets wrong by default.
- [claude-skill-starter](https://github.com/aambrishtrikha-commits/claude-skill-starter) — Template and toolkit for building, validating, and packaging Claude Skills.

## Infrastructure

- [cloudflare-workers-auth](https://github.com/aambrishtrikha-commits/cloudflare-workers-auth) — Drop-in auth for Cloudflare Workers. Prevents Claude from generating bcrypt/jsonwebtoken code that fails on Workers runtime.
- [supabase-rls-patterns](https://github.com/aambrishtrikha-commits/supabase-rls-patterns) — Row Level Security patterns for Supabase — multi-tenant, RBAC, soft deletes.

## AI & Agents

- [voice-agent-master](https://github.com/aambrishtrikha-commits/claude-production-skills/tree/main/skills/voice-agent-master) — Reference for 8 voice AI platforms with decision matrices, cost comparison, and orchestration patterns.
- [system-prompt-factory](https://github.com/aambrishtrikha-commits/claude-production-skills/tree/main/skills/system-prompt-factory) — Generates production system prompts for voice agents, chatbots, and WhatsApp bots using C.R.A.F.T. framework.
- [agent-self-verification](https://github.com/aambrishtrikha-commits/claude-production-skills/tree/main/skills/agent-self-verification) — Designs confidence-check systems preventing agents from hallucinating decisions.
- [agentic-architecture-auditor](https://github.com/aambrishtrikha-commits/claude-production-skills/tree/main/skills/agentic-architecture-auditor) — Audits multi-agent designs for structural weaknesses, role conflicts, and missing escalation.

## Workflow & Automation

- [workflow-failure-analyzer](https://github.com/aambrishtrikha-commits/claude-production-skills/tree/main/skills/workflow-failure-analyzer) — Identifies failure modes in Make.com scenarios, webhook chains, and API integrations.
- [unbreakable-workflow-compiler](https://github.com/aambrishtrikha-commits/claude-production-skills/tree/main/skills/unbreakable-workflow-compiler) — Converts happy-path workflows into production-hardened versions with 5-layer defense.
- [agentic-stress-test](https://github.com/aambrishtrikha-commits/claude-production-skills/tree/main/skills/agentic-stress-test) — End-to-end production hardening orchestrator for agent systems and automation workflows.
- [agent-boundary-mapper](https://github.com/aambrishtrikha-commits/claude-production-skills/tree/main/skills/agent-boundary-mapper) — Maps responsibility boundaries in multi-agent systems, detects overlaps and authority clashes.

## Writing & Content

*Submissions welcome — see [Contributing](#contributing).*

## Business

- [NotFair](https://github.com/nowork-studio/NotFair) — Open-source Claude Code skills for SEO, GEO, Google Ads, and Meta Ads. Connects to live data through Google Ads MCP, Meta Ads MCP, Google Search Console MCP, and Google Analytics (GA4) MCP. Includes skills for keyword research, meta tags, schema markup, content writing, ad audits, and bid management.

## Design

*Submissions welcome — see [Contributing](#contributing).*

## Data

*Submissions welcome — see [Contributing](#contributing).*

## Tooling

- [prompt-guard](https://github.com/aambrishtrikha-commits/prompt-guard) — Linter for AI system prompts. Catches identity leaks, missing guardrails, hallucination risks before deployment.

---

## Guides

### Building Your First Skill

1. Clone [claude-skill-starter](https://github.com/aambrishtrikha-commits/claude-skill-starter)
2. Copy `examples/my-first-skill/` as your starting point
3. Edit `SKILL.md` — add frontmatter, instructions, rules
4. Run `node scripts/validate.js skills/your-skill`
5. Run `node scripts/package.js skills/your-skill`
6. Upload the zip to Claude → Settings → Skills

### Skill Design Tips

- **Trigger description**: Include 5-10 phrases users naturally say
- **Rules section**: Non-negotiable constraints prevent bad output
- **Output format**: Tell Claude exactly what the result should look like
- **References**: Move heavy content to `references/` — keep SKILL.md under 15KB
- **Test**: Upload and try 5 prompts that should trigger, 3 that shouldn't

### Skill Quality Checklist

- [ ] YAML frontmatter with name + description
- [ ] Name matches folder name
- [ ] Description has 20-100 words with trigger phrases
- [ ] At least one H1 heading
- [ ] Rules/constraints section present
- [ ] Output format specified
- [ ] Reference files mentioned in SKILL.md
- [ ] No hardcoded secrets or absolute paths
- [ ] No client-specific data
- [ ] Tested with real prompts

---

## Contributing

1. Add your skill to the correct category
2. Format: `[name](URL) — Brief one-sentence description.`
3. Skill must be publicly available (GitHub repo or downloadable)
4. Must have proper SKILL.md with frontmatter
5. Submit a PR

### Criteria for Inclusion

- Solves a real, recurring problem
- Well-structured with clear instructions
- No hardcoded secrets or client data
- Tested and working

---

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)
