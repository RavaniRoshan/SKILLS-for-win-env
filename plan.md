# Skills Collection Restructuring Plan

**Goal**: Transform the current ad-hoc skill collection into a flat, capability-oriented, agent-readable library that supports daily work across coding, AI/ML, research, systems thinking, product building, design, PDF/content work, presentations, deployment, and technical writing.

**Principles**:
- Flat folder structure (no deep nesting)
- Kebab-case naming for consistency and discoverability
- Capability-based naming (what the skill does, not the tool)
- Each skill narrow, testable, non-overlapping
- New skills only for high-leverage missing capabilities
- Preserve valuable existing skills, rename to match conventions

---

## 1. Current State Analysis

The existing collection contains 22+ skills spread across:
- **Framework/tool skills**: ASP.NET Core, Agents SDK, Build Web Apps series, Cloudflare Deploy, shadcn, hyperframes ecosystem, Firecrawl, Browser, Playwright, NotebookLM, gsap, etc.
- **Design/UI skills**: Frontend Skill, uiux-pro-max, crafting-effective-readmes, pdf-skill.md, etc.
- **Naming issues**: Mixed case, spaces, special characters (e.g., `Build Web Apps?react Best Practices`, `Cloudflare?building Ai Agent On Cloudflare`).
- **Gaps**: No dedicated skills for research synthesis, systems thinking, operations frameworks, AI agent meta-capabilities, cognitive frontend design, structured presentations, product decision frameworks, advanced writing beyond READMEs.
- **Overlaps**: `Frontend Skill` and `uiux-pro-max` are broad; some tool-specific skills could be consolidated under appropriate categories.

---

## 2. Final Target Structure

The skills folder will be flat with the following hierarchy (grouped by capability domain):

### AI Agent & AI Engineering
```
ai-agent-failure-analysis/
ai-agent-retrieval-optimization/
ai-agent-task-planning/
ai-context-engineering/
ai-evaluation-frameworks/
ai-memory-architecture/
ai-prompt-systems-design/
ai-tool-routing-strategies/
```

### Build Web Apps
```
build-web-apps-ai-agent/
build-web-apps-aspnet-core/
build-web-apps-dashboard/
build-web-apps-landing-page/
build-web-apps-mcp-server/
build-web-apps-nextjs/
build-web-apps-observability/
build-web-apps-react/
build-web-apps-stripe-best-practices/
build-web-apps-supabase-postgres-best-practices/
build-web-apps-vercel/
build-web-apps-web-design-guidelines/
```

### Deployment
```
deployment-ci-cd/
deployment-cloudflare/
deployment-release-engineering/
deployment-stripe/
deployment-supabase/
deployment-vercel/
```

### Frontend (narrow capabilities)
```
frontend-accessibility/
frontend-cinematic-motion/
frontend-cognitive-load-reduction/
frontend-design-systems/
frontend-information-density/
frontend-interaction-psychology/
frontend-perceived-performance/
frontend-rendering-performance/
frontend-scroll-storytelling/
```

### PDF & Document Processing
```
pdf-content-design/
pdf-knowledge-packaging/
pdf-research-summaries/
pdf-structured-reporting/
```

### Presentations
```
presentation-information-hierarchy/
presentation-narrative-design/
presentation-slide-deck-structure/
presentation-technical-storytelling/
presentation-visual-simplification/
```

### Product Management & Strategy
```
product-conversion-psychology/
product-feature-prioritization/
product-onboarding-design/
product-positioning/
product-pricing-psychology/
product-prd-generation/
product-scope-reduction/
product-startup-strategy/
product-user-journey-analysis/
```

### Research
```
research-benchmark-comparison/
research-contradiction-analysis/
research-decision-memo/
research-first-principles-thinking/
research-paper-distillation/
research-synthesis-frameworks/
research-technical-deep-dive/
```

### Thinking & Decision-Making
```
thinking-abstraction-layering/
thinking-constraint-analysis/
thinking-leverage-detection/
thinking-mental-models/
thinking-second-order-effects/
thinking-systems-decomposition/
```

### Operations & Execution
```
operations-debugging-root-cause/
operations-decision-frameworks/
operations-execution-planning/
operations-priority-ranking/
operations-qa-verification/
operations-task-breakdown/
operations-tradeoff-analysis/
```

