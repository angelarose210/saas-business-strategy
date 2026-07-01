# SaaS Business Strategy

A Claude skill bundle that helps SaaS founders go from idea to go-to-market plan. An intelligent router detects what you need and dispatches to the right module — or chains them all for a full GTM run.

## What It Does

- **Marketing Research**: Competitor landscape mapping, avatar profiling (desires, problems, conflicts), market awareness/sophistication stages, value propositions, mental model reframes
- **Pricing Strategy**: Tier design, annual vs monthly optimization, charm pricing psychology, $1 trial strategy, affiliate program math, unit economics, SaaS valuation multiples
- **Smart Routing**: Detects intent and loads the right module automatically, or chains Research → Pricing → Copy for comprehensive planning

## Quick Start

```
Use /saas-business-strategy

"I have a SaaS idea for [niche]. Help me figure out pricing and positioning."
```

The router will detect you need both research and pricing, run the intake interview, then guide you through each module sequentially.

## Example

**Input**: "I'm building an AI video editor for YouTubers. How should I price it?"

**Output flow**:
1. Router detects: pricing + needs competitive context
2. Loads marketing-research → competitor landscape, avatar profiling
3. Loads saas-pricing-strategy → tier design, trial strategy, affiliate math
4. Delivers: recommended tier structure, trial flow, affiliate commission rates, all grounded in competitor data and avatar willingness-to-pay

## Install

### Hermes
Copy `hermes/marketing/saas-business-strategy/` to `~/.hermes/skills/marketing/`

### Codex CLI
Copy `codex/.agents/skills/saas-business-strategy/` to `.agents/skills/` in your project

### OpenClaw
Copy `openclaw/skills/saas-business-strategy/` to `.agents/skills/` in your project

### Claude Code
Copy `claude/.claude/rules/saas-business-strategy.md` to `.claude/rules/` in your project.
For the full sub-skill experience, also copy the Hermes-format sub-skills directory.

## Bundle Contents

```
saas-business-strategy/
├── SKILL.md                          # Router
├── sub-skills/
│   ├── marketing-research/
│   │   └── SKILL.md                  # Avatar, positioning, competitors
│   └── saas-pricing-strategy/
│       ├── SKILL.md                  # Pricing, trials, affiliates, valuation
│       └── references/
│           ├── pricing-psychology-research.md
│           ├── saas-valuation.md
│           ├── affiliate-tooling.md
│           └── trial-strategy-data.md
```

## Not Included

- Sales page copywriting (pairs well but is a separate skill — use your preferred copy framework)
- Stripe/billing implementation code (this skill advises strategy, not writes integrations)
- Industry-specific competitor databases (uses web search for current data at runtime)

## Credits

- Marketing Research module adapted from [claude-marketing-research-skill](https://github.com/ishwarjha/claude-marketing-research-skill) by Ishwar Jha (Apache 2.0)
- Pricing Strategy module: original work incorporating ProfitWell/Paddle benchmarks, OpenView data, and academic pricing psychology research
- Router and bundle packaging: original work

## License

MIT
