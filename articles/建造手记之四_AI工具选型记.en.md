# Construction Notes IV: An Account of Choosing an AI Tool

**建造手記之四：AI 工具選型記** · *建造手記 Construction Notes · 白石溪 WhiteStoneSpring*

*A friend asked: the AI tools can all do work now — what is the difference, beyond the model? After comparing four, the conclusion is: do not switch. Not because Grok is bad, but because the moat is not in the model.*

> The English edition follows the Chinese original (the source of record). This piece was AI-assisted in writing; the material, structure and view are the author's, the text drafted by AI and finalized by the author.

---

## I. A friend asked one thing

On the night of November 6, 2026, a friend sent a voice message, asking me: now that AI tools can all do work, what is the real difference, besides the model? Is this my own problem? I no longer want to bother switching tools, but I am afraid of missing something.

This question deserves serious treatment. It is not asking which tool is better; it is asking about a kind of anxiety: tools switch faster and faster, each claims it can do work, not switching risks missing out, switching risks wasted effort. I gave the question to my AI assistant. It first gave three answers: the difference is in memory, workflow, and governance, not in the model. Then I said, Grok Bot is quite popular lately; use different Bots to complete tasks, have it evaluate, and compare the strengths and weaknesses of each against our current system. Later the scope widened to Work Buddy and Feishu Doubao domestically. It ran a round of research, came back, and did a four-way comparison. One question from a friend became a formal tool selection.

This note records the process and result of that selection.

## II. I looked into three

### Grok Bot: a named team of teammates

Grok Bot is an xAI product; its early test version launched August 11, 2026. It is not the same thing as the Grok chatbot. It is a set of named AI teammates working 24 hours on a shared cloud computer, logging into real applications, with Bots able to hand work to one another.

Its division of labor works like this: you create one Bot for each different kind of work — talent search, expense management, vulnerability reproduction. Multiple Bots run in parallel under a coordinating manager. Bots can message each other, share context in a group chat, and pass work to the next Bot. The official examples: a sales Bot updates the CRM and drafts follow-up emails; an ops Bot onboard a new hire and processes invoices; an engineering Bot reproduces a bug in the product UI, files a ticket, and hands the fix to a debugging Bot. One account can hold about 50 Bots; a group chat holds at most 6.

The key point: all Bots share one cloud computer. The official documentation is explicit: all Bots use the same cloud computer, sharing its files, browser sessions, and application logins — so switching Bots needs no re-setup; and the computer belongs to your account, not to any one Bot. This is both why handoff works and the biggest security risk. The documentation carries a warning, in its original words: "Do not use separate Bots as a security boundary." A login one Bot holds, another may reach. Deleting a Bot deletes its files, conversations, memory and habits, but the shared computer's files and browser sessions may remain and must be cleaned up separately.

Memory is persisted per Bot, but the official position is that it is "advisory" and goes stale. The documentation reminds: for important decisions do not rely on memory alone; check the current source. On August 20–21, 2026, some users' shared computer froze; every Bot on the account stopped at once; only a restart recovered it, and recent unsynchronized work may have been lost.

On price, Grok Bot has no separate pricing; it is bundled in the X subscription. Entry is Premium at $30/month; above it Super at $100/month, Ultra at $200/month. Usage is a shared weekly pool with no published absolute quota. On November 1, 2026, Musk confirmed on X that usage had been tightened, the reason being that serving cost was unsustainable relative to revenue. The official has never published benchmark scores for Grok Bot, and there is no model selector — it picks the model per task and does not tell you which.

### WorkBuddy: a model-neutral workbench

WorkBuddy is Tencent's desktop workbench, launched March 9, 2026, built by the CodeBuddy team. The approach: one sentence in, planning and decomposition, parallel dispatch to a specialist team, run in a local sandbox, and finally delivered as a finished draft.

Its biggest feature is model neutrality: 14 built-in models from 5 vendors — Hunyuan, GLM, Kimi, MiniMax, DeepSeek — plus bring-your-own or connect a local deployment. Governance is another selling point: permissions in two tiers; the default tier is sandbox-constrained — cross-boundary access, writing sensitive paths, deleting files, running scripts, sensitive network operations all need confirmation; the full-access tier is the exception, and the official advice is to keep the default tier in normal use. There is also a skill scanner, single sign-on, audit logs; the enterprise edition has a private-cloud version.

Price is by points. Free: 500 points/month; Standard: ¥99/month; Advanced: ¥199/month; Flagship: ¥999/month.

