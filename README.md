# idea-vetter

An [OpenClaw](https://openclaw.ai) agent skill for vetting app, product, and startup ideas.

Cuts through ChatGPT-style hype with structured competitive research, tech feasibility analysis, unit economics validation, legal risk assessment, and real market signal detection. Delivers an honest **Go / Caution / Pass** verdict.

## What It Does

When someone shares an app idea (or a ChatGPT conversation about one), this skill guides the agent through six research dimensions:

1. **Direct Competitors** — Who's already doing this? (Includes App Store + Product Hunt)
2. **Adjacent Competitors** — Who's doing pieces of this?
3. **Tech Feasibility** — Can it actually be built today? Per-component ratings.
4. **Unit Economics** — Real API costs, margin analysis, pricing reality check.
5. **Legal & Regulatory** — Deepfake laws, HIPAA, platform policies, etc.
6. **Market Signal** — Reddit, HN, Twitter — do people actually want this?

Then synthesizes into a scorecard and verdict with a recommended MVP if warranted.

## Install

```bash
clawhub install idea-vetter
```

Or manually: copy the `SKILL.md` into your OpenClaw workspace's `skills/idea-vetter/` directory.

## Usage

Just tell your agent:
- "Vet this app idea: [description]"
- "Is this a good product idea?"
- "My friend shared this concept, is anyone already doing this?"
- "Should we build this?"

The skill triggers automatically based on the description keywords.

## Modes

- **Quick Mode** — Fast inline pass (~2 min). Good for "is this worth exploring?"
- **Full Mode** — Spawns a sub-agent for deep parallel research (~3-5 min). Use for serious vetting.

## Anti-Hype Design

This skill is deliberately designed to counter common AI assistant failure modes:

- ✅ Verifies cost claims with real API pricing
- ✅ Searches App Store / Play Store (not just web)
- ✅ Checks Reddit/HN for actual demand signal
- ✅ Flags "nobody is doing this" claims for extra scrutiny
- ✅ Applies realistic timeline estimates (not the "3-6 weeks" ChatGPT loves)

## License

MIT
