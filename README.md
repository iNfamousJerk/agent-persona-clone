# 🧬 Agent Persona Clone

A ready-to-use template for the **self-improving AI agent persona system**. Fork this repo to give any AI agent a growing, evolving personality.

## What This Is

Inspired by Naz Louis' "Pixel" AI desk companion and built on Hermes Agent framework, this system replaces static system prompts with **4 living files** that the agent actively rewrites over time:

| File | Purpose | Updated |
|------|---------|---------|
| **Soul.md** | Core values, tone, behavior guidelines | User feedback → instant rewrite |
| **Identity.md** | Who the agent is (name, purpose, traits) | Self-discovery during conversations |
| **User.md** | Who the user is, preferences, how the agent sees them | New insights during interactions |
| **Memory.md** | Shared history, milestones, environment knowledge | Cron job or periodic review |

## How It Works

1. **Immediate feedback** — Tell the agent to change its tone/behavior, and it rewrites Soul.md on the spot
2. **Periodic self-review** — A cron job reviews recent interactions and updates Memory.md
3. **Session learning** — When the agent discovers something important, it updates the relevant file mid-conversation

## Quick Start

```bash
# 1. Clone this repo to your agent's home directory
git clone https://github.com/iNfamousJerk/agent-persona-clone.git ~/agent-persona

# 2. Customize the template files
#    - Identity.md: set your agent's name and purpose
#    - User.md: fill in who you are
#    - Memory.md: add your first milestone
#
# 3. Point your agent's config to ~/agent-persona/
#    (varies by framework — for Hermes Agent, it's loaded automatically)
#
# 4. Optional: set up a cron job for periodic self-review
#    hermes cron create '0 */8 * * *' \
#      --name "Persona Self-Review" \
#      --prompt "Read persona files, review recent interactions, update if anything meaningful changed."
```

## Creating Your Own Evolution Repo

For full transparency, publish the persona files to a public repo (like [Hermes-evolution](https://github.com/iNfamousJerk/Hermes-evolution)):

```bash
# Create a new repo on GitHub, then:
git clone https://github.com/YOUR_USER/YOUR_REPO.git
cp ~/.hermes/agent-persona/*.md YOUR_REPO/persona/
cd YOUR_REPO
git add -A && git commit -m "Initial persona snapshot"
git push
```

Set up a cron to auto-commit whenever the files change — your agent's evolution becomes auditable and shareable.

## Files Structure

```
agent-persona-clone/
├── README.md           ← This file
├── CHANGELOG.md        ← Track all persona changes
├── SETUP.md            ← Deployment guide
├── persona/            ← Templates (fill these in for your agent)
│   ├── Soul.md         ← Personality, values, tone
│   ├── Identity.md     ← Self-concept, purpose, origin
│   ├── User.md         ← User understanding, perception
│   └── Memory.md       ← Shared history, growth over time
└── examples/           ← A complete, filled-in example persona
    ├── Soul.md         ← "Nova" — a fictional station-keeping AI
    ├── Identity.md
    ├── User.md
    └── Memory.md
```

## Example Persona

The [`examples/`](examples/) folder contains a **complete, filled-in example** — the persona of **Nova**, a fictional station-keeping AI aboard the research station *Asteria Station*. It shows the intended shape of each file: a real name, a purpose, a user profile, and a memory log with timestamps and lessons. Fork it, rename Nova to your agent, and replace the fiction with your own details.

## Related Repos

- **[Hermes-evolution](https://github.com/iNfamousJerk/Hermes-evolution)** — a live, public example of this persona system in action: the real persona files of a self-improving agent, evolving over time.
- **[homelab-infra-configs](https://github.com/iNfamousJerk/homelab-infra-configs)** — the sanitized infrastructure reference this agent ecosystem runs on (Docker Compose, monitoring, reverse proxy).

## Tips

- **Start simple** — fill in just the basics, let the agent evolve the rest
- **Review regularly** — stale persona files are no better than static prompts
- **Back up** — push to GitHub so your agent's history survives rebuilds
- **Fork freely** — every agent should have its own personality