# 🧠 SKILLS for Windows Environment

A **flat, capability-oriented, agent-readable** library of reusable skill definitions designed for AI coding agents operating on Windows. Each skill is a self-contained `SKILL.md` with trigger conditions, inputs/outputs, rules, failure modes, and a verification checklist.

## 📂 Structure

Skills are grouped by capability domain — no deep nesting:

| Domain | Count | Description |
|--------|-------|-------------|
| `ai-*` | 8 | Agent failure analysis, retrieval optimization, task planning, context engineering, evaluation, memory architecture, prompt systems, tool routing |
| `build-web-apps-*` | 12 | Full-stack web apps: AI agents, ASP.NET Core, dashboards, landing pages, MCP servers, Next.js, observability, React, Stripe, Supabase, Vercel |
| `deployment-*` | 6 | CI/CD, Cloudflare, release engineering, Stripe, Supabase, Vercel |
| `frontend-*` | 10 | Accessibility, cinematic motion, cognitive load reduction, design systems, information density, interaction psychology, perceived performance, rendering performance, scroll storytelling (+ monolithic `frontend-skill`) |
| `pdf-*` | 4 | Content design, knowledge packaging, research summaries, structured reporting |
| `presentation-*` | 5 | Information hierarchy, narrative design, slide deck structure, technical storytelling, visual simplification |
| `product-*` | 9 | Conversion psychology, feature prioritization, onboarding, positioning, pricing, PRD generation, scope reduction, startup strategy, user journey analysis |
| `research-*` | 7 | Benchmark comparison, contradiction analysis, decision memos, first-principles thinking, paper distillation, synthesis frameworks, technical deep dives |
| `thinking-*` | 6 | Abstraction layering, constraint analysis, leverage detection, mental models, second-order effects, systems decomposition |
| `operations-*` | 7 | Debugging root cause, decision frameworks, execution planning, priority ranking, QA verification, task breakdown, tradeoff analysis |
| `writing-*` | 8 | AI system explanations, design rationales, investor decks, longform synthesis, product storytelling, READMEs, technical architecture, technical specs |
| **Kept** | 13 | `agents-sdk`, `claude-design-hyperframes`, `find-skills`, `firecrawl-cli-skill`, `gsap`, `hyperframes` (+CLI/registry), `notebooklm`, `shadcn`, `uiux-pro-max`, `website-to-hyperframes` |

## ⚙️ How It Works

1. Agents enumerate skills by listing directories under `skills/`
2. Each `SKILL.md` contains structured metadata for selection:
   - **name** / **description** — YAML frontmatter for discovery
   - **When to Use** / **When Not to Use** — trigger conditions and boundaries
   - **Inputs** / **Outputs** — what the agent provides and produces
   - **Rules** — non-negotiable constraints
   - **Failure Modes** — common pitfalls
   - **Checklist** — step-by-step verification

## 🚀 Usage

```powershell
# List all available skills
Get-ChildItem -Directory skills/ | Select-Object Name

# Read a specific skill
Get-Content skills/frontend-accessibility/SKILL.md
```

## 🧹 Conventions

- **Flat structure** — No nested skill directories (reference materials allowed per skill)
- **kebab-case** — All directory names lowercase with hyphens
- **Single responsibility** — Each skill is narrow and non-overlapping
- **Frontmatter** — Every `SKILL.md` starts with `---` containing `name` and `description`

## 📦 Deprecated

Skills superseded by more specialized replacements live in `_deprecated/`:
- `Browser Skill.md` → use `firecrawl-cli-skill`
- `Playwright CLI Skill.md` → use `firecrawl-cli-skill`
- `pdf-skill.md` → use `pdf-*` skills
