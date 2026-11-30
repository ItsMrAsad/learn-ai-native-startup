# The Universal AI Application: What It Is and How It Is Built

This academy's main focus is building a **Universal AI Application**. This guide explains what that means, why it matters now, what you keep, how the architecture fits together, and which steps build each part. Read it before step 16, and come back to it whenever a step asks you to change the core or add a channel.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/diagram-universal-ai-app-concept-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="../assets/diagram-universal-ai-app-concept-light.png">
  <img src="../assets/diagram-universal-ai-app-concept-light.png" alt="Three ways to build an AI product compared. A classic SaaS app makes customers come to its own site, so it misses the AI apps where they now work. A host-only add-on, such as a custom assistant or a set of instructions inside one AI app, reaches customers there but owns little of the logic, data or customer relationship, and depends on one platform's rules. A Universal AI Application works inside Claude, ChatGPT and other AI apps and on its own, while the founder keeps the business logic, knowledge, infrastructure and customer relationships." width="100%">
</picture>

## In one sentence

A **Universal AI Application** is a product whose capabilities work wherever its customers work with AI, inside AI apps such as Claude and ChatGPT and on its own, while its founder keeps ownership of the business logic, the knowledge, the infrastructure and the customer relationships.

Two words carry the idea:

- **Universal** means *reach*. The product is not tied to one screen or one AI app. A customer can use it from Claude in the morning, from ChatGPT in the afternoon, and get its results by email overnight, and it is the same product, the same account and the same records each time.
- **Application** means *ownership*. It is a real product with its own server, database, sign-in, rules and billing, not a prompt or a custom assistant that lives inside someone else's app.

## Why this matters now

For twenty years, software meant a website or an app that customers had to visit. Now many people do their work by talking to an AI app, and those AI apps can call outside products through open standards. The **Model Context Protocol (MCP)** lets an AI app use a product's tools and data, and **MCP Apps** let that product show its own interactive screens inside the chat. The same server works in every AI app that supports these standards, including Claude and ChatGPT.

That opens two easy paths, and both are traps:

- **Stay a classic SaaS app.** Your customers keep working in their AI apps and visit your site less and less. You own everything, but you are not where the work happens.
- **Become a host-only add-on.** You build a custom assistant or a clever prompt inside one AI app. You are where customers work, but you own almost nothing: the prompt can be copied, the data and the customer relationship belong to the host, and one platform change can end the business.

A Universal AI Application takes the third path: be where your customers work, and own what makes the business valuable. The AI apps become **doors to your product, not landlords of it**.

## What you keep, and what the host keeps

| You own | The host AI app owns |
| --- | --- |
| **Business logic**: your tools, rules, approvals and workflows, on your server | The chat window and the conversation |
| **Knowledge**: your expert's skills, your search index, what your worker has learned | The model the customer chose to talk to |
| **Infrastructure**: your code, database, queues and model accounts, on accounts you control | Its directory and its review rules |
| **Customer relationships**: sign-in, accounts, companies, roles, billing, support and the record of the work | The customer's subscription to the AI app itself |

If a step ever moves something from the left column to the right, for example by keeping customer records only inside a chat, or by putting a rule only in a prompt, stop and move it back into your core.

## The five tests

Your product is a Universal AI Application when it passes all five. Step 50 asks you to show each one on Demo Day.

1. **Works where customers work.** A customer can do the core job from Claude and from ChatGPT, through your MCP connector and apps (steps 21 to 23, 33 and 37).
2. **Works on its own.** The standalone AI Worker does the job with no AI app open, and people approve its work through signed links, email or your site (steps 18 to 20).
3. **One core.** Both faces call the same tool layer, the same rules and the same database. A fix in one place reaches both (steps 17, 18 and 21).
4. **You own it.** The logic, the knowledge, the data and the customers live on accounts you control, and you can move model providers or add an AI app without a rewrite (steps 16, 29 and 39).
5. **Safe for every company, in every channel.** Every call, from every door, passes through the same sign-in, roles, tenant walls and checks, and a cross-tenant leak fails the step (steps 20, 24, 30 and 33).

