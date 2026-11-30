# Step 29: The Worker Platform

One worker for two pilots is a product. Many workers for many companies is a platform, and it needs three jobs done above the worker. In this step you build them, from Part IV's Chapter 35: a **control plane** (a registry of workers with versioned definitions, their lifecycle, assignments routed to the right worker, and usage charged to each); a **model router** behind Cloudflare AI Gateway (a model registry with prices, limits and allowed data classes, routing by activity and data class, and fallbacks that never send data where it may not go); and **governance** (role contracts checked in code on every tool call and Workflow start). You add a context planner and a routing report.

> 🚀 **For your venture:** Ledger Desk now runs a categorizing worker, a close worker and an owner-questions worker, for many shops. Categorizing a coffee purchase can go to an economy model; anything with a bank account number stays on a model your data terms allow; and only the close worker may post entries.

**Time:** about 12 hours.

## Learn first

- [Chapter 35. The Worker Platform](https://agentfactory.panaversity.org/affordable-self-improving-ai-workers/the-worker-platform/overview/), sections [35.1 Three jobs above the worker](https://agentfactory.panaversity.org/affordable-self-improving-ai-workers/the-worker-platform/three-jobs-above-the-worker/), [35.2 How today's tools realize it](https://agentfactory.panaversity.org/affordable-self-improving-ai-workers/the-worker-platform/how-today-s-tools-realize-it/), [35.3 The control plane](https://agentfactory.panaversity.org/affordable-self-improving-ai-workers/the-worker-platform/the-control-plane/), [35.4 Model routing](https://agentfactory.panaversity.org/affordable-self-improving-ai-workers/the-worker-platform/model-routing/), [35.5 The role contract in code](https://agentfactory.panaversity.org/affordable-self-improving-ai-workers/the-worker-platform/the-role-contract-in-code/) and [35.6 Context on a budget, and seeing the cost](https://agentfactory.panaversity.org/affordable-self-improving-ai-workers/the-worker-platform/context-and-cost/).
- [Lab 35: Two companies, two workers, one platform](https://agentfactory.panaversity.org/affordable-self-improving-ai-workers/the-worker-platform/lab/).
- [29.4 The binding constraint](https://agentfactory.panaversity.org/building-ai-workers/model-selection-and-cost/the-binding-constraint/), [29.7 Caching](https://agentfactory.panaversity.org/building-ai-workers/model-selection-and-cost/caching-by-how-often-content-changes/) and [26.6 Memory per person and company](https://agentfactory.panaversity.org/building-ai-workers/context-engineering/memory-outside-the-window/).

**Official docs:**

- [Cloudflare AI Gateway](https://developers.cloudflare.com/ai-gateway/). One gateway in front of every model provider, with logs, limits and caching.

## Why this step matters

Without a platform, each new worker or customer is a copy of code with its own rules, and each copy drifts. With one, a new worker is a definition, a new model is a registry entry, and a rule written once is enforced everywhere. This is also where your margin is made: the router sends each piece of work to the cheapest model that does it well, inside the rules.

## Why this technology for a startup: a control plane and a model router

- **What it is.** A control plane is the registry and lifecycle of your workers and their assignments. A model router picks a model for each request by what the work is and what data it carries, through AI Gateway, which logs, limits and caches calls to any provider.
- **Why a founder uses it.** You will run more workers, for more companies, on more models, and each must stay inside its rules and its budget.
- **What it solves.** Copies that drift, model bills nobody can explain, and sensitive data sent to a model whose terms don't allow it.
- **Alternatives.** Hard-coding one model per worker (simple, costly, and stuck when prices change), or a hosted agent platform (less to build, less control over routing and data).

## What you will learn

- Register workers as versioned definitions, and create, suspend, resume and retire them
- Route assignments to the right worker, and charge usage to each
- Keep a model registry with prices, limits and allowed data classes
- Route by activity and data class, with fallbacks that respect the rules
- Check a role contract in code on every tool call and Workflow start
- Plan context per assignment, and report on routing and cost

## What you will build

In `venture/product/`:

- **Control plane**: a `workers` registry with versioned definitions (instructions, tools, role contract, model policy); create, suspend, resume and retire; an assignment router; usage charged per worker and per company.
- **Model router**: a model registry (provider, model, prices, limits, allowed data classes such as `public`, `customer-financial`, `personal`), routes by activity and data class, all calls through your AI Gateway, and fallbacks that never send data to a model not allowed for its class.
- **Governance**: role contracts per worker in code (which tools, which processes, which data classes), checked on every tool call and every Workflow start, with a test per contract.
- **Context planner**: what each assignment loads (instructions, the company's memory, the case), within a token budget, with one correlation ID per assignment.
- **Routing report**: per week, calls and cost by worker, model, activity and data class, and every fallback taken.

## Key concepts

- **Control plane**: The registry, lifecycle and routing of workers and assignments.
- **Worker definition**: A versioned description of a worker: instructions, tools, role contract and model policy.
- **Model router**: Code that picks a model per request by activity and data class.
- **Data class**: A label on data that decides which models may see it.
- **Role contract**: What a worker may do, checked in code, never left to the model.

## Outline

1. Three jobs above the worker
2. A registry of workers
3. Routing assignments
4. Models by activity and data class
5. Role contracts in code
6. Context on a budget
7. The routing report

## Prerequisites

- [Step 28](../step-28-pay-down-the-debt/)

## Build it with Claude Code or Codex

> 🧭 **Work with the [Panaversity AI Method](../docs/panaversity-ai-method.md).** Write the role contracts and data classes yourself: they are policy, not code.

> 🦄 **One human and AI: the three roles Claude Code or Codex plays in this step.** As your **co-founder**, it asks which rule a worker must never break. As your **developer**, it builds the platform tests first. As your **domain expert**, it turns the expert's review contract into rules the platform can enforce. Its domain knowledge is a draft, not evidence: a qualified professional checks anything a customer relies on.

**1. Start a new session for this step.** Open your local `learn-ai-native-startup` folder in Claude Code (the **Code** tab of Claude Desktop) or in Codex (the Codex app), start a new session for step 29, and write your "Done when" sentence at the top of `step-29-the-worker-platform/NOTES.md`.

```text
You are my co-founder for this step. Read AGENTS.md, step-29-the-worker-platform/README.md, venture/CLAUDE.md, venture/product/CLAUDE.md and my NOTES.md from the previous step. Tell me in a few lines what this step asks of me and of you, what you need from me first, and which commands you will need my permission to run. Don't change any files yet.
```

**2. Write the policy.** In `venture/product/docs/platform-policy.md`, write yourself: each worker's job, tools and allowed data classes; your data classes; and which models each class may go to, from each provider's data terms.

**3. Tests first.**

```text
Read Chapter 35 and Lab 35, and my platform-policy.md. Write failing tests: a suspended worker takes no assignments; an assignment for company A never runs on a worker instance or memory of company B; a request carrying customer-financial data never goes to a model not allowed for it, even on fallback; a worker calling a tool outside its role contract is refused in code; every assignment has one correlation ID and charges its usage to one worker and one company. Show me them failing.
```

**4. Build the platform.**

```text
Build the control plane, the model router and governance in venture/product/ in the order Chapter 35 builds them, running the tests after each: a workers registry with versioned definitions and lifecycle; an assignment router; a model registry with prices, limits and allowed data classes; routing by activity and data class through my AI Gateway, with fallbacks inside the policy; role contracts from platform-policy.md checked on every tool call and Workflow start; and a context planner with a token budget per assignment. Keep my existing workers working; migrate them to definitions one at a time.
```

**5. Route and report.**

```text
Add the weekly routing report: calls and cost by worker, model, activity and data class, and every fallback with its reason. Run a week of made-up work on staging and show me the report. Then propose one routing change that would cut cost without lowering quality, with the eval result that supports it. I'll decide.
```

**6. Talk it through with your co-founder.** Say what the platform lets you promise. Claude Code or Codex is your co-founder: it asks, challenges and proposes, and you decide.

```text
Explain what the control plane lets us promise a customer: which model sees which data, what a worker may do alone, and who is told when it can't. Ask me to say it back in a customer's words, and correct me. Ask one question at a time, say plainly when you disagree, and don't change any files unless I ask you to. Record any decision we make in venture/docs/decision-log.md.
```

**7. Improve, check and commit.** Paste the [end-of-step prompt](../docs/panaversity-ai-method.md#a-prompt-for-the-end-of-each-step) and let Claude improve the work in rounds. Then, in GitHub Desktop, read the whole diff (no secrets, no personal details, no customer data), commit it as `step-29: <what you did>`, tag it `step-29-done` in **History**, and click **Push origin**.

## Testing targets

- The platform tests pass, including the data-class fallback test
- A week's routing report on staging

## Submission checklist

Submit through your **fork**, following [SUBMITTING.md](../SUBMITTING.md). ⛔ Do not open a pull request to the academy repo.

- [ ] Your fork is synced with the academy repo
- [ ] This step's work is committed in `venture/`, with your notes in `step-29-the-worker-platform/NOTES.md`
- [ ] No secrets, no real person's personal details and no customer data are committed
- [ ] Workers are versioned definitions in a registry with a lifecycle, and assignments are routed and charged
- [ ] A model registry with prices, limits and data classes; all calls through AI Gateway
- [ ] Role contracts are checked in code on every tool call and Workflow start, with a test per contract
- [ ] `NOTES.md` has the routing report and the routing change you made or refused
- [ ] Tenant isolation: no assignment, context or fallback crosses companies, and the data-class test proves data never reaches a model its class forbids
- [ ] `NOTES.md` starts with your "Done when" sentence, and records what you did, your Gilsdorf grades with their evidence, and what you would do differently
- [ ] Tagged `step-29-done` and pushed

## References

- [Chapter 35](https://agentfactory.panaversity.org/affordable-self-improving-ai-workers/the-worker-platform/overview/)
- [Lab 35](https://agentfactory.panaversity.org/affordable-self-improving-ai-workers/the-worker-platform/lab/)
- [Cloudflare AI Gateway](https://developers.cloudflare.com/ai-gateway/)

---

← [Step 28: Pay Down the Debt](../step-28-pay-down-the-debt/) · [Roadmap](../README.md#roadmap) · [Step 30: Tenant Walls and Deletion](../step-30-tenant-walls-and-deletion/) →