### Writing
```
writing-ai-system-explanations/
writing-design-rationales/
writing-investor-decks/
writing-longform-synthesis/
writing-product-storytelling/
writing-readmes/
writing-technical-architecture/
writing-technical-specs/
```

### Tool/Framework Specific (keep as-is, with renames)
```
shadcn/
uiux-pro-max/
website-to-hyperframes/
hyperframes/
hyperframes-cli/
hyperframes-registry/
gsap/
frontend-skill/
agents-sdk/
notebooklm/
firecrawl-cli-skill/
find-skills/
claude-design-hyperframes/  (extra, not in target but useful)
```

---

## 3. Mapping & Renaming Decisions

| Current Path | New Path | Action | Notes |
|--------------|----------|--------|-------|
| `Agents SDK/` | `agents-sdk/` | Rename | |
| `ASP.NET Core/` | `build-web-apps-aspnet-core/` | Rename | |
| `Build Web Apps?deploy to Vercel/` | `deployment-vercel/` | Rename | |
| `Build Web Apps?react Best Practices/` | `build-web-apps-react/` | Rename | |
| `Build Web Apps?stripe Best Practices/` | `build-web-apps-stripe-best-practices/` | Rename | |
| `Build Web Apps?supabase Postgres Best Practices/` | `build-web-apps-supabase-postgres-best-practices/` | Rename | |
| `Build Web Apps?web Design Guidelines/` | `build-web-apps-web-design-guidelines/` | Rename | |
| `Cloudflare Deploy/` | `deployment-cloudflare/` | Rename | |
| `Cloudflare?building Ai Agent On Cloudflare/` | `build-web-apps-ai-agent/` | Rename | |
| `Cloudflare?building MCP Server On Cloudflare/` | `build-web-apps-mcp-server/` | Rename | |
| `crafting-effective-readmes/` | `writing-readmes/` | Rename | Content to be updated to match new capability name |
| `Firecrawl CLI Skill/` | `firecrawl-cli-skill/` | Rename | |
| `Frontend Skill/` | `frontend-skill/` | Rename | |
| `shadcn/ui/` | `shadcn/` | Rename | Move contents up one level |
| `HyperFrames*` records | Keep | No change | Already kebab-case |
| `gsap/`, `notebooklm/`, `find-skills/`, `website-to-hyperframes/`, `uiux-pro-max/` | Keep | No change | |

### Deprecations (move to `_deprecated/` or remove)
- `Browser Skill.md` (redundant; Firecrawl covers web automation)
- `Playwright CLI Skill.md` (redundant; Firecrawl CLI preferred)
- `pdf-skill.md` (superseded by the new pdf-* specialized skills)

### Extras (keep but not in target list)
- `claude-design-hyperframes/` – variant for Claude Design; retain

---

## 4. Missing Skills to Create

The following 60+ new capabilities must be added. Each will contain a `SKILL.md` file with the standard sections: Purpose, When to Use, When Not to Use, Inputs, Outputs, Rules, Failure Modes, Checklist.

### AI Agent & AI Engineering
- `ai-agent-failure-analysis` – Diagnose agent failures by analyzing logs, trajectories, and context.
- `ai-agent-retrieval-optimization` – Optimize knowledge retrieval for RAG and context selection.
- `ai-agent-task-planning` – Decompose user requests into step-by-step agent execution plans.
- `ai-context-engineering` – Design optimal context windows, chunking, and information packing for LLMs.
- `ai-evaluation-frameworks` – Systematic methods to evaluate AI outputs with rubrics and benchmarks.
- `ai-memory-architecture` – Design persistent, summarized memory for long-running agents.
- `ai-prompt-systems-design` – Build reusable, maintainable prompt template systems.
- `ai-tool-routing-strategies` – Decide which tool/skill to invoke given user intent.

### Build Web Apps
- `build-web-apps-dashboard` – Design and build data-rich dashboards with appropriate layouts and widgets.
- `build-web-apps-landing-page` – Craft high-conversion landing pages with clear storytelling.
- `build-web-apps-nextjs` – Best practices for Next.js development (app router, Server Components, caching).
- `build-web-apps-observability` – Integrate logging, metrics, tracing for web applications (e.g., Sentry, LogRocket).
- `build-web-apps-vercel` – Build applications optimized for Vercel’s platform (edge functions, middleware, output).