## The architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/diagram-universal-ai-app-architecture-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="../assets/diagram-universal-ai-app-architecture-light.png">
  <img src="../assets/diagram-universal-ai-app-architecture-light.png" alt="The architecture of a Universal AI Application in five layers. At the top are the channels: Claude, ChatGPT, other MCP apps and plugins, which the host AI apps own, and your own channels: signed approval links, email, your site and API, and schedules. Below the ownership line everything is yours. Layer 1, the two faces: the MCP server with tools, resources, MCP App screens, long work and skills over MCP (steps 21 to 23 and 37 to 39), and the standalone AI Worker on Pi Durable with Workflows, Queues and schedules (steps 18, 19 and 29). Layer 2, the product core: one tool layer, skills, the role contract and approvals, search by meaning, the screens, the paid check and the model router. Layer 3, trust: Better Auth sign-in and roles, the tenant module, row-level security, the audit log, the security review and evals. Layer 4, data and infrastructure: Neon Postgres with pgvector, Durable Objects, Workflows and Queues, Cloudflare Workers, AI Gateway to any model, and Stripe." width="100%">
</picture>

Read the diagram from the top down. Everything below the dashed **ownership line** is yours, runs in one codebase (`venture/product/`) and deploys as one Cloudflare Worker.

### Channels: where your customers work

The top row is not code you write. It is where your customers already are.

- **AI apps** (Claude, ChatGPT, any other app that speaks MCP, and Claude apps that install plugins). The host owns the chat and the model. Your product arrives as a connector, with screens.
- **Your own channels**: signed approval links, email, your own site and API, and schedules that start work with nobody watching.

A new AI app that adopts MCP is a new door to the same product. You add a listing, not a rewrite.

### Layer 1: the two faces

The faces are thin. Their job is to turn a channel's way of talking into calls to the core.

- **Face 2, the MCP server.** A stateless server at `/mcp` that exposes your tools and resources (step 21), shows MCP App screens such as the review screen (step 22) and generative dashboards (step 37), follows long work through Tasks, Events and confirmations (step 23), and carries your skills and plugin to customers' AI apps (steps 38 and 39).
- **Face 1, the standalone AI Worker.** A Pi Durable harness, one Durable Object per conversation (step 18), that hands business processes to Cloudflare Workflows (step 19), wakes on queues and schedules (steps 19 and 29), and learns and improves under your control (steps 42 and 43).

The two faces side by side, both calling the same core:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/diagram-two-faces-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="../assets/diagram-two-faces-light.png">
  <img src="../assets/diagram-two-faces-light.png" alt="Customers reach one product from Claude, ChatGPT and other AI apps through MCP connectors and apps (face 2), or through the standalone AI Worker's links, email and your own site (face 1). Both faces call one shared core the founder owns: one tool layer, sign-in and tenant module, role contract, Neon with row-level security, Workflows and Queues, Durable Objects, skills, search by meaning, evals and the paid check." width="100%">
</picture>

### Layer 2: the product core

This is your business: logic and knowledge, written once and used by both faces.

- **One tool layer** (steps 18 and 21). Each tool is defined once in `venture/product/src/tools/`, with its name, description, schema, annotations, the role it needs and the code behind it. The worker calls it directly; the MCP server lists the same definitions.
- **Skills** (steps 4 and 38). Your domain expert's know-how as Agent Skills. The worker follows them on your server, and Skills over MCP bring the same skills to customers' own AI apps.
- **The role contract and approvals** (steps 17 and 20). Who may do what, and which actions need a person to approve them, in every channel.
- **Search by meaning** (step 31), which cites its source or says it does not know.
- **Screens and a parts library** (steps 22 and 37). One React screen serves the MCP App and the page behind a signed approval link.
- **The paid check** (step 36). Every call checks the company's plan on your server, so a free door never gives away paid work.
- **The model router** (step 29). Picks the cheapest model that does each job well, through AI Gateway, so you are never tied to one model provider.

