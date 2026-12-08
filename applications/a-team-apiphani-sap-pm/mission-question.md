# A.Team mission: Apiphani, Agentic AI for Enterprise IT & SAP Operations (AI Product Manager)

Question: Describe an agent you owned that took real actions in production. How did you measure quality with evals, and what failure made you change its tools, guardrails or approvals?

Facts from Jack (2026-12-07) and earlier Coordinator material in this repo.

---

## Answer: Coordinator agent (production)

At Coordinator I owned the agent in an AI coaching platform, in production with real coaches, trainers, and athletes. It took real actions: it read a team's data and edited the apps coaches used to run their programs, customizing them for a coach and their athletes. I owned it end to end, from deciding how it should behave to building the runtime and the tools it called. Its guardrails started with the tools: exact tool contracts, read-only tools for cross-app data, write tools limited to the user's own copy of an app, and user confirmation before any edit applied.

Quality: we were an early, lightly funded startup and couldn't pay domain experts to grade outputs, so our evals were manual. I reviewed agent turns myself, and users' corrections went through a review pipeline that turned them into training data. The other half was talking to the trainers using it two or three times a week at the gym, which told me what the transcripts couldn't: whether an edit was actually what they wanted, and where the agent got in their way.

The failure that changed it came while testing with a beta client: a trainer lost changes to their app, and we had no way to get them back. Nothing had broken a permission; the agent was doing what it was allowed to do. But scoped tools and confirmations only control what the agent can do, not whether you can recover when it goes wrong. So we added version history to every app copy, with one-click undo, which made every edit, the agent's or the user's, reversible. The lesson I took: in a system that takes real actions, being able to undo matters as much as limiting what it can do, and it's what let users trust the agent with their real work.

What I'd add now is a small expert-labeled eval set used as a regression suite, so every prompt, model, or tool change has to pass it before it ships.
