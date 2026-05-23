# Setup Guide — Deploying the Persona System

## Prerequisites
- Hermes Agent (or any AI framework that supports persona injection)
- Git (for version control)

## Step 1: Clone the Persona Files

```bash
git clone https://github.com/iNfamousJerk/agent-persona-clone.git ~/.hermes/agent-persona
```

Or copy manually:
```bash
mkdir -p ~/.hermes/agent-persona
cp -r persona/* ~/.hermes/agent-persona/
```

## Step 2: Customize

Edit each file to match your agent and user:
- `Identity.md` — Set the agent's name, role, purpose
- `User.md` — Describe who the user is
- `Memory.md` — Add initial shared history
- `Soul.md` — Usually fine as-is, tweak tone if desired

## Step 3: Point Your Agent Config

For **Hermes Agent**, the persona path is set in config.yaml. Ensure it points to `~/.hermes/agent-persona/`.

For other frameworks, inject these files into your system prompt template or load them in your agent's initialization hook.

## Step 4: Verify

Make sure the agent can read the files and respond in the configured tone:
```bash
# Test that persona files are loaded
ls ~/.hermes/agent-persona/
# Should show: Identity.md Memory.md Soul.md User.md
```

## Step 5: Create an Evolution Repo (Optional)

```bash
# On GitHub, create a new public repo (e.g., "my-agent-evolution")
# Then:
git clone https://github.com/YOUR_USER/my-agent-evolution.git
cp ~/.hermes/agent-persona/*.md my-agent-evolution/persona/
cd my-agent-evolution
git add -A && git commit -m "Initial persona snapshot"
git push
```

Set up auto-commits to track every change:
```bash
# Every 4 hours, sync persona changes to GitHub
hermes cron create '0 */4 * * *' \
  --name "Persona Auto-Commit" \
  --prompt "Check if persona files changed. If so, copy to evolution repo and commit+push."
```

## Step 6: Self-Review Cron (Optional)

```bash
hermes cron create '0 */8 * * *' \
  --name "Persona Self-Review" \
  --prompt "Read persona files, review recent interactions, update if anything meaningful changed."
```

This keeps the persona fresh without manual intervention.