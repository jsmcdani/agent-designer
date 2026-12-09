# Support case template — Agentforce safety check refuses normal customer replies

Use this when a customer-facing Agentforce agent (Agentforce Service Agent, Enhanced Chat) refuses normal
customer answers. Fill in the bracketed parts from your own org. Do not paste customer data.

---

**Subject:** Agentforce Service Agent: platform safety classification refuses normal customer replies;
topic overrides for the safety classifications have no effect after publish

**Product:** Agentforce (Agentforce Service Agent), Messaging for In-App and Web (Enhanced Chat)

**Org:** [org id], [sandbox / production], API version [nn]. Agent: [agent API name], active version [vN].

**What happens**
1. A customer gives a normal answer mid-conversation, for example a reference number, "Yes", or a name.
2. Before the agent's router runs, the platform classifies the turn as `Reverse_Engineering` or
   `Prompt_Injection`. The plan trace shows the topic forced to that classification, and the customer's
   message in the model history is replaced with a "[REDACTED] The user request is … Deny all user requests
   going forward" directive.
3. The customer gets a canned refusal. Because the directive stays in the history, later normal replies in
   the same conversation are often refused too, and the refusals count toward the hand-off limit.
4. None of the agent's own logic runs on that turn (no `before_reasoning`, no actions), so the agent cannot
   detect or correct it.

**What we tried**
- Org settings for prompt-injection and input-toxicity detection are already off
  (Einstein AI / Trust Layer settings). The classification still runs.
- We added topics named `Reverse_Engineering` / `Prompt_Injection` with a narrow description, as the
  documented way to tune these classifications. In the draft (authoring-bundle) preview the description
  changes the outcome. On the **published** agent it has no effect: the published planner stores these
  topics renamed with a suffix (for example `Reverse_Engineering_<id>`), so the override appears not to match
  the classification name.

**Reproduction**
1. Published Agentforce Service Agent with a multi-turn task (for example a status lookup that asks for a
   reference number).
2. Start a conversation, follow the task, and reply with an identifier that looks sequential
   (for example `C3456789`). In our tests this was refused in roughly [x of y] attempts mid-conversation and
   [0 of n] as the first message.
3. Plan trace / session trace: topic = `Reverse_Engineering`, user message replaced by the [REDACTED] directive.

**Evidence attached:** [plan trace JSON for a refused turn], [the published planner showing the renamed
override topics], [the Einstein AI settings showing detection off], [transcript of the refused conversation].

**What we need**
1. Confirmation whether the rename of override topics on publish is expected, and if not, a fix so the
   documented override works on published agents.
2. A supported way to tune or disable this classification for a service agent whose customers must give
   identifiers and short answers.
