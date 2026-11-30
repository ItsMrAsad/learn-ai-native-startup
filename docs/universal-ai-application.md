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
  <img src="../assets/diagram-universal-ai-app-architecture-light.png" alt="The architecture of a Universal AI Application in five layers. At the top are the channels: Claude, ChatGPT, other MCP apps and plugins, which the host AI apps own, and your own channels: signed approval links, email, your site and API, and schedules. Below the ownership line everything is yours. Layer 1, the two faces: the MCP server with tools, resources, MCP App screens, long work and skills over MCP (steps 21 to 23 and 37 to 39), and the standalone AI Worker on Pi Durable with Workflows, Queues and schedules (steps 18, 19 and 29). Layer 2, the product core: one tool layer, a system-of-record port with swappable adapters such as your own store, QuickBooks or Xero, skills, the role contract and approvals, search by meaning, the screens, the paid check and the model router. Layer 3, trust: Better Auth sign-in and roles, the tenant module, row-level security, the audit log, the security review and evals. Layer 4, data and infrastructure: Neon Postgres with pgvector, Durable Objects, Workflows and Queues, Cloudflare Workers, AI Gateway to any model, and Stripe, plus the customer's own systems, such as QuickBooks or Xero, reached through adapters in step 44." width="100%">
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
- **The system-of-record port** (steps 17, 18 and 44). The customer's own records (for Ledger Desk, the books) sit behind one interface with swappable adapters: your own Neon store, QuickBooks, Xero or any other system a customer already uses, chosen per company and held to one contract test suite. The tools never know which adapter they use, so you can sell to customers who will never move their records, and add a system without touching a tool. Your own records (companies, roles, approvals, audit, usage, memory) stay in Neon whatever the adapter, along with a small mirror of what search and evals need (embeddings and fixtures with a source ID and last-synced time); the vendor stays the truth and is read live before every write. Row-level security only guards the Neon adapter, so for an external one isolation rests on each company's own OAuth token, looked up from the verified company only, and the cross-tenant suite runs against every adapter.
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

On accounts you control: Neon Postgres with pgvector for records, memory and search; Durable Objects for state that must be consistent; Workflows and Queues for long and background work; Cloudflare Workers to run it all; AI Gateway to reach any model; and Stripe for payment. The academy's choices are a **reference stack**, a recommended default, set out in full in [the stack](#the-universal-ai-application-stack) below.

## The Universal AI Application stack

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/diagram-universal-ai-app-stack-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="../assets/diagram-universal-ai-app-stack-light.png">
  <img src="../assets/diagram-universal-ai-app-stack-light.png" alt="The Universal AI Application reference stack, layer by layer. Channels: Claude and ChatGPT through standard MCP and MCP Apps, signed links, email, a public API with webhooks, and Cron Triggers. Face 2: a stateless MCP server with createMcpHandler at /mcp, MCP Apps screens in React, Tasks, Events and elicitation, Skills over MCP and a plugin. Face 1: Pi Durable on Durable Objects, Cloudflare Workflows, Queues and Cron Triggers. Product core: TypeScript, one tool layer with input schemas, system-of-record adapters such as your own store, QuickBooks or Xero, Agent Skills, AI Gateway with a model router, open-weight models, pgvector with bge-m3 embeddings, and Stripe. Trust: Better Auth with the organization plugin and OAuth, the tenant module, forced row-level security in Neon, an audit log and OpenTelemetry traces. Evals: Vitest in the Workers runtime from recorded model answers, and Promptfoo for AI evals with code checks first and a judge second, red teaming and side-by-side models. Data and infrastructure: Neon Postgres, Durable Objects and Cloudflare Workers, plus the customer's own systems such as QuickBooks or Xero through adapters. Build and ship: Claude Code or Codex, GitHub Desktop, Wrangler and GitHub Actions." width="100%">
</picture>

This is the academy's **reference stack** for a Universal AI Application: one language (TypeScript), one codebase, one Cloudflare Worker, and open standards at every door. It is a recommended default, not a rule. You may swap any part for a reason you write down in `venture/docs/decision-log.md`, and graders grade what your product does, never which library you chose.

### Five rules behind the choices

1. **Open standards at every door.** Use only standard MCP and MCP Apps features, so the same server works in Claude, ChatGPT and the next AI app. Where a host has its own extras, keep a standard fallback.
2. **One language, one deploy.** Both faces, the core and the screens are TypeScript in one Worker, so a rule is written once and a fix reaches every channel.
3. **Records in Postgres, under row-level security.** Customer records, memory, search, usage and the audit log live in one database you control, where the database itself keeps companies apart.
4. **Every model through one gateway.** No part of the product depends on one model provider.
5. **Measured before it is trusted.** Vitest proves the code; Promptfoo measures the AI's behaviour. Checks by code come first and a model judge only where code can't decide, and the golden sets stay plain files you own.

### The stack, layer by layer