"Local" does not mean the data never leaves the machine. Local file operations happen in an authorized working directory, but model processing may touch data fragments; database content is stored in the cloud; uploaded files go through Tencent's cloud-disk service; logs and metadata are retained for status, audit and product operation. Only a bring-your-own-model setup keeps content entirely off Tencent's side. Memory is on by default, extracting facts and preferences from conversations nightly; it can be viewed, edited, deleted, or turned off.

Its weak points: no built-in browser or interface control — browser work depends on skills, not a core capability; and no independent quality benchmark.

### Feishu Doubao Work Partner: a colleague in the team

Doubao is ByteDance's consumer assistant, launched August 2023. Doubao Work launched August 25, 2026 as an independent brand; the personal edition is ¥68, ¥200, ¥500/month in three tiers. Feishu 8.0 was released September 15, 2026; the whole of Feishu was rebuilt for agents, the open feature points for agents rising from 247 to 767, and at the same time Doubao Work Partner was released, billed as the first domestic team agent.

Doubao Work Partner has its own organizational identity, permissions and memory; it joins the group chat like a colleague, shared by the whole team. The enterprise configures once, everyone shares; no per-person setup. Within its authorized scope it uses documents, sheets, meetings, calendars and business systems for information sync, document review, weekly-report aggregation and code analysis; as work progresses it advances on its own, and it remembers group chats, documents and meetings, accumulating and reusing the team's skills and experience.

Its permission rules are clean: "information an employee cannot see, the agent cannot get either." The agent's permissions are always equal to the user's; personal data and enterprise data are fully isolated; administrators manage the agent the way they manage a person — tracking usage, setting usage caps, controlling high-consumption models and scenarios.

The team edition is ¥198/person/month, or ¥1,988/person/year; the enterprise usage package is ¥99,000 to ¥990,000 per year. At launch it was still in targeted co-creation, not broadly open.

The personal edition uses inputs for model training by default; you can opt out; personal data is stored in mainland China.

## III. Four-way comparison

Put the three against our own system, comparing across six dimensions — memory, workflow, governance, privacy, price, risk — the result is as follows.

| Dimension | Grok Bot | WorkBuddy | Feishu Doubao Work Partner | Our system |
|---|---|---|---|---|
| Division of labor | Multiple named Bots in parallel on one shared cloud computer, a manager coordinating; Bots can message and hand off | One sentence in, planning and decomposition, parallel dispatch to a specialist team, local-sandbox execution, delivered as a finished draft | A team agent with its own organizational identity, permissions and memory, joining the group chat like a colleague | Our own system: one person decides, AI assistants divide up the work |
| Memory | Per-Bot persistent memory, but officially "advisory" and goes stale | Memory on by default, extracted nightly, viewable, editable, deletable | Team-shared memory, not bound to one employee, kept in the team | A self-built knowledge base, single source of truth, built up from real evidence |
| Governance | Official warning: do not use separate Bots as a security boundary; approval covers only the current action, not past side effects | Two permission tiers (default / full access); skill scanner; SSO, audit; enterprise private-cloud | What an employee cannot see, the agent cannot get; permissions always equal the user's; admins manage the agent like a person | Several gates: before publishing it must pass review, have evidence, and get an explicit human sign-off |
| Privacy | Cloud, US-hosted; in privacy mode not used for training; OAuth tokens stay off the machine; enterprise tier only adds network control and audit logs | "Local" ≠ data stays on the machine: model processing may touch fragments, cloud-disk storage, log retention; only bring-your-own-model keeps it fully off Tencent's side; China-first, no retention-period commitment | Personal edition usable for training by default (opt-out); personal data in mainland China; enterprise data belongs to the organization | Local-first; execution local, memory in your own knowledge base; privacy has a veto |
| Price & quota | No separate price; X subscription Premium from $30/month (incl. Grok Bot); shared weekly usage pool, no published absolute quota; usage tightened (Musk, 2026-11-01) | Free 500 points/month; Standard ¥99, Advanced ¥199, Flagship ¥999/month | Personal ¥68/¥200/¥500/month; team ¥198/person/month or ¥1,988/person/year; enterprise package ¥99,000–¥990,000/year | Free models as the base; exactly one paid service, no new paid items |
| Structural risk | Shared-computer single point of failure (2026-08-20/21 all Bots down); usage opaque and tightening; no independent quality benchmark | No built-in browser/interface control (depends on skills); no independent quality benchmark; China-first | Still in targeted co-creation at launch, not broadly open; no independent benchmark | Depends on a local single point; the cloud is temporary |

