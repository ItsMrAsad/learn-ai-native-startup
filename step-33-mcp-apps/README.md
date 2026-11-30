# Step 33: MCP Apps, Your Product's Screens in the Chat

Some work is easier to do on a screen than in words: reviewing a list of exceptions, approving a month, seeing where a job stands. MCP Apps let your connector show its own interactive screens inside Claude and ChatGPT, rendered by the AI app from your server, through one standard API. In this step you build two: a review screen where a customer approves or corrects the worker's work, and a status screen. Every screen has a text answer behind it for apps that show none, every click is checked on the server as the signed-in person, data is never run as page code, the screen follows the host's theme, and payloads stay small.

> 🚀 **For your venture:** the owner asks Claude "What do you need from me for October?" and a screen appears in the chat with the month's six open questions, each with a suggested answer to accept or change. The accountant opens the close in ChatGPT and approves it on a screen that shows what changed. Neither left their AI app.

**Time:** about 12 hours.

## Learn first

- [Chapter 20. Interactive connectors](https://agentfactory.panaversity.org/building-ai-workers/mcp-apps/overview/), above all [20.3 How does a tool get a screen?](https://agentfactory.panaversity.org/building-ai-workers/mcp-apps/how-an-mcp-app-works/), [20.4 Who does a click act as?](https://agentfactory.panaversity.org/building-ai-workers/mcp-apps/who-a-click-acts-as/), [20.5 Does hiding a tool protect it?](https://agentfactory.panaversity.org/building-ai-workers/mcp-apps/hidden-is-not-protected/) and [20.9 A text answer behind every screen](https://agentfactory.panaversity.org/building-ai-workers/mcp-apps/a-text-answer-behind-every-screen/).
- [How it works on Claude and on OpenAI](https://agentfactory.panaversity.org/from-skills-to-income/how-it-works-on-claude-and-openai/). The same app in both.

**Official docs:**

- [MCP Apps overview](https://modelcontextprotocol.io/extensions/apps/overview). How a tool declares a screen, and how the host renders it.
- [MCP Apps SDK (`@modelcontextprotocol/ext-apps`)](https://github.com/modelcontextprotocol/ext-apps). The standard API you use, in Claude and ChatGPT alike.
- [MCP extensions client support](https://modelcontextprotocol.io/extensions/client-matrix). Which AI apps show screens today.

## Why this step matters

A screen in the chat turns your connector from something that answers into something people work in. That is where an AI-native product earns its place in a customer's day, and where its approval steps (the moments your business is paid for) become quick and safe. But a screen is also a new door: a click must be checked as carefully as any API call, and a hidden button is not a locked one.

## Why this technology for a startup: MCP Apps

- **What it is.** An MCP extension that lets a tool return an interactive screen (HTML, built here with React) that the AI app renders in a sandbox inside the conversation. The screen calls your server's tools through the host, as the signed-in person.
- **Why a founder uses it.** Your product's key moments (review, approve, check status) happen where your customers already are, without you building a full web app for each.
- **What it solves.** Long text exchanges for work that needs a glance and a click; customers leaving the chat to approve something.
- **Alternatives.** Text only (works everywhere, slow for reviews), or a link out to your own web app (more to build, breaks the flow).

**In the Agent Factory Stack.** Only the standard MCP Apps API, so the same screens work in Claude and ChatGPT. Never client-specific APIs.

## What you will learn

- How a tool gets a screen, and how the host renders it in a sandbox
- Build a review screen and a status screen with the MCP Apps SDK
- Put a text answer behind every screen
- Check every click on the server as the signed-in person
- Why hiding a tool from the model doesn't protect it
- Keep data out of page code, follow the host's theme and keep payloads small

## What you will build

In `venture/product/`:

- **A review screen** on a tool (for Ledger Desk, `review_open_questions` for the owner and `review_close` for the accountant): the items to review, each with the worker's suggestion and reason, accept and correct buttons, and a submit that calls a tool on your server.
- **A status screen** on a tool such as `get_close_status`: where the job stands, what is waiting and on whom.
- A text answer behind each screen with the same content, for apps that show no screens.
- Every action the screen triggers is a tool call checked on the server with the step 20 tenant module and role contract. Tools meant only for the screen are hidden from the model, and still checked.
- Customer data rendered as text, never as HTML or script; the host's theme followed; each payload kept under a size you set and test.
- Screenshots in your step folder: `claude.png` and `chatgpt.png` showing the review screen, and `text.png` showing the text answer.

## Key concepts

- **MCP App**: An interactive screen a tool returns, rendered by the AI app in a sandbox.
- **Sandbox**: The isolated frame the screen runs in; it can reach your server only through the host.
- **Text fallback**: The answer behind a screen, for apps and people that use text.
- **Hidden tool**: A tool meant only for a screen, not shown to the model; still checked on every call.
- **Payload budget**: The maximum size of the data a screen receives.

## Outline

1. How a tool gets a screen
2. The review screen
3. The status screen
4. A text answer behind every screen
5. Who does a click act as?
6. Hidden is not protected
7. Theming, safety and size
8. Claude and ChatGPT

## Prerequisites

- [Step 32](../step-32-get-paid/)

## Build it with Claude Code or Codex

> 🧭 **Work with the [Panaversity AI Method](../docs/panaversity-ai-method.md).** Design each screen on paper first: what the person needs to see and decide.

> 🦄 **One human and AI: the three roles Claude Code or Codex plays in this step.** As your **co-founder**, it asks which screen a customer would miss if it were gone. As your **developer**, it builds and tests the MCP App screens. As your **domain expert**, it checks that each screen shows what a professional needs to decide. Its domain knowledge is a draft, not evidence: a qualified professional checks anything a customer relies on.

**1. Start a new session for this step.** Open your local `learn-ai-native-startup` folder in Claude Code (the **Code** tab of Claude Desktop) or in Codex (the Codex app), start a new session for step 33, and write your "Done when" sentence at the top of `step-33-mcp-apps/NOTES.md`.

```text
You are my co-founder for this step. Read AGENTS.md, step-33-mcp-apps/README.md, venture/CLAUDE.md, venture/product/CLAUDE.md and my NOTES.md from the previous step. Tell me in a few lines what this step asks of me and of you, what you need from me first, and which commands you will need my permission to run. Don't change any files yet.
```

**2. Design the screens.** Sketch each screen in `venture/product/docs/screens.md` yourself: what the person sees, what they can do, which tool each action calls, and which role it needs.

**3. Tests first.**

```text
Read book lessons 20.3, 20.4, 20.5 and 20.9 and my docs/screens.md. Write failing tests: each screen's tool also returns a complete text answer; a click to accept or approve is a tool call checked on the server as the signed-in person; a hidden screen-only tool called directly by a viewer is refused; a customer record containing HTML or script is shown as text, never run; a screen's payload never exceeds my budget; a user of company A can't load company B's screen data. Show me them failing.
```

**4. Build the screens.**

```text
Read the MCP Apps overview and the @modelcontextprotocol/ext-apps README, and the build-mcp-app skill if it's available. Build the review and status screens from docs/screens.md as React screens bundled into self-contained ui:// resources on my existing tools, using only the standard MCP Apps API (no client-specific calls). Follow the host's theme, render customer data as text, and keep payloads within budget. Every action is a tool call to my server, checked with the tenant module and role contract. Run the tests after each screen.
```

**5. Try them in Claude and ChatGPT.** Deploy to staging, open your connector in Claude and in ChatGPT, and review a made-up company's work on the screen. Then turn off screens (or use an app without them) and do the same review by text. Save `claude.png`, `chatgpt.png` and `text.png`.

**6. Talk it through with your co-founder.** Question every screen. Claude Code or Codex is your co-founder: it asks, challenges and proposes, and you decide.

```text
Use our MCP App screens as a busy customer would, and tell me where you would hesitate. Then ask me which decision each screen helps the customer make, and challenge any screen that is there only because it looks good. Ask one question at a time, say plainly when you disagree, and don't change any files unless I ask you to. Record any decision we make in venture/docs/decision-log.md.
```

**7. Improve, check and commit.** Paste the [end-of-step prompt](../docs/panaversity-ai-method.md#a-prompt-for-the-end-of-each-step) and let Claude improve the work in rounds. Then, in GitHub Desktop, read the whole diff (no secrets, no personal details, no customer data), commit it as `step-33: <what you did>`, tag it `step-33-done` in **History**, and click **Push origin**.

## Testing targets

- The screen tests pass, including the hidden-tool and injection tests
- The same review done on a screen in Claude and ChatGPT, and by text alone

## Submission checklist

Submit through your **fork**, following [SUBMITTING.md](../SUBMITTING.md). ⛔ Do not open a pull request to the academy repo.

- [ ] Your fork is synced with the academy repo
- [ ] This step's work is committed in `venture/`, with your notes in `step-33-mcp-apps/NOTES.md`
- [ ] No secrets, no real person's personal details and no customer data are committed
- [ ] A review screen and a status screen built with the standard MCP Apps API, working in Claude and ChatGPT (`claude.png`, `chatgpt.png`)
- [ ] The same review works by text alone (`text.png`)
- [ ] Every click is a tool call checked on the server; a hidden tool called directly is still refused for a person without the role, with a test
- [ ] Customer data is never run as page code, and payloads stay within budget, with tests
- [ ] Tenant isolation: a user of one company can't load another company's screen data, with a test
- [ ] `NOTES.md` starts with your "Done when" sentence, and records what you did, your Gilsdorf grades with their evidence, and what you would do differently
- [ ] Tagged `step-33-done` and pushed

## References

- [Chapter 20. Interactive connectors](https://agentfactory.panaversity.org/building-ai-workers/mcp-apps/overview/)
- [MCP Apps overview](https://modelcontextprotocol.io/extensions/apps/overview)
- [MCP Apps SDK](https://github.com/modelcontextprotocol/ext-apps)

---

← [Step 32: Get Paid](../step-32-get-paid/) · [Roadmap](../README.md#roadmap) · [Step 34: Skills over MCP](../step-34-skills-over-mcp/) →