### Deployment
- `deployment-ci-cd` – Configure continuous integration and delivery pipelines.
- `deployment-release-engineering` – Manage release processes, versioning, changelogs, rollbacks.
- `deployment-stripe` – Deploy and configure Stripe integrations (webhooks, test mode, CLI).
- `deployment-supabase` – Deploy and manage Supabase projects (branching, backups, edge functions).

### Frontend
- `frontend-accessibility` – Ensure WCAG compliance, ARIA, keyboard navigation, screen reader support.
- `frontend-cinematic-motion` – Create film-quality motion with timing, easing, and narrative pacing.
- `frontend-cognitive-load-reduction` – Minimize mental effort through progressive disclosure, consistency, recognition over recall.
- `frontend-design-systems` – Build scalable design systems with tokens, component libraries, documentation.
- `frontend-information-density` – Balance clarity and density for expert vs novice users; Miller’s law, visual hierarchy.
- `frontend-interaction-psychology` – Design interactions that feel immediate, precise, physically coherent (springs, hover anticipation).
- `frontend-perceived-performance` – Optimize for user-perceived speed (skeletons, optimistic UI, lazy loading).
- `frontend-rendering-performance` – GPU-accelerated animations, layout thrashing avoidance, frame budget.
- `frontend-scroll-storytelling` – Coordinate scroll position with narrative reveals and scene transitions.

### PDF & Document Processing
- `pdf-content-design` – Layout, typography, and visual design for PDF documents.
- `pdf-knowledge-packaging` – Structure reports, guides, whitepapers for clarity and impact.
- `pdf-research-summaries` – Condense research papers into concise, structured PDF briefs.
- `pdf-structured-reporting` – Automated report generation with consistent templates and data embedding.

### Presentations
- `presentation-information-hierarchy` – Organize slide content for quick comprehension.
- `presentation-narrative-design` – Craft persuasive story arcs for decks.
- `presentation-slide-deck-structure` – Define standard slide types and sequencing patterns.
- `presentation-technical-storytelling` – Translate technical content into engaging narratives.
- `presentation-visual-simplification` – Reduce clutter, emphasize key messages, use whitespace effectively.

### Product
- `product-conversion-psychology` – Apply behavioral principles to increase sign-ups and purchases.
- `product-feature-prioritization` – Framework for deciding what to build next (RICE, WSJF, Kano).
- `product-onboarding-design` – Design first-time user experiences that activate and retain.
- `product-positioning` – Define value proposition, differentiation, messaging.
- `product-pricing-psychology` – Price presentation, anchor effects, decoy strategies.
- `product-prd-generation` – Write clear product requirement documents with user stories and acceptance criteria.
- `product-scope-reduction` – Techniques for cutting scope to ship faster (MoSCoW, MVP definition).
- `product-startup-strategy` – Market entry, business model, early adopters, positioning.
- `product-user-journey-analysis` – Map touchpoints, pain points, and moments of truth.

### Research
- `research-benchmark-comparison` – Fair, reproducible evaluation against baselines.
- `research-contradiction-analysis` – Identify and reconcile conflicting findings across sources.
- `research-decision-memo` – Synthesize research into a recommendation with rationale.
- `research-first-principles-thinking` – Derive solutions from fundamental truths, not analogies.
- `research-paper-distillation` – Extract core contributions, methods, results, limitations.
- `research-synthesis-frameworks` – Combine multiple studies into coherent insights with evidence matrices.
- `research-technical-deep-dive` – Exhaustive exploration of a technical topic with layered details.

### Thinking
- `thinking-abstraction-layering` – Separate concerns into levels of abstraction (details vs big picture).
- `thinking-leverage-detection` – Identify high-leverage interventions (80/20, critical factors).
- `thinking-second-order-effects` – Anticipate downstream consequences of decisions.
- (Already covered: `thinking-constraint-analysis`, `thinking-mental-models`, `thinking-systems-decomposition`)