### Layer 3: trust

Every call, from every door, passes through here before it touches data.

- **Sign-in, companies and roles** with Better Auth (step 20). The customer's company always comes from the verified sign-in, never from what a tool is asked.
- **The tenant module and row-level security** (steps 20 and 30). Every row carries its company, and the database itself refuses to show one company's rows to another.
- **The audit log** (step 32), the **security review** (step 24) and **evals in CI** (step 33), which test both faces in Claude and ChatGPT on every release.

### Layer 4: data and infrastructure

On accounts you control: Neon Postgres with pgvector for records, memory and search; Durable Objects for state that must be consistent; Workflows and Queues for long and background work; Cloudflare Workers to run it all; AI Gateway to reach any model; and Stripe for payment. The academy's choices are a **reference stack**, a recommended default. Graders grade what your product does, never which library you used (see [AGENTS.md](../AGENTS.md)).

## Follow one request through it

Here is Ledger Desk, the academy's running example, closing one shop's month:

1. **The channel.** The shop's accountant, working in ChatGPT, asks: "Close March for the corner shop."
2. **Face 2.** ChatGPT calls Ledger Desk's MCP server. The server's `start_close` tool is the same definition the worker uses.
3. **Trust.** The server verifies the sign-in, takes the company from the token, checks that this accountant's role may start a close, and checks the plan is paid.
4. **The core starts the work.** `start_close` starts a Workflow and returns a task at once, so the chat is never left waiting (step 23).
5. **Face 1 does the work.** Overnight the AI Worker categorizes transactions, matches them to the bank and chases the owner by email for one missing receipt. Every step reads and writes only this company's rows.
6. **A person approves.** In the morning the accountant opens Claude, not ChatGPT, and the same review screen shows the close, ready to approve. Before posting, the worker re-checks that the accountant still has the right to approve.
7. **One record.** The approval, the audit entry and the usage for billing are written once, in your database, whichever app the accountant used.

The accountant used two AI apps and an email. Ledger Desk was one product the whole time, and everything that made it valuable stayed with its founder.

## Which steps build it

| Part | Steps |
| --- | --- |
| Decide the foundation and the architecture, including both faces | 16, 17 |
| Face 1: the standalone AI Worker | 18, 19, 29, 42 to 45 |
| Trust: sign-in, roles, tenant walls | 20, 24, 30, 32 |
| Face 2: connector, apps and long work in the chat | 21, 22, 23 |
| Core capabilities: search, payment, skills | 31, 36, 38 |
| Proof that it works in every client, every release | 33 |
| Generative UI and distribution | 37, 39 |
| Show all five tests | 50 |

## Common mistakes

- **Building the logic twice.** If the worker and the MCP server each have their own version of a rule, they will drift. Put it in the tool layer once.
- **Trusting the channel.** A message from an AI app is still untrusted input. Check sign-in, role, company and plan on your server, every time.
- **Keeping the customer in the chat.** If the only record of the work is a conversation, you do not own it. Write it to your database.
- **Building for one AI app.** Use only the standard MCP and MCP Apps features, so the same server works in Claude, ChatGPT and the next AI app. Step 33 proves it each release.
- **Treating a directory as your business.** A listing is a door, and approval is the directory's decision. Your customers, contracts and payments stay with you (step 39).

## Honest limits

Universal AI Applications are an emerging pattern, not a settled industry. AI apps change what they support, and directories set their own rules. Support for some MCP extensions is still rolling out, so each step notes a fallback. Owning the core is exactly what lets you adapt when a door changes: you change a face, not the business.

---

[Back to the README](../README.md#what-is-a-universal-ai-application)