| Layer | Part | Reference choice | Why this choice | Alternatives | Steps |
| --- | --- | --- | --- | --- | --- |
| **Channels** | AI apps | Claude and ChatGPT, through standard MCP and MCP Apps | Where your customers already work; one server reaches both | Any other app that supports MCP | 21, 33, 39 |
| | Your own channels | Signed approval links, email, your site, [Cron Triggers](https://developers.cloudflare.com/workers/configuration/cron-triggers/) | Work reaches people who never open an AI app, and runs with nobody watching | Any email provider | 18 to 20 |
| | Public API | HTTP endpoints at `/api/v1/` on the same tool layer, API keys per company (hashed, scoped, revocable), an [OpenAPI](https://spec.openapis.org/oas/latest.html) description generated from the tools' schemas, signed webhooks | The door for customers' own software and for other agents; one more face on the same core, never a second copy of a rule | GraphQL; an MCP-only product with no API | 29, 44 |
| **Face 2: MCP server** | Server | A stateless remote MCP server built with Cloudflare's `createMcpHandler`, Streamable HTTP at `/mcp` | Stateless scales on Workers with no sessions to lose; same Worker as the core | The official MCP TypeScript SDK on another host; a Python SDK on a container platform | 21 |
| | Screens | [MCP Apps](https://modelcontextprotocol.io/extensions/apps/overview) (`@modelcontextprotocol/ext-apps`) with React, bundled into `ui://` resources | The standard way to show your own screens in Claude and ChatGPT; the same component serves your approval pages | Another framework that bundles to one HTML file | 22, 37 |
| | Long work | MCP Tasks and Events, elicitation with a sealed request state | The chat starts and follows work that takes hours, and asks before anything irreversible | A status tool and a two-call confirmation, the fallback every step keeps | 23 |
| | Distribution | Skills over MCP, a plugin, the Claude and ChatGPT directories | Your know-how and your product travel to where customers install things | Direct installation by URL | 38, 39 |
| **Face 1: AI Worker** | Harness | [Pi Durable](https://developers.cloudflare.com/agents/harnesses/pi/), one Durable Object per conversation | Open, cheap, survives crashes, waits for people for free | The OpenAI Agents SDK in Durable Objects; Claude Managed Agents (both compared in step 16) | 16, 18 |
| | Business processes | [Cloudflare Workflows](https://developers.cloudflare.com/workflows/), with [Queues](https://developers.cloudflare.com/queues/) and Cron Triggers | Ordered steps with retries and waits that survive restarts; at-least-once background work | Temporal or Inngest | 19, 29 |
| **Product core** | Language | TypeScript, strict mode | One language from screen to database, checked before it runs | None inside this academy | 16 |
| | Tools | One tool layer in `venture/product/src/tools/`, each tool with its input schema, annotations, role and code | Both faces call the same definitions, so they cannot drift | None: this is the pattern, whatever the library | 18, 21 |
| | Customer's records | A system-of-record port in `src/ports/` with adapters: `native-neon`, a `fake` for tests, and external systems such as [QuickBooks Online](https://developer.intuit.com/app/developer/qbo/docs/get-started) or [Xero](https://developer.xero.com/documentation/getting-started-guide/), one contract test suite for all | Customers keep their records where they are; the worker does the work in them; a new system is an adapter, not a rewrite | Building only on your own database; a unified accounting API service | 17, 18, 44 |
| | Know-how | [Agent Skills](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) | Your expert's know-how as files the worker follows and customers' AI apps can load | Rules in code, for what must never vary | 4, 38 |
| | Models | Any model through [Cloudflare AI Gateway](https://developers.cloudflare.com/ai-gateway/), with a router that picks the cheapest model that does each job well, open-weight models included (for example DeepSeek, Qwen or Kimi on [Workers AI](https://developers.cloudflare.com/workers-ai/models/)), chosen by cost per successful job on the same golden set | One place for cost, caching, logs and fallbacks; no lock-in to one provider; open-weight models can cut the cost of routine work many times over | Calling provider SDKs directly | 16, 29 |
| | Search | pgvector in Neon with `bge-m3` embeddings on Workers AI | Search under the same row-level security as the records; cites or abstains | A separate vector database, at the cost of a second tenant wall | 31 |
| | Payments | [Stripe](https://docs.stripe.com/), test mode while you build | Subscriptions, usage and invoices, checked on your server on every call | A merchant of record where Stripe does not serve you ([Founding across borders](founding-across-borders.md)) | 36 |
| **Trust** | Sign-in | [Better Auth](https://better-auth.com/docs) with the organization plugin, OAuth for MCP clients | Companies, roles and invitations in your own database; open source, with single sign-on when enterprises ask | A hosted identity provider | 20, 21 |
| | Tenancy | The tenant module and forced row-level security in Neon | The company always comes from the verified sign-in, and the database refuses other companies' rows | A database per company for an enterprise tier | 20, 30 |
| | Software tests | [Vitest](https://vitest.dev/) with [Cloudflare's Workers pool](https://developers.cloudflare.com/workers/testing/vitest-integration/), and recorded model answers | Tests run inside the Workers runtime, Durable Objects included, with no key and no cost | None inside this academy | 16, 18 on |
| | AI evals | [Promptfoo](https://www.promptfoo.dev/docs/intro/) (open source, MIT): golden sets, code assertions first, model-graded checks second, the MCP connector, side-by-side models, red teaming | One framework for worker quality, connector behaviour, model choice and attacks; independent of the runtime and of any one model provider | Inspect AI, Braintrust or LangSmith; or your own script, as book Chapter 24 starts | 6, 16, 24, 33, 37, 42, 43 |
| | Observability | Logs and traces tied by a correlation ID, with [OpenTelemetry](https://opentelemetry.io/docs/languages/js/) and Workers observability, plus an audit log | Every action can be traced from the request to the database row | Another tracing backend | 32, 34 |
| | Continuous integration | GitHub Actions | Runs the tests and the eval set on every change and blocks a deploy below the target | Any CI that runs Node | 33 |
| **Data and infrastructure** | Records | [Neon](https://neon.com/docs) serverless Postgres | One source of truth, branches for every change, row-level security | Another managed Postgres | 16, 20 |
| | Consistent state | Durable Objects | Drafts, conversations and limits that must never disagree, named from the verified company and person | None on this platform | 18, 22 |
| | Hosting | Cloudflare Workers | One deploy, global, starts in milliseconds, pay for use | A container platform, if you need a language Workers cannot run | 16 |
| **Build and ship** | Your team | Claude Code or Codex, GitHub Desktop, Wrangler | Your AI co-founder, developer and domain expert builds; you review and commit | None inside this academy | 1 to 6 |

### Evals: how you know it works

An AI Worker that is not measured is a demonstration, not a product. Evaluating one is different from evaluating a chatbot: you check what it **did**, not only what it said. Every Universal AI Application in this academy is evaluated on seven questions:

| Question | How it is checked | Tool | Steps |
| --- | --- | --- | --- |
| **Did it finish the job?** | The database state and records after the run, against the golden set's right answer | Promptfoo, code assertions | 6, 33, 42 |
| **Did it pick the right tool?** | Which tool or MCP connector it called, or that it called none | Promptfoo, trajectory assertions | 33, 37 |
| **With the right arguments?** | The arguments of each tool call | Promptfoo, trajectory assertions | 33 |
| **Did it take sensible steps?** | The order and number of steps, and the trace | Promptfoo with traces | 33, 34 |
| **Did it respect permissions and approvals?** | Nothing irreversible without a confirmation, nothing outside the person's role or company | Vitest for the rules, Promptfoo red team for attacks | 20, 24, 30, 33 |
| **What did it cost, and how long did it take?** | Tokens, cost per job and time per job, per model | Promptfoo, side by side | 6, 16, 25, 29 |
| **Does it work every time?** | The same cases run several times, and every week against production | Promptfoo in CI and on a schedule | 33, 42, 43 |

Two tools split the work. **Vitest** proves the code: the harness, Durable Object state, memory, tenant isolation and each tool's implementation, inside the Workers runtime, from recorded model answers. **Promptfoo** measures behaviour with a real model: tool choice, decision quality, task completion, attacks, and which model is cheapest for each job. **Deterministic checks first, a judge second**: check the database and the tool records rather than ask a model whether the worker did well, and use a judge, never the model that wrote the answer, only where code cannot decide. A release whose eval falls below the bar written in advance does not ship.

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
| The system-of-record port and its adapters (own store, then QuickBooks or Xero) | 17, 18, 44 |
| Proof that it works in every client, every release | 33 |
| Generative UI and distribution | 37, 39 |
| Show all five tests | 50 |

## Common mistakes

- **Building the logic twice.** If the worker and the MCP server each have their own version of a rule, they will drift. Put it in the tool layer once.
- **Tying the tools to one database.** If a tool queries your tables directly, the first customer on QuickBooks means rewriting it. Put the customer's records behind the system-of-record port from day one.
- **Trusting row-level security to guard an external system.** It only protects your own database. When a company's books live in QuickBooks, isolation is its own token, looked up from the verified company, with the cross-tenant suite run against that adapter.
- **Trusting the channel.** A message from an AI app is still untrusted input. Check sign-in, role, company and plan on your server, every time.
- **Keeping the customer in the chat.** If the only record of the work is a conversation, you do not own it. Write it to your database.
- **Building for one AI app.** Use only the standard MCP and MCP Apps features, so the same server works in Claude, ChatGPT and the next AI app. Step 33 proves it each release.
- **Treating a directory as your business.** A listing is a door, and approval is the directory's decision. Your customers, contracts and payments stay with you (step 39).

## Honest limits

Universal AI Applications are an emerging pattern, not a settled industry. AI apps change what they support, and directories set their own rules. Support for some MCP extensions is still rolling out, so each step notes a fallback. Owning the core is exactly what lets you adapt when a door changes: you change a face, not the business.

---

[Back to the README](../README.md#what-is-a-universal-ai-application)