### Operations
- `operations-decision-frameworks` – Structured approaches (OODA, PDCA, RAPID) for operational decisions.
- `operations-qa-verification` – Define quality assurance processes, test plans, sign-off criteria.
- (Already covered: `operations-debugging-root-cause`, `operations-execution-planning`, `operations-priority-ranking`, `operations-task-breakdown`, `operations-tradeoff-analysis`)

### Writing
- `writing-ai-system-explanations` – Document AI architectures, model cards, system diagrams.
- `writing-design-rationales` – Justify design choices with principles, data, and alternatives.
- `writing-investor-decks` – Compose executive summaries and pitch materials.
- `writing-longform-synthesis` – Collapse large bodies of information into coherent narratives.
- `writing-product-storytelling` – Narrative techniques for product marketing and documentation.
- `writing-technical-architecture` – Describe system structure, components, and interactions for engineers.
- (Already covered: `writing-readmes`, `writing-technical-specs`)

---

## 5. Detailed New Skill Specs

For each new skill, the `SKILL.md` will follow this template:

```markdown
---
name: <skill-name>
description: <one-line description>
---

## Purpose
<Why this skill exists>

## When to Use
<Trigger conditions>

## When Not to Use
<Limitations>

## Inputs
<What the agent receives>

## Outputs
<What the agent produces>

## Rules
<Non-negotiable constraints>

## Failure Modes
<Common pitfalls and how to avoid>

## Checklist
<Step-by-step verification>
```

Full detailed content for all 60+ skills is provided in the accompanying specification document (or will be generated during implementation).

---

## 6. Implementation Plan

### Phase 1 – Rename & Reorganize Existing
- Rename folders to match target names (see mapping table).
- Move `shadcn/ui` -> `shadcn/`.
- Rename `crafting-effective-readmes/` -> `writing-readmes/` and update its `SKILL.md` content to align with the new writing-readmes capability.
- Move `Firecrawl CLI Skill/` -> `firecrawl-cli-skill/`.
- Move `Agents SDK/` -> `agents-sdk/`.
- Move `Frontend Skill/` -> `frontend-skill/`.
- Keep `hyperframes` ecosystem as-is.

### Phase 2 – Deprecate Redundant Skills
- Create `_deprecated/` folder.
- Move `Browser Skill.md`, `Playwright CLI Skill.md`, `pdf-skill.md` into `_deprecated/` with a note explaining deprecation and which skill supersedes them.

### Phase 3 – Create New Skills
- For each missing skill listed in Section 4, create a folder with a `SKILL.md` containing the full specification using the standardized template.
- Priority order:
  1. **Immediate gaps** (the 13 originally highlighted): research-paper-distillation, research-synthesis-frameworks, thinking-systems-decomposition, thinking-constraint-analysis, operations-debugging-root-cause, operations-execution-planning, ai-context-engineering, ai-evaluation-frameworks, frontend-perceived-performance, frontend-interaction-psychology, writing-technical-specs, presentation-narrative-design, pdf-knowledge-packaging.
  2. **Complementary skills** needed to complete categories (e.g., the rest of the research, thinking, operations, frontend, presentation, pdf, writing, build-web-apps, deployment, product series).
  3. **Agent meta skills** (ai-agent-*, ai-memory-architecture, etc.).

### Phase 4 – Validation
- Verify every folder contains a `SKILL.md` file.
- Ensure no deep subdirectories (except tool-specific reference materials which can stay within their folders).
- Check for naming consistency (kebab-case, no spaces or special characters).
- Run a discovery script to ensure agent can enumerate skills by reading folder names.

---

## 7. Success Criteria

- Agent can discover skills by listing `skills/` directory.
- Each skill is narrow enough to avoid hallucination (single responsibility).
- No overlapping responsibilities among skills (each has distinct trigger conditions).
- All high-leverage daily work patterns are covered by at least one skill.
- Naming conventions are consistent across the collection.

---

**Estimated effort**: 4–6 hours to implement full restructure and populate all missing SKILL.md files.

**Risks**:
- Missing niche but important capabilities not captured in the target list.
- Existing skills like `uiux-pro-max` remain monolithic and may duplicate new skills; consider eventual refactor or cross-reference.
- Some target skill names may be too narrow; be prepared to merge adjacent skills if needed.

**Next step**: Get approval on this plan, then proceed with file operations in a single batch to minimize disruption.

---

*End of Plan*