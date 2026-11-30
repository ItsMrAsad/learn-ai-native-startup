# Step 8: The Founding Pair

An AI-native company needs two kinds of knowledge: someone who knows the work as a professional, and someone who can build AI Workers to do it. In this step you write down who owns what, how you decide and settle disagreements, and the time each of you gives. Then you capture the expert's judgment: twenty rules of the work as the expert applies them, each with an example and a source, and a first review contract, the agreement on how a person checks the worker's output and what they sign.

> 🚀 **For your venture:** a bookkeeping firm is only as good as the accountant who signs its months. For Ledger Desk, the expert owns the rules (what counts as a business expense, when a month is closed) and signs the review contract; the builder owns the stack, the specs and the tests.

**Time:** about 4 hours, plus two sessions with your partner or expert.

## Learn first

- [*The Founder's Playbook*](https://claude.com/resources/guides/the-founders-playbook-building-an-ai-native-startup), on founders without a technical background who bring deep knowledge of a field. Why domain expertise is now a founder's edge.
- [35.5 The role contract in code](https://agentfactory.panaversity.org/affordable-self-improving-ai-workers/the-worker-platform/the-role-contract-in-code/). A preview: the review contract you write today becomes the rules your platform enforces in step 27.
- [16.3 Writing a skill with the expert](https://agentfactory.panaversity.org/building-ai-workers/skills-and-plugins/writing-a-skill-with-the-expert/). How to get an expert's judgment onto the page, as you did in step 4.

## Why this step matters

Most early companies that fail between friends fail over things nobody wrote down: who decides, who does what, what happens when one person gives less time. And an AI-native company has a second risk: if the expert's judgment stays in their head, the worker can't follow it and nobody can check it. Writing both down now costs an afternoon.

## The trap to avoid

Letting Claude write the expert's rules. A model can produce twenty plausible rules for any profession in a minute, and they will sound right. They are not your expert's rules, and your product's quality rests on the difference. Here the expert writes or approves every rule.

## What you will learn

- Split ownership between the expert and the builder
- Agree how decisions are made and disputes settled
- Capture an expert's judgment as rules with examples and sources
- Write a review contract: what is checked, by whom, and what they sign
- Work as a solo founder with a committed expert instead of a partner

## What you will build

`venture/docs/founders.md`:

- **Who owns what.** The expert owns the problem, the judgment, the review contract and the customer relationships. The builder owns the stack, the specs and the tests. Both own the evidence and the decisions.
- **How you decide.** Who decides what alone, what needs both, and how a disagreement is settled.
- **Time and commitment.** The hours each gives, and what happens if that changes. (Equity and legal agreements are for a lawyer; note that you will need one.)

`venture/docs/expert-rules.md`: twenty rules of the work, in the expert's words, each with a real (anonymized) example and a source (a standard, a law, a professional body's guidance, or the expert's experience, said so).

`venture/docs/review-contract.md`, version 1: what a reviewer checks in the worker's output, which checks must pass, what they sign, and what happens when they reject it. The expert signs it (a solo founder's committed expert signs it).

## Key concepts

- **Founding pair**: A domain expert and an AI builder, who own different halves of the company.
- **Committed expert**: For a solo founder, a professional who agrees to write the rules and sign the review contract.
- **Expert rule**: One decision the expert makes, with an example and a source.
- **Review contract**: The agreed checks a person applies to the worker's output before it goes to a customer.

## Outline

1. Two kinds of knowledge
2. Who owns what
3. Deciding and disagreeing
4. Twenty rules from the expert
5. The first review contract
6. Solo, with a committed expert

## Prerequisites

- [Step 7](../step-07-choose-your-vertical/)
- Two sessions booked with your partner or expert

## Build it with Claude Code

> 🧭 **Work with the [Panaversity AI Method](../docs/panaversity-ai-method.md).** Claude asks and drafts; the founders decide.

**1. Start a new thread for this step.** In your academy's Claude project, start a new thread for step 8, and write your "Done when" sentence at the top of `step-08-the-founding-pair/NOTES.md`.

```text
Read AGENTS.md, step-08-the-founding-pair/README.md, venture/CLAUDE.md and my NOTES.md from the previous step. Tell me in a few lines what this step asks of me and of you, what you need from me first, and which commands you will need my permission to run. Don't change any files yet.
```

**2. Draft who owns what.**

```text
Help us draft venture/docs/founders.md with the three sections in this step's README. Ask us one question at a time: what each of us does best, the hours each gives, which decisions each makes alone, and how we settle a disagreement. Where we disagree, write both views and don't pick. Add a line that equity and any agreement between us need a lawyer, and don't draft legal terms.
```

**3. Capture the expert's rules.** In a session with the expert, go through the work one case at a time. For each decision they make, ask: what do you do, why, can you show me an example, and where does the rule come from? Take rough notes yourself.

```text
Here are rough notes from a session with our expert: [paste]. Draft venture/docs/expert-rules.md with each rule in the expert's words, an anonymized example and its source. Mark any rule that is only implied by the notes, and any example that could identify a real person or company. Don't add rules that aren't in the notes. List the questions the expert should answer to reach twenty.
```

Take the draft back to the expert. They correct, add and approve each rule.

**4. Write the review contract.**

```text
From expert-rules.md, draft venture/docs/review-contract.md, version 1: what a reviewer checks in each piece of the worker's output, which checks are pass-or-fail and which are judgment, what the reviewer signs, and what happens when they reject the work. Keep it to one page. The expert will edit and sign it.
```

**5. Improve, check and commit.** Paste the [end-of-step prompt](../docs/panaversity-ai-method.md#a-prompt-for-the-end-of-each-step) and let Claude improve the work in rounds. Then, in GitHub Desktop, read the whole diff (no secrets, no personal details, no customer data), commit it as `step-08: <what you did>`, tag it `step-08-done` in **History**, and click **Push origin**.

## Testing targets

- Twenty rules, each with an example and a source, approved by the expert
- A review contract the expert has signed (a signature line with a date and role, no personal details)

## Submission checklist

Submit through your **fork**, following [SUBMITTING.md](../SUBMITTING.md). ⛔ Do not open a pull request to the academy repo.

- [ ] Your fork is synced with the academy repo
- [ ] This step's work is committed in `venture/`, with your notes in `step-08-the-founding-pair/NOTES.md`
- [ ] No secrets, no real person's personal details and no customer data are committed
- [ ] `founders.md` says who owns what, how you decide, how you settle disagreements and the time each gives
- [ ] `expert-rules.md` has twenty rules, each with an anonymized example and a source
- [ ] The expert, not Claude, wrote or approved every rule, and `NOTES.md` says how
- [ ] `review-contract.md` is signed by the expert (a solo learner's committed expert signs it)
- [ ] `NOTES.md` starts with your "Done when" sentence, and records what you did, your Gilsdorf grades with their evidence, and what you would do differently
- [ ] Tagged `step-08-done` and pushed

## References

- [*The Founder's Playbook*](https://claude.com/resources/guides/the-founders-playbook-building-an-ai-native-startup)
- [35.5 The role contract in code](https://agentfactory.panaversity.org/affordable-self-improving-ai-workers/the-worker-platform/the-role-contract-in-code/)

---

← [Step 7: Choose Your Vertical](../step-07-choose-your-vertical/) · [Roadmap](../README.md#roadmap) · [Step 9: A Problem You Can Test](../step-09-a-problem-you-can-test/) →
