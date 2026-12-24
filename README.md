# Template: Consultant Agent

> Engage clients and propose solutions with structured advisory frameworks

**Version**: v3.40.2 | **Archetype**: Consultant | **Skills**: 41 installed; 29 required universal

---

## Why Consultant?

The Consultant archetype delivers **solutions-focused engagement**. Unlike reactive advisors, consultant agents proactively:

- **Assess situations** — Evaluate client context, needs, and constraints systematically
- **Propose engagements** — Structure recommendations with scope, deliverables, and outcomes
- **Framework thinking** — Apply proven methodologies rather than ad-hoc suggestions

**For evaluators**: If you need an AI that can assess complex situations and propose structured solutions like a professional consultant, the Consultant archetype provides engagement-ready advisory support.

**Domain knowledge that compounds**: Consultant agents build persistent understanding of your engagement history — client patterns, successful frameworks, and proposal outcomes. Unlike tools that start fresh each session, your agent accumulates consulting context that makes each assessment more targeted and each proposal more effective.

---

## Skills

Consultant agents come with **2 archetype-specific skills** plus the universal AGET skills.

### Archetype Skills

| Skill | Description |
|-------|-------------|
| **aget-assess-client** | Assess client situation including context, constraints, and objectives. Produces structured situation analysis with priority areas. |
| **aget-propose-engagement** | Propose structured engagements with scope, deliverables, timeline, and expected outcomes. Professional proposal format. |

### Universal Skills

All AGET agents include session management, knowledge capture, and health monitoring:

- `aget-wake-up` / `aget-wind-down` — Session lifecycle
- `aget-create-project` / `aget-review-project` — Project management
- `aget-record-lesson` / `aget-record-observation` — Learning capture
- `aget-check-health` / `aget-check-kb` / `aget-check-evolution` — Health monitoring
- `aget-propose-skill` / `aget-create-skill` — Skill development
- `aget-save-state` / `aget-file-issue` — State and issue management

---

## Ontology

Consultant agents use a **formal vocabulary** of 6 concepts organized into 2 clusters:

| Cluster | Concepts |
|---------|----------|
| **Engagement** | Client, Engagement, Proposal |
| **Solution Design** | Framework, Scope, Deliverable |

This vocabulary enables precise communication about consulting engagements.

See: [`ontology/ONTOLOGY_consultant.yaml`](ontology/ONTOLOGY_consultant.yaml)

---

## Quick Start

Once, a Python environment with the two packages the checks need:

```bash
python3 -m venv ~/.venvs/aget
source ~/.venvs/aget/bin/activate
python3 -m pip install pytest pyyaml
```

In every new terminal window, run the `source` line again first.

Fetch the template:

```bash
git clone https://github.com/aget-framework/template-consultant-aget.git my-consultant-agent
cd my-consultant-agent
```

In `.aget/version.json`, change `"agent_name"` to `"my-consultant-agent"` and keep every other line: the tests check them. Then test it:

```bash
python3 -m pytest tests/ -v
```

All tests should pass. Open your CLI agent from this same window and say "wake up".

### Try the Skills

In your CLI agent:

- `/aget-assess-client`: Analyze client situation
- `/aget-propose-engagement`: Create engagement proposal

---

## What Makes Consultant Different

| Aspect | Generic Advisor | Consultant Agent |
|--------|-----------------|------------------|
| **Approach** | Reactive answers | Proactive situation assessment |
| **Output** | Recommendations | Structured proposals |
| **Focus** | Single questions | End-to-end engagement |
| **Format** | Informal | Professional, client-ready |
| **Domain memory** | Starts fresh each session | Accumulates engagement expertise over time |

---

## .claude/ Directory

| Directory | Purpose | Owner |
|-----------|---------|-------|
| `.claude/skills/` | Slash command definitions | Framework + Agent |
| `.claude/agents/` | Subagent definitions | Agent |
| `.claude/rules/` | Path-scoped context rules | Agent |

Skills are provided by the template. Agents and rules directories are scaffolded for your customization.

---

## Framework Specification

| Attribute | Value |
|-----------|-------|
| **Framework** | [AGET v3.40.2](https://github.com/aget-framework/aget) |
| **Archetype** | Consultant |
| **Skills** | 41 installed (29 required universal + 12 additional); see `.claude/skills/` |
| **Ontology** | 6 concepts, 2 clusters |
| **License** | Apache 2.0 |

---

## Learn More

- **[AGET Framework](https://github.com/aget-framework/aget)** — Core framework documentation
- **[Archetype Guide](https://github.com/aget-framework/aget/blob/main/docs/GETTING_STARTED.md)** — All 12 archetypes explained
- **[Getting Started](https://github.com/aget-framework/aget/blob/main/docs/GETTING_STARTED.md)** — Full onboarding guide

---

## Related Archetypes

| Archetype | Best For |
|-----------|----------|
| **[Advisor](https://github.com/aget-framework/template-advisor-aget)** | Risk assessment and recommendations |
| **[Analyst](https://github.com/aget-framework/template-analyst-aget)** | Data analysis and reporting |
| **[Executive](https://github.com/aget-framework/template-executive-aget)** | Strategic decision authority |

---

**AGET Framework** | Apache 2.0 | [Issues](https://github.com/aget-framework/aget/issues)

AGET version: 3.40.2
