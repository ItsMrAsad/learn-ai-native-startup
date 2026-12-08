# How to Become a Forward Deployed Engineer

> 🙏 **Credit.** This guide is adapted, with permission, from *How to become a Forward Deployed Engineer in the age of AI*, an industry seminar by **Muhammad Usman Akbar**, CEO and Founder of [FISTA Solutions](https://fistasolutions.com/), given at The University of Faisalabad on 8 December 2026. The ideas on the role, the job and the vertical playbook are Usman's. We rewrote it for this academy: every build choice uses the academy's [reference stack](../README.md#tech-stack) (the Agent Factory Stack: TypeScript, Cloudflare, Better Auth, Neon and MCP, with the open AI Worker stack of the book's Part IV), each idea points to the step where you practise it, and the outside numbers are reported as the claims of the sources named.

The academy is built for founders, and [For Forward Deployed Engineers](../README.md#for-forward-deployed-engineers) shows how much of it is also an FDE's daily work. This guide explains what that job is, why companies are hiring for it, and how to get from your fork to your first real deployment for a client. Usman's seven-step vertical playbook is also a founder's playbook: it is how you become an insider in the industry you build for.

## Why now

The numbers below are the sources' claims: we checked that the linked articles report them, not the data behind them. And job postings are not hires (see [The truth, not the hype](#the-truth-not-the-hype)):

- **Postings.** [Fortune](https://fortune.com/2026/09/03/forward-deployed-engineers-fast-growing-six-figure-silicon-valley-job-integrate-ai-with-customers-tech-careers-palantir/), citing Lightcast data, reported that FDE job postings from January to August 2026 grew more than 1,000 percent on the same months of 2025, while all tech postings grew about 13 percent.
- **Pay.** The same report gives a median advertised US FDE salary of about $188,000, against about $145,000 for a software engineer.
- **Next door.** An [Indeed India report](https://www.ibtimes.co.in/ai-hiring-boom-pushes-fde-jobs-higher-questions-remain-907488) said FDE postings in India in June 2026 were nearly 19 times the level of a year earlier. Usman's point: Pakistan is next.

## Where the role came from

Palantir created it in the 2000s, when it sent engineers (it called them "Deltas") into government and bank customers to make its software work there. The AI labs scaled it: when enterprise AI pilots stalled after the demo, OpenAI and Anthropic started sending engineers instead of slide decks, and by 2026 cloud and data companies were following.

The pattern, in Usman's words: every time software gets powerful but hard to adopt, someone has to walk it into the customer's building.

**Models are cheap. Deployment is the moat.** Most enterprise AI pilots die after the demo, when the model meets messy data, undocumented workflows and real systems. The person who closes that gap is the FDE.

## The FDE formula

Usman's first definition had three parts: full-stack AI-native engineering, knowledge of one industry, and building tools that own the outcome. Audited the way a customer would, it was missing three things: **where** the FDE works (embedded with the customer, on their data and systems), **the two-way loop** (carrying field lessons back into the product) and **trust** (as comfortable in a client meeting as in a codebase). The sharpened version:

**Build** (AI-native full-stack engineering) × **Understand** (one industry, deeply) × **Embed** (inside the customer's world) = **owns the business outcome**.

> A Forward Deployed Engineer is an AI-native, full-stack engineer who embeds with a customer, learns their industry deeply, and builds and runs AI systems inside their real workflows, owning the business result, not just the code.

It is a product, not a sum: if any one of the three is zero, so is the result.

## What makes an FDE different

| Role | Optimizes for | Ships | Owns the outcome? |
| --- | --- | --- | --- |
| Software engineer | Features for many customers | Product code | The feature, not the result |
| Solutions or sales engineer | Winning the deal | Demos and prototypes | Sometimes |
| IT consultant | Delivering a scoped project | Configs, reports, hand-offs | No: billable hours |
| **Forward Deployed Engineer** | **One customer's result in production** | **Production code in the customer's environment** | **Yes, by design** |

Usman adapted this comparison from role comparisons published by KDnuggets and Paraform in 2026.

## The job, start to finish, and where you practise it

| Stage | What the FDE does | Where the academy practises it |
| --- | --- | --- |
| 1. Discover | Sit with the users. Map the real workflow, not the official one. | Steps 9, 11 and 12 (a problem you can test, discovery planned, real interviews) |
| 2. Scope | Pick one outcome the business can measure. | Step 17 (a held scope), step 26 (a contract of success with a named sponsor) |
| 3. Build | Prototype in days, with AI agents, on their real data. | Step 14 (the prototype as a prop), steps 16 to 23 (the MVP) |
| 4. Deploy | Production: security, access, evals, human approvals. | Steps 20, 24, 30 and 35 (sign-in, security review, tenant walls, production), step 23 (confirmations before anything irreversible) |
| 5. Measure | Hours saved, errors cut, revenue gained. Prove it. | Steps 6, 25, 27 and 36 (evals, launch metrics, the PMF verdict, contribution) |
| 6. Feed back | Turn repeat problems into product features. | Steps 43 to 45 (the worker that learns, releases, your moat) |

According to [The Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/forward-deployed-engineers), Palantir expects about a quarter of an FDE's time to be on site with the customer. The rest is building, and making the next deployment faster.

## Key skills: half engineer, half consultant, full owner

The technical half, on the academy's reference stack:

| Skill | In the reference stack | Steps |
| --- | --- | --- |
| Full-stack engineering, directed through AI | TypeScript in strict mode, with Zod checking every piece of data, written with Claude Code or Codex from a spec and failure tests | 1, 3, 17 |
| APIs, data and SQL | Neon Postgres with forced row-level security, Durable Objects, R2 | 5, 30 |
| Sign-in and access | Better Auth with the organization plugin and OAuth | 20, 21 |
| Agents and tool use | A durable AI Worker on Pi Durable, business processes as Cloudflare Workflows, every action through a governed door | 2, 18, 19 |
| MCP | A remote MCP server, MCP Apps, Tasks, Events and Skills over MCP, used from Claude and ChatGPT | 21 to 23, 38, 39 |
| Prompt and context engineering, LLM APIs | Agent Skills, a context planner, any model through AI Gateway with a router chosen by cost per successful job | 4, 29 |
| Search by meaning (RAG) on messy, real data | pgvector with `bge-m3` in Neon, answers that cite or abstain | 32 |
| Evals, logging, human in the loop | Vitest from recorded model answers, Promptfoo, connector evals, traces, approval links | 6, 20, 25, 34, 35 |
| Cloud deploy, security and money | Cloudflare Workers with Wrangler, a security review, Stripe | 5, 24, 33, 37 |

The human half, which no stack teaches for you:

- **Discovery:** ask what people do, not what they want.
- Turn business pain into a clear spec.
- Write and explain simply, to a CEO or an operator.
- Manage expectations, and say no to scope creep.
- Learn a new industry in weeks.
- Own the result when nobody tells you how.

## Where an FDE creates value in Pakistan

Usman's examples, each with the number that proves it worked. Each one is an AI Worker on the reference stack, reached from the client's own Claude or ChatGPT through MCP, or through a channel such as WhatsApp (step 20). The [Domain Switch Fork](domain-switch-fork.md#types-of-problem-you-can-solve) shows which part of Ledger Desk each type of problem reuses.

| Industry | The deployment | Measure |
| --- | --- | --- |
| Textile | WhatsApp orders straight into the ERP | Data-entry hours saved |
| Fintech | KYC checks with human approval | Onboarding time |
| Healthcare | Clinic intake that briefs the doctor | Patients seen per day |
| Agriculture | Crop-disease advice in Urdu from a photo | Farmers served, crop loss |
| Logistics | An agent that handles delivery exceptions | Late deliveries |
| Your venture or your client | One real business, one painful workflow | What the owner cares about |

## How FDEs get hired

The interview tests the whole formula (Usman cites Paraform's 2026 hiring guide):

1. **Coding round.** Can you build, fast, with real tools? AI-assisted coding is expected, not cheating. Your fork, with a tagged commit for every step, is your evidence.
2. **Case study.** A messy business problem: can you break it down and pick what to build first? This is the work of steps 9 and 17: a problem you can test and a scope you hold.
3. **Customer simulation.** Role-play with a skeptical client: can you listen, explain and earn trust? Your defences and the step 12 interviews are practice for this.

**The portfolio that wins: one real deployment with a real number beats ten tutorial projects.**

## Twelve months from student to FDE

Usman's suggested pace, mapped to the academy's stages. The stages overlap, and from month 7 you should spend time with a real customer every week.

| Months | Stage | What you do |
| --- | --- | --- |
| 1 to 3 | Foundations | Steps 1 to 6, the Founder's Toolkit: a real app on the internet with a database, deployed to Cloudflare |
| 3 to 5 | AI-native | Claude Code or Codex from a spec and tests, Agent Skills, prompt and context engineering, search by meaning |
| 5 to 7 | Agents | Steps 16 to 24: a durable AI Worker, Workflows, MCP connectors and apps, evals, confirmations |
| 7 to 9 | Vertical | Steps 7 to 15: pick one body of work and interview the people who do it (the playbook below) |
| 9 to 12 | Deploy | Steps 25 to 27: a pilot for a real business. Measure it. Write the case study (step 50). |

The academy's own order puts the idea stage (steps 7 to 15) before the MVP, so a founder builds only what the evidence supports. Usman's pace puts engineering first, for an FDE who will be handed a client's problem. Both work; pick the one that fits your route.

## The vertical playbook: become the insider first

Vertical knowledge is a third of the formula, and you can get it in weeks, not years. Usman adapted these seven steps from the founder of ContactOut, who reports using them to grow the company to eight-figure revenue.

1. **Pick a big industry you care about** (step 7). Four tests: a billion-dollar market that a big incumbent already earns from; unhappy customers, whose frustration with today's tools is your gap; an industry you care about enough to spend years in; and a big problem, which leaves more room for error. Near you: textile, agriculture, logistics, fintech, health and freelancing.
2. **Follow the smart money** (step 10). Investors research the future full-time, so borrow their homework: [a16z](https://a16z.com/), [NFX](https://www.nfx.com/), the [Y Combinator company directory](https://www.ycombinator.com/companies), [TechCrunch](https://techcrunch.com/) and the [20VC podcast](https://www.thetwentyminutevc.com/).
3. **Study 100 companies in your industry** (step 10). Use the YC directory, [Product Hunt](https://www.producthunt.com/) and [Crunchbase](https://www.crunchbase.com/). Sign up, click every screen, and keep a tracker: company, onboarding, pricing, best feature, weakness and your 10× idea.
4. **Learn how they market and sell** (steps 10 and 41): the searches that bring them customers, their ads (the [Meta Ad Library](https://www.facebook.com/ads/library/) shows them), the posts that get engagement, and who resells or refers them.
5. **Talk to insiders who have done it** (steps 8 and 11): people who used to work at your competitors, found on LinkedIn, and free mentors on [ADPList](https://adplist.org/). Golden rule: ask what they did, not what you should do. A short cold message works: who you are, what you are building and for whom, why their experience matters, and a request for 20 minutes at their convenience.
6. **Talk to 100 users before you build** (steps 11 and 12). This is the most important step. First understand their world (walk me through your typical workday; what is the hardest part; what tools do you use now and what do you hate; what does success look like), and only at the end test your idea (would you pay, how much, how does it compare with what you use now). Read [The Mom Test](https://www.momtestbook.com/) before your first call, and follow [Privacy and evidence](privacy-and-evidence.md) for every recording and note.
7. **Build the smallest thing that is 10× better** (steps 14 and 16 to 23), in two to four weeks: one feature users can't live without, not twenty they will ignore. Build it on the stack below.

### Your build stack

This replaces the build stack in Usman's original slides, so that what you ship is what this academy teaches:

| Part | Use it to | Learn it in |
| --- | --- | --- |
| Claude Code or Codex, on your local clone | Build the product with an AI agent, with you reviewing and committing in GitHub Desktop | Every step |
| TypeScript and Zod | Write the code once, with types for the code and checks for the data | Every step |
| Cloudflare Workers, Durable Objects, Workflows and Queues | Host the product, run the durable AI Worker on Pi Durable, and run business processes | Steps 5, 18, 19 |
| MCP and MCP Apps | Bring your product into the client's own Claude or ChatGPT | Steps 21 to 23, 38 to 40 |
| Better Auth | Sign-in, customer companies, roles and OAuth for MCP clients | Steps 20, 21 |
| Neon Postgres, with pgvector | Business data, row-level security and search by meaning | Steps 5, 30, 32 |
| AI Gateway | Reach any model, and route each job to the cheapest one that does it well | Step 29 |
| Stripe, in test mode first | Collect your first revenue, from customers at home or abroad | Step 37 |

The [Tech stack](../README.md#tech-stack) section explains each layer, and you may swap any part for a written reason.

## Learn from competitors, honestly

| Do | Don't |
| --- | --- |
| Study public sites, pricing, ads and job posts | Pose as a fake company to get their demos |
| Book demos as yourself, a student founder | Interview for jobs you don't want, to extract secrets |
| Copy good ideas, then make them 10× better | Scrape or sell personal data without consent |
| Thank experts for their time, or pay them | Copy their code, designs or content |

Your reputation is your first asset. In a small market everyone talks, and for an FDE, trust is the whole job.

## Your first 90-day deployment

For an FDE, start this once your MVP works (step 24). A founder runs the same loop as the pilot in steps 25 to 27.

| Weeks | Do this | You'll have |
| --- | --- | --- |
| 1 to 2 | Pick one industry. Find three local businesses willing to talk. | A door open |
| 3 to 4 | Shadow one business. Map its most painful workflow. | A real problem, in their words |
| 5 to 8 | Build the AI Worker and its MCP connector on the reference stack with Claude Code or Codex, on their real data, with their written permission. Their data never goes into your repo. | A working system |
| 9 to 10 | Deploy it behind sign-in, with human approval before anything consequential. Measure before and after. | A number |
| 11 to 12 | Write a one-page case study. Post it. Apply. | Proof you're an FDE |

## The truth, not the hype

- **Postings aren't hires.** [A 2026 survey of Indian employers](https://www.digit.in/features/general/fde-hiring-grew-1000-globally-60-of-indian-firms-now-plan-to-hire.html) reported that most planning FDE hires want three to five years of experience. Real deployments are how you close that gap.
- **Titles get copied.** Many people are adding "Forward Deployed" to their CV. Few can show a result in production.
- **What lasts is being trusted with the outcome.** Whatever the role is called in 2030, companies will pay the person who makes AI actually work in their business.

**Don't wait for the title. Ship something.**

## Read next

- [For Forward Deployed Engineers](../README.md#for-forward-deployed-engineers), which steps matter most for FDE work
- [The Domain Switch Fork](domain-switch-fork.md#if-you-are-an-fde-solving-one-clients-problem), to rewrite Ledger Desk for one client's problem
- [The FDE 2027 Master Plan](https://agentfactory.panaversity.org/fde-2027-master-plan/), the book's plan for training FDEs
