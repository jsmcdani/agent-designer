---
name: agent-knowledge-setup
description: Help an admin give an Agentforce agent its knowledge answers when the Agent Designer steps out for it - choosing between Knowledge Articles (keyword search over whole published articles, the default) and an Agentforce Data Library (vector search over chunks, for long documents), checking that published articles actually reach the agent, binding an agent to its library, and diagnosing "the agent answers from memory / finds nothing". Use when a Designer result carries step_out about knowledge, data library, retriever, grounding or articles, or the user asks "set up knowledge for my agent", "why doesn't my agent find the article", "connect the data library", "agent makes up answers".
---

# Agent knowledge setup — the step-out guide

The Agent Designer builds the agent; it does **not** create or change the org's knowledge store. When a
design needs knowledge the org doesn't have ready, the Designer returns a `step_out`. You help the admin
here, with what they tell you and what you can read, then hand back with `resume`. Never claim a step
was done that you did not see done.

## Rule zero — content goes in by PUBLISHING, never by writing the library
Content reaches an agent one way: an admin authors a Knowledge Article and **publishes** it. For a Data
Library, the platform ingests published articles itself. You **never** create, edit, refresh, re-index or
load content into a Data Library, and never automate that. Reading a library and binding an agent to it
are fine. If the admin wants a new library, they create it in Setup; you explain the choices.

## 1. Pick the path (ask, don't assume)
| The content is… | Use | Why |
|---|---|---|
| Help answers, policies, how-tos, business rules (short articles) | **Knowledge Articles** searched by keyword (the Designer's knowledge action) | Deterministic: the latest **published** version, whole article, with a citation. No Data Cloud dependency. |
| Long documents (contracts, manuals, 100+ pages) where the answer is a passage | **Data Library** (vector search over chunks) | Finds a passage inside a huge document. Fuzzy by nature: it is not guaranteed to pick the latest version. |

Default to Knowledge Articles. Use a Data Library only when the content really is long-document. If both
are needed, keep them apart by **record type** on the Knowledge object (for example `FAQ` vs
`Document_Chunk`), not by a new custom field or by data categories (see gotchas).

## 2. Knowledge Articles path — what must be true
1. Lightning Knowledge is on, and the articles are **Published** (Online), latest version.
2. The body is in a field the action reads (commonly a rich-text answer/content field, else `Summary`).
   Ask which field holds the answer.
3. **Every reader can read it**: employees AND the agent's run-as user (a bot/service agent user has its
   own license; it gets access only from its permission set). Read access to the Knowledge object, the
   record types used, and the body field.
4. The agent's knowledge action is **declared** in the subagent and the instructions say the agent
   **MUST call it before it answers**. Merely naming an action in instructions does not wire it: the
   agent then answers from memory and can invent article titles.
5. Prove it: ask the agent a question whose answer is only in one article; the reply must cite that
   article.

## 3. Data Library path — what must be true
Check the layers in order, read-only. Stop at the first empty one and report it.
1. **Data Cloud CRM connection** points at THIS org and is connected (Data Cloud Setup → Salesforce CRM).
   After a **sandbox refresh** the org id changes and the connection keeps pointing at the old org: the
   streams can't run, the library stays empty, and adding knowledge in the library UI fails with an
   internal error. Reconnecting is an admin OAuth step in Data Cloud Setup — theirs, not yours.
2. **Data streams** for Knowledge (`Knowledge_kav…`) are active and have run
   (`GET /services/data/v<org api version>/ssot/data-streams`; `NEEDS_ACTIVATION` = not ingesting).
   Activating a stream is an org-config change: the admin decides.
3. **Rows exist** in the ingested-article object, the chunk object, and the index object for the library
   (Data Cloud query: `POST /services/data/v<ver>/ssot/query-sql`). All three at 0 = ingestion problem,
   not agent wiring.
4. Library status (Setup, or the library status endpoint) is ready — not "update or provisioning in
   progress".
5. **One library per agent.** Studio attaches one; a library can hold several sources (Knowledge + files
   + URLs), so consolidate sources rather than expect two libraries.
6. The library's source must match where the articles are. A library filtered to a data category finds
   nothing if the articles carry no categories.
7. The agent is bound to the library: either the library's generated **retriever** action
   (agent-script `target: "retriever://<retriever API name>"`, inputs searchText / resultCount, output
   results) or the knowledge action bound to the library's config id. Re-adding an agent to a library mints
   a **new** id; ids copied from old metadata are dead.
8. Intent test straight against the index (read-only) before testing the agent: a vector search for the
   question should return the expected article's chunk.

## 4. "The agent finds nothing / answers from memory" — triage
1. Is the action actually declared and enabled in that subagent (check the trace's enabled tools)?
2. Is the article published, latest, readable by the run-as user?
3. Data Library only: run the layer checks above top-down.
4. Only then look at wording of the question vs the article.
Never fix a miss by pasting the article text into the agent's instructions — that hides the broken path.

## Gotchas (each one cost a real cycle)
- A **new custom field** used to filter or hold the answer starts with no read access for anyone,
  including admins and the bot user → "No such column". Prefer standard fields (record type) for splits.
- **Data categories** need visibility granted to every role/permset/profile and the bot user — same trap.
- A knowledge action with **boolean** inputs, or rich-text / Apex-defined outputs, can make preview fail
  with an opaque 422. Keep inputs/outputs to plain strings (and lists of strings).
- An out-of-the-box action target without its `source` is rejected ("Please specify a source…").
- A sandbox refresh can also disable agents and Data Cloud streams — re-check after every refresh.
- Use the org's own API version on REST calls; older versions return NOT_FOUND on newer endpoints.

## Handing back
Tell the user plainly what is ready, what is still theirs, and call the step_out's `resume.tool` with the
same design id once the blocking piece is done. The Designer re-checks; it does not take your word for it.
