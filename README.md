# Agent Designer

Build and change **governed Agentforce agents** by describing them in plain words, in a conversation with
Claude. The Designer grounds every field on your real org (so nothing is invented), shapes the agent into
small focused topics, writes it for you, checks it, and **stops for your go** at every stage. Nothing
changes in your org until you explicitly say so.

It works in two places:

| Where | What you use | Best for |
|---|---|---|
| **Claude Desktop or claude.ai** | the **Agent Designer connector** (no install) | building and editing agents — the main way to use it |
| **Claude Code** (terminal) | this **plugin**: a live side pane, a guided walkthrough, and two setup guides | learning it step by step, and working from a terminal |

> **Thin client.** The governed build runs on **the gateway serving your org**, not here. No credentials,
> no org data and no build logic live in this repository.

## Claude Desktop or claude.ai — the connector
1. Open **Settings → Connectors → Add custom connector**. Name it (for example "Agent Designer") and paste
   the connector URL your administrator gave you. It ends in `/mcp`.
2. The first time you use it, Claude opens a sign-in page. Sign in with the login your administrator
   set up for you (your Metalligence login, the same one you use for the Intelligence app).
3. In a new chat, ask **"What can the Agent Designer do?"**, or pick a starting point from the **+** menu:
   *Start here*, *Build an agent for my team*, *Build a customer chat agent*, *Change a live agent*,
   *Is my agent live?*

Each step shows a **card** in the conversation: the stage you are on, what is happening, what you decide,
and what your go starts next.

**Help is built in.** Ask Claude anything about the Designer: "what is a tier?", "why was my field
crossed out?", "how do I set up the chat window?". Answers come from the Designer's own guide, and Claude
names the section it used. If the guide doesn't cover something, Claude says so rather than guessing.

## What it builds
- **Internal agents** for your people. Each works on the right records: the user's own, their team's, or
  everything.
- **Customer-facing chat agents** for your website, with a bot user, a pre-chat form, a hand-off to a
  person, and a limit on unanswered questions.
- **Changes to live agents**: governed edits checked against the live version, verified after they go
  live.
- **Status and activation**: which version is live, and switching it on or off.

A new agent moves through nine stages, each pausing for your go: **ground → propose → map → frame →
resolve → author → actions → draft → gate**. Then a **dry run** previews the deploy without touching the
org, and a **live deploy** happens only on your explicit yes.

## Safety
- **Grounded:** every object and field comes from a live read of your org's structure. A field that does
  not exist is dropped, never invented.
- **Read-only until you say otherwise:** designing, drafting, the gate and the dry run change nothing.
  Only a live deploy, an edit's live update, creating a bot user, or activating/deactivating changes the
  org, and each needs your explicit yes.
- **Your records stay in your org:** the Designer reads the shape of your org (objects, fields), not your
  customer data.
- **Scoped access:** every agent gets its own permission set covering exactly what it uses.

## Claude Code — this plugin
```text
/plugin marketplace add jsmcdani/agent-designer
/plugin install agent-designer
```

It contains:
- **`/designer`**: opens a live side pane (the intro and help first, then each stage as it lands).
- **`/designer-demo`**: a guided teaching walkthrough, one stage at a time, narrated in plain words, through
  the gate to a dry run.
- Two **setup guides** the Designer points to when a step is your org's own setup:
  **`enhanced-chat-setup`** (the customer chat window) and **`agent-knowledge-setup`** (Knowledge
  Articles vs a Data Library, and why an agent finds nothing). On Desktop and claude.ai the same guides
  come through the connector's built-in help.

Point the walkthrough at the gateway serving your org (your administrator gives you the URL), and supply
your login at runtime. **Never hardcode credentials.**
```text
export AGENT_DESIGNER_URL="https://<the-gateway-serving-your-org>"
```
Run the login yourself with `! …` so your password stays in your shell; only the returned token is kept.
The pane reads `~/.claude/designer-pane-state.json`, which is local to your machine and holds no secrets.

See **[GETTING-STARTED.md](./GETTING-STARTED.md)** for a first-agent walkthrough.

---
© Platform Technology, Inc. Licensed under the MIT License — see [LICENSE](./LICENSE).
