# Step 17: Architecture, Scope and CLAUDE.md

Before Claude Code or Codex writes your product, you decide what it is. In this step you define the first complete slice: one professional outcome a customer pays for, covered completely, end to end. You write down the architecture decisions (patterns, dependencies to avoid, trade-offs you accept) in `venture/product/CLAUDE.md`, so every session follows them. You write a scope document that says what the MVP does, what it deliberately doesn't, and what user evidence would justify adding something. You write the one-page spec and its failure cases. And you get written permission from your pilot customers for the data the slice will touch.

> 🚀 **For your venture:** Ledger Desk's first slice is one month of books kept and closed for one small shop: transactions in, categorized, matched to the bank, exceptions chased, reports out, signed by the accountant. Not payroll, not tax returns, not a second country. Those wait for evidence.

**Time:** about 6 hours.

## Learn first

- [33.2 Write the spec](https://agentfactory.panaversity.org/affordable-self-improving-ai-workers/building-a-durable-ai-worker/write-the-spec/). The one-page spec and its failure cases, as Part IV writes them.
- [32.8 Set up once, and build with Claude Code](https://agentfactory.panaversity.org/affordable-self-improving-ai-workers/choosing-the-foundation/set-up-once-with-claude-code/). What goes in `CLAUDE.md`, and why.
- [27.1 Workflow or agent](https://agentfactory.panaversity.org/building-ai-workers/agent-architecture/workflow-or-agent/). Which parts of your slice need a model's judgment, and which are fixed steps.
- [26.1 Why long sessions drift and bloat](https://agentfactory.panaversity.org/building-ai-workers/context-engineering/why-long-sessions-drift-and-bloat/). Why decisions live in files, not in a long chat.
- [*The Founder's Playbook*](https://claude.com/resources/guides/the-founders-playbook-building-an-ai-native-startup), the MVP stage: defining your architecture before you build, and defining and enforcing your MVP scope.

## Why this step matters

Claude Code or Codex builds whatever you ask, as fast as you ask. Without written architecture, each session makes its own choices and the product drifts. Without a written scope, every good idea gets built, and the MVP never ships. A complete slice, held to a scope, is what lets you put a real product in front of real users in weeks, not months.

## The trap to avoid

Two traps, both named in the playbook. **Agentic technical debt**: code written fast, by sessions that each made sensible local choices that don't fit together. **Zero-friction scope creep**: when building costs nothing, everything gets built. Your defence against both is in files: `CLAUDE.md` for the architecture, and a scope document with an evidence rule for anything new.

## What you will learn

- Choose the first complete slice: one outcome, covered completely
- Write architecture decisions that Claude Code or Codex follows in every session
- Write a scope with a rule for what gets added, and use it to say no
- Write a one-page spec and its failure cases, Part IV's way
- Get written permission for the data your pilot will touch

## What you will build

In `venture/product/`:

- `CLAUDE.md`, grown from step 16: the slice; the architecture (one Durable Object per conversation, one Workflow per business process, Neon for records, the company always from the signed-in user, side effects replay-safe); dependencies to avoid; trade-offs accepted; the commands to run; and a "never" list.
- `spec.md`, one page for the slice: the job, the inputs, the tools, the approvals, the outputs, and at least eight failure cases (for Ledger Desk: a duplicate bank line, a refund, a missing receipt, a transaction in another currency, an owner who never answers, the accountant rejecting the close, a crash after posting, two messages at once).
- `docs/sessions/template.md` and `docs/sessions/log.md`: what each AI session starts with and records.

In `venture/docs/`:

- `scope.md`: what the MVP does, what it deliberately does not, and the **evidence rule**: what a user must show (for example, three pilot customers asking unprompted) before something is added.
- `data-permission.md`: what data the slice touches, and a redacted copy of each pilot customer's written permission to use it (or the request you sent, if it is pending).

## Key concepts

- **Complete slice**: One outcome a customer pays for, built end to end, rather than many outcomes built halfway.
- **Architecture decision**: A choice about how the product is built, written down with its reason.
- **Evidence rule**: The user evidence required before something is added to the scope.
- **Failure case**: A situation the product must handle correctly, written before the code.
- **Session log**: A record of each AI session: the goal, what changed, what was decided.

## Outline

1. One outcome, covered completely
2. The architecture, written down
3. Scope, and the evidence rule
4. The spec and its failure cases
5. Sessions that start from files
6. Permission for the data

## Prerequisites

- [Step 16](../step-16-choose-the-foundation/)

## Build it with Claude Code or Codex

> 🧭 **Work with the [Panaversity AI Method](../docs/panaversity-ai-method.md).** This step writes the briefs every later build step uses.

> 🦄 **One human and AI: the three roles Claude Code or Codex plays in this step.** As your **co-founder**, it asks what you are leaving out, and why. As your **developer**, it writes the architecture, the scope and the session settings. As your **domain expert**, it checks that the slice is one real piece of work a professional would recognize. Its domain knowledge is a draft, not evidence: a qualified professional checks anything a customer relies on.

> 🔁 **Building with Codex?** This step's book lessons are written for Claude Code. [This table](../docs/panaversity-ai-method.md#if-you-build-with-codex) maps each Claude Code setting they use to its Codex equivalent.

**1. Start a new session for this step.** Open your local `learn-ai-native-startup` folder in Claude Code (the **Code** tab of Claude Desktop) or in Codex (the Codex app), start a new session for step 17, and write your "Done when" sentence at the top of `step-17-architecture-scope-and-claude-md/NOTES.md`.

```text
You are my co-founder for this step. Read AGENTS.md, step-17-architecture-scope-and-claude-md/README.md, venture/CLAUDE.md, venture/product/CLAUDE.md and my NOTES.md from the previous step. Tell me in a few lines what this step asks of me and of you, what you need from me first, and which commands you will need my permission to run. Don't change any files yet.
```

**2. Choose the slice.**

```text
Read venture/docs/idea-gate.md, solution-concept.md, expert-rules.md and review-contract.md. Help me choose the first complete slice: one outcome a customer pays for, covered end to end. Give me three candidates, and for each what it includes, what it leaves out, and whether a pilot customer would pay for it alone. I'll choose. Don't write files yet.
```

**3. Write the architecture.**

```text
Grow venture/product/CLAUDE.md with the architecture for the slice I chose: the patterns (one Durable Object per conversation, one Workflow per business process, Neon with forced row-level security for records, the company always from the signed-in user, side effects saved with api.memo before any outside call), the dependencies to avoid and why, the trade-offs I accept, the commands, and a "never" list. For each decision, give the reason in one line. Keep it under 120 lines; link to longer docs rather than growing it.
```

**4. Write the scope.**

```text
Draft venture/docs/scope.md: what the MVP does, what it deliberately does not (list at least five tempting features and why each waits), and an evidence rule for adding anything. Then apply the rule to a feature idea of mine: [your idea]. Log the decision in venture/docs/decision-log.md.
```

**5. Write the spec yourself.** Write `venture/product/spec.md` for the slice, with at least eight failure cases, by hand, with your expert for the rules. Then ask Claude only to review it:

```text
Review venture/product/spec.md against book lesson 33.2 and my expert-rules.md. List failure cases a real [bookkeeper] would meet that I've missed, and any rule in the spec that contradicts expert-rules.md. Don't edit the spec.
```

**6. Sessions and permission.**

```text
Create venture/product/docs/sessions/template.md (what each session reads first, its goal, its "done when", and what it records) and an empty log.md. Then draft venture/docs/data-permission.md: what data the slice touches, why, where it is stored, who can see it and how long it is kept, and a short permission request I can send to pilot customers. Leave space for redacted copies of their replies, and never write a customer's name.
```

**7. Talk it through with your co-founder.** Defend the scope. Claude Code or Codex is your co-founder: it asks, challenges and proposes, and you decide.

```text
Act as the co-founder who wants more features. Propose three tempting additions to the MVP, and let me defend the scope against each with evidence from our interviews. List any addition I couldn't argue out, as a question for the pilot. Ask one question at a time, say plainly when you disagree, and don't change any files unless I ask you to. Record any decision we make in venture/docs/decision-log.md.
```

**8. Improve, check and commit.** Paste the [end-of-step prompt](../docs/panaversity-ai-method.md#a-prompt-for-the-end-of-each-step) and let Claude improve the work in rounds. Then, in GitHub Desktop, read the whole diff (no secrets, no personal details, no customer data), commit it as `step-17: <what you did>`, tag it `step-17-done` in **History**, and click **Push origin**.

## Testing targets

- The spec has at least eight failure cases, checked by your expert
- One feature refused by the evidence rule, logged with the reason

## Submission checklist

Submit through your **fork**, following [SUBMITTING.md](../SUBMITTING.md). ⛔ Do not open a pull request to the academy repo.

- [ ] Your fork is synced with the academy repo
- [ ] This step's work is committed in `venture/`, with your notes in `step-17-architecture-scope-and-claude-md/NOTES.md`
- [ ] No secrets, no real person's personal details and no customer data are committed
- [ ] `venture/product/CLAUDE.md` records the architecture decisions with their reasons
- [ ] `scope.md` says what the MVP does and doesn't, with an evidence rule
- [ ] One feature idea was refused because the scope's evidence rule was not met, with the reason in the decision log
- [ ] `spec.md` has at least eight failure cases, written before any product code
- [ ] `data-permission.md` lists the data the slice touches, with pilot customers' written permission (redacted) or the pending requests
- [ ] `NOTES.md` starts with your "Done when" sentence, and records what you did, your Gilsdorf grades with their evidence, and what you would do differently
- [ ] Tagged `step-17-done` and pushed

## References

- [33.2 Write the spec](https://agentfactory.panaversity.org/affordable-self-improving-ai-workers/building-a-durable-ai-worker/write-the-spec/)
- [*The Founder's Playbook*](https://claude.com/resources/guides/the-founders-playbook-building-an-ai-native-startup)

---

← [Step 16: Choose the Foundation](../step-16-choose-the-foundation/) · [Roadmap](../README.md#roadmap) · [Step 18: Build the Durable Worker](../step-18-build-the-durable-worker/) →
