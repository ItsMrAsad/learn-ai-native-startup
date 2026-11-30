# Step 1: Your Founder Workspace

Every later step happens in the workspace you set up here: your fork of this repo on your computer, a Claude project that can read and edit it, Claude Code to build with, and GitHub Desktop to review and commit what Claude did. You also start your company's own folder, `venture/`, with the instructions Claude reads in every session and a log of your decisions. And you practise the way you will work throughout the academy, the Panaversity AI Method, on something small: a one-page founder bio.

> 🚀 **For your venture:** a startup built with AI moves fast, so it needs a record of every change and a person who approves each one. From today, nothing reaches your company's files unless you have read it.

**Time:** about 3 hours.

## Learn first

- [How the Panaversity team works](https://agentfactory.panaversity.org/claude-and-chatgpt-2/new-way-of-working/how-the-panaversity-team-works/). The method you use in every step: define the problem, set up the environment, write a four-part brief, improve in graded rounds, then check and commit yourself.
- [12.2 The workspace](https://agentfactory.panaversity.org/building-ai-workers/agentic-coding/the-workspace/). Where Claude Code works, and what it can see.
- [12.3 Permissions, and plan before you act](https://agentfactory.panaversity.org/building-ai-workers/agentic-coding/permissions-and-plan/). Why Claude asks before it acts, and how to set what it may do alone.
- [12.4 Rules the agent reads](https://agentfactory.panaversity.org/building-ai-workers/agentic-coding/rules-the-agent-reads/). What a `CLAUDE.md` file is, and why it is the most important file in your company.
- [15.1 Git through the agent](https://agentfactory.panaversity.org/building-ai-workers/code-review/git-through-the-agent/). Commits, diffs and branches, from zero.

**Official docs:**

- [Claude Code overview](https://code.claude.com/docs/en/overview). What Claude Code is, and how to install it.
- [GitHub Desktop documentation](https://docs.github.com/en/desktop). Cloning, committing, tagging and pushing without the command line.

## Why this step matters

Claude can write a hundred files in an afternoon. That is the opportunity and the danger. A founder who can't see what changed, or who lets an assistant push to the company's code on its own, soon has a product nobody understands. Your workspace makes every change visible, keeps every version, and leaves the final word with you.

## Why this technology for a startup: Git, a Claude project and Claude Code

- **What it is.** Git keeps every version of your files. GitHub holds the shared copy. A Claude project gives Claude your files, standing instructions and one thread per piece of work. Claude Code is Claude working on your code and documents: reading, editing and running commands.
- **Why a founder uses it.** Your company's documents (decisions, interview notes, gate memos) and its code live in one repo, so a co-founder, an investor or a grader can see what you knew and when.
- **What it solves.** Lost work, unseen changes, and the "who changed this?" question.
- **Alternatives.** Shared folders and documents (no line-by-line history, no tests), or letting an AI commit and push directly (fast, until it breaks something nobody reviewed).

## What you will learn

- Fork and clone a repo, read a diff, commit, tag and push in GitHub Desktop
- Set up a Claude project with your local folder and your fork, and work in threads
- Give Claude least access: what it may run alone, what it asks for, and what it never does
- Write a four-part brief and improve a document in Dr. Gilsdorf rounds
- Work as a founding pair on one fork, with branches and reviews

## What you will build

Your workspace, and the skeleton of your company:

```
venture/
├── CLAUDE.md            # what Claude must know about your company, read in every session
├── docs/
│   └── decision-log.md  # one line per decision: date, decision, why, evidence
├── evidence/            # anonymized evidence, from step 11 on
└── founder-bio.md       # one page on you (and your partner), improved in graded rounds
```

`venture/CLAUDE.md` starts short: the company's working name, what it does in two sentences, the rules every session follows (never commit or push; never write a real person's personal details or a customer's data in a file; keys never go in files), and where things live. It grows all bootcamp.

## Key concepts

- **Fork**: Your own copy of this repo on GitHub, where all your work goes.
- **Diff**: Exactly what changed, line by line, shown before you commit.
- **Commit**: A saved version, made by you after reading the diff.
- **Least access**: Claude gets only the permissions the step needs; anything irreversible waits for you.
- **`CLAUDE.md`**: Standing instructions Claude reads at the start of every session in that folder.
- **Four-part brief**: Outcome, context, format and constraints, in one message.
- **Dr. Gilsdorf round**: Claude grades the work out of 10 with evidence, improves it, and grades again, toward 9.5.

## Outline

1. Install GitHub Desktop and Claude Code
2. Fork, clone and open the folder in a Claude project
3. Least access: what Claude may do alone
4. Your company's folder and its `CLAUDE.md`
5. A four-part brief and three graded rounds
6. Review, commit, tag, push
7. Working as a pair

## Prerequisites

- [Step 00](../step-00-readiness-check/), with the four founder checks done
- The [main README](../README.md)

## Build it with Claude Code

> 🧭 **Work with the [Panaversity AI Method](../docs/panaversity-ai-method.md).** This step sets up its step 2, the environment, and practises the other four on a one-page bio.

**1. Install the tools.** Install [GitHub Desktop](https://desktop.github.com/download/) and sign in to GitHub. Install the Claude desktop app and Claude Code, following the [Claude Code overview](https://code.claude.com/docs/en/overview). If you did Step 00's instructions 1 and 2, your fork is already cloned and in a Claude project; otherwise do them now.

**2. Start a new thread for this step, and set least access.** In your academy's Claude project, start a new thread for step 1.

```text
Read AGENTS.md and step-01-your-founder-workspace/README.md. Explain, in plain words for someone who has never used Git, what a fork, a clone, a diff, a commit and a push are, using this repo as the example. Then show me which permissions you have in this thread, and help me set them so you can read files, edit files and run tests without asking, but must ask me before deleting anything, installing anything, or deploying, and can never run git commit or git push. Don't change any files yet.
```

**3. Start your company's folder.**

```text
Create the venture/ skeleton described in this step's README: venture/CLAUDE.md, venture/docs/decision-log.md and an empty venture/evidence/ folder with a .gitkeep. Ask me for the company's working name and its two-sentence description first (if I'm on the default venture, use "Ledger Desk (working name)": bookkeeping and monthly close for small businesses and retailers). In CLAUDE.md, write the rules every session follows: never commit or push; never write a real person's name, contact details or a customer's data in any file; keys never go in files; notes for each step go in that step's NOTES.md. Keep it under 40 lines. Add the first line to the decision log: today's date, the venture I chose and why.
```

**4. Write a brief, then improve in rounds.** Write the brief for your founder bio yourself first, with all four parts, then paste it with this:

```text
Here is my four-part brief for a one-page founder bio in venture/founder-bio.md: [paste your brief]. Before writing, tell me which part of my brief is weakest and what you would otherwise have to guess. Then write the bio from what I tell you. Grade it out of 10 in three areas (clear, specific, honest about what I haven't done yet), with evidence for each grade, and improve it for at most three rounds toward 9.5. Never invent an achievement.
```

**5. Review and commit yourself.** In GitHub Desktop, read every line of the diff. Discard any change you don't want (right-click it, **Discard changes**). Commit it as `step-01: founder workspace`. If you work as a founding pair, read [Working as a pair](#working-as-a-pair) below first.

**6. Improve, check and tag.** Paste the [end-of-step prompt](../docs/panaversity-ai-method.md#a-prompt-for-the-end-of-each-step), fix what it finds, commit again, then tag the last commit `step-01-done` in **History** (right-click, **Create Tag…**) and click **Push origin**.

### Working as a pair

A founding pair shares one fork, owned by one partner, who adds the other as a collaborator on GitHub. Each partner works on a branch (**Current Branch → New Branch**, named for the work, such as `pair/interview-guide`), pushes it, and opens a pull request **inside the fork** on github.com. The fork's owner reads the diff and merges it. Nobody opens a pull request to the academy repo.

## Testing targets

- A change Claude made, read in GitHub Desktop and committed by you
- Claude can't commit or push in this thread

## Submission checklist

Submit through your **fork**, following [SUBMITTING.md](../SUBMITTING.md). ⛔ Do not open a pull request to the academy repo.

- [ ] Your fork is synced with the academy repo
- [ ] This step's work is committed in `venture/`, with your notes in `step-01-your-founder-workspace/NOTES.md`
- [ ] No secrets, no real person's personal details and no customer data are committed
- [ ] `venture/CLAUDE.md` has the company's working name, two sentences on what it does, and the rules every session follows
- [ ] `venture/docs/decision-log.md` has its first dated decision
- [ ] `venture/founder-bio.md` went through at least one Dr. Gilsdorf round, and `NOTES.md` records the grades and what changed
- [ ] Claude has no permission to commit or push, and `NOTES.md` lists what it may run without asking
- [ ] `NOTES.md` starts with your "Done when" sentence, and records what you did, your Gilsdorf grades with their evidence, and what you would do differently
- [ ] Tagged `step-01-done` and pushed

## References

- [How the Panaversity team works](https://agentfactory.panaversity.org/claude-and-chatgpt-2/new-way-of-working/how-the-panaversity-team-works/)
- [Claude Code overview](https://code.claude.com/docs/en/overview)
- [GitHub Desktop documentation](https://docs.github.com/en/desktop)

---

← [Step 00: Are You Ready? Readiness Check](../step-00-readiness-check/) · [Roadmap](../README.md#roadmap) · [Step 2: How AI Workers Work](../step-02-how-ai-workers-work/) →
