# Getting Started — Agent Designer

The Agent Designer builds **governed Agentforce agents** for your Salesforce org from a plain description.
You describe what you want; it confirms the real fields on your org (nothing is invented), shapes small
focused topics, writes the agent for you, checks it, and stops for your approval at every stage.

This page gets you to your first agent in Claude Desktop or claude.ai. (Using Claude Code instead? See the
end.)

---

## 1. Connect (about a minute)

1. In Claude Desktop or claude.ai, open **Settings → Connectors → Add custom connector**.
2. Name it **Agent Designer** and paste the connector URL your administrator gave you (it ends in `/mcp`).
3. Start a new chat and ask **"What can the Agent Designer do?"** Claude opens a sign-in page the first
   time: use your Metalligence login, the same one you use for the Intelligence app.

You'll get a short welcome: what the Designer builds, how a design moves, and what is safe.

## 2. Describe your first agent

Say what the agent should do, who uses it, and what it should help with. No object names or API
knowledge needed. For example:

> *Build an agent that shows our service reps the status of their own open cases.*

Or pick **Build an agent for my team** from the **+** menu.

## 3. Move through the stages

Each stage shows a card and **pauses for your go**. The card tells you what this stage did, what you
decide, and what comes next. Say **"go on"**, or ask for a change first.

| Stage | What happens | What you decide |
|---|---|---|
| **Ground** | reads your org's objects and fields live | are these the right objects? |
| **Propose** | splits the job into topics, one job each | add, remove, rename or merge topics |
| **Map** | binds real fields to each topic; an invented field is **dropped** | are these the right fields? |
| **Frame** | places the agent | whose records: their own, their team's, or everything |
| **Resolve** | compares each topic with proven building blocks | reuse a block or author a new topic |
| **Author** | drafts each new topic and checks it doesn't overlap another | read the drafts |
| **Actions** | defines what each new topic reads or changes | confirm what it may do |
| **Draft** | names and assembles the agent | its developer name and label |
| **Gate** | runs the full checks | nothing if it passes; otherwise Claude explains each fix |

Everything up to here, and the **dry run** that follows, is **read-only**: nothing in your org changes.
A **live deploy** happens only after you explicitly say so.

Not sure what something means? Just ask, for example **"what do I decide here?"** or **"what is a tier?"**.
Answers come from the Designer's guide, for the stage you're on.

## 4. After it's live

- **"What's the status of <agent>?"** shows which version is live.
- **"Change my agent <name>"** starts a governed edit, checked against the live version and verified
  after it goes live.
- A **customer-facing** agent adds a bot user and the customer chat setup. When a step belongs to your
  org's own setup (like creating the chat window), the Designer stops and tells you what to do, with the
  guide for it.

---

## If something looks off
- **"There was a problem displaying content"** or **"Unable to reach"** on a card: start a new chat. If it
  persists, remove the connector and add it again with the same URL.
- **The design seems to have stopped:** it's waiting for your go. Say "go on".
- **Anything else:** ask Claude. The built-in help covers troubleshooting, and says plainly when something
  isn't covered.

## Using Claude Code instead
Install the plugin (`/plugin marketplace add jsmcdani/agent-designer`, then
`/plugin install agent-designer`), set `AGENT_DESIGNER_URL` to the gateway URL you were given, then run
**`/designer`** for the live pane and **`/designer-demo`** for the guided walkthrough.

---

Questions along the way? Reach out to your Designer administrator.