## IV. The model is not the difference

The model layer is basically commoditized and replaceable. What actually opens the gap is memory, workflow, governance, plus the data loop, domain expertise, the agent scaffold (memory, tool routing, sandbox, permissions, recovery, observability), accumulated organizational context, and trust and procurement inertia.

The evidence from outcomes is sobering. An MIT survey found about 95% of enterprise generative-AI pilots had no measurable profit impact. Gartner predicts that by the end of 2027, over 40% of agent projects will be cancelled, for cost, unclear value, and insufficient risk control. In McKinsey's 2026 survey, only 6% of firms thought AI contributed more than 5% of EBIT.

A tool selection should look at four things: where the work already is, whether permissions and governance match, the cost under real usage, and whether memory and context can be carried with you — test with a real workflow, not by reading a benchmark score.

A stronger model lifts every tool that uses it, while switching cost is real and rising: retraining, rebuilding integrations and skills, re-procurement, context loss. 88% of enterprise large-model spend is concentrated in three vendors, and model-specific tuning raises the switching cost further.

## V. Our choice

Our moat is not in the model; it is in the knowledge-base memory, the follow-through on tasks, and the local-execution setup. No matter how good Grok Bot's model is, without these it is a step back for us. So the conclusion of this selection is: do not switch. Not that Grok is bad, but that our moat is not in the model.

The selection method is three questions: is it a real gap, or just "nice to have"? Can we fix the existing flow instead? Has the new tool survived a post-mortem? Plus two red lines: privacy has a veto; cost is bounded. Only when a tool clearly fails on a specific job is it worth switching; switching to avoid "missing out" costs the learning, migration, and rebuilding of memory.

The friend's question "is this my own problem?" — half yes. A general tool does not understand your specific work; that is the tool's limit. But "not wanting to bother" is itself not a problem, it is a judgment — when you cannot name the specific gap, not switching is right.

## VI. The frame of reference

The frame of reference this selection gives: to judge a tool, do not look at the model it uses; look at the system around it. The model will change; memory, workflow, and governance stay. Borrowing well is a skill; what you borrow is secondary.

This frame of reference is not just for AI tools. Any tool choice is the same: can it plug into work you already have, do its permissions and governance fit your rules, what is its cost under real usage, and can you carry your memory and context with you. Models, features, and price lists are all on the surface; what actually decides whether it is worth switching is what you cannot see: the context you have accumulated, the rules you have set, the workflow you have made run.

The opposite of borrowing is chasing. Chasing new tools hands your judgment to a vendor's release cadence; borrowing well keeps the judgment in your own hands. The tool is borrowed; the judgment is your own.

---

**Sources**
- Grok Bot official docs (docs.x.ai/grok-bot): launch date, shared cloud computer, security-boundary warning, advisory memory, usage tightening (Musk confirmed 2026-11-01).
- Tencent WorkBuddy official site (workbuddy.cn): launch date, 14 models, 5 vendors, pricing.
- Feishu 8.0 and Doubao Work Partner release (2026-09-15): team agent, permission rules, pricing.
- MIT NANDA, Gartner, McKinsey 2026: share of pilots with no profit impact, project-cancellation forecast, EBIT-contribution share.

**The three-piece source set**

1. The Grok Bot security-boundary warning
   - Chinese quotation: "Do not use separate Bots as a security boundary."
   - English original: "Do not use separate Bots as a security boundary." (docs.x.ai/grok-bot/security)
   - Transmission loss analysis: the English original is an imperative, direct in tone; the Chinese translation keeps the imperative, with no loss of meaning. Notably, this sentence is in the official security documentation, not marketing material — xAI itself acknowledges the shared-computer boundary problem.

2. Musk on the Grok Bot usage tightening
   - Chinese quotation: "Grok Bot's serving cost is unsustainably high relative to revenue."
   - English original: "The cost of serving Grok Bot was unsustainably high relative to revenue." (Elon Musk, X, 2026-11-01)
   - Transmission loss analysis: the English "unsustainably high relative to revenue" translates directly to "relatively, high to the point of being unsustainable"; the Chinese "the serving cost is unsustainably high relative to revenue" is consistent in meaning, no loss. This line was said by Musk on X in reply to a user, not a formal announcement, but subsequent media coverage confirmed the fact of the usage tightening.

---

**Related long-form**: 《The Largest Cognitive Divide of the AI Age》 (to be published).
