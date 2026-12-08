# A.Team mission: Apiphani, Agentic AI for Enterprise IT & SAP Operations (AI Product Manager)

Question: Describe an agent you owned that took real actions in production. How did you measure quality with evals, and what failure made you change its tools, guardrails or approvals?

Facts from Jack (2026-12-07) and earlier Coordinator material in this repo.

---

## Answer: Coordinator agent (production)

At Coordinator I owned the agent in an AI coaching platform, in production with real coaches, trainers, and athletes. It took real actions: it read a team's data and edited the apps coaches used to run their programs, customizing them for a coach and their athletes. I owned it end to end, from deciding how it should behave to building the runtime and the tools it called. The guardrails were designed in from the start: exact tool contracts, read-only tools for cross-app data, write tools limited to the user's own copy of an app, user confirmation before any edit applied, and version history with undo.

Quality: we were an early, lightly funded startup and couldn't pay domain experts to grade outputs, so our evals were manual. I reviewed agent turns myself, and users' corrections went through a review pipeline that turned them into training data. The other half was talking to the trainers using it two or three times a week at the gym, which told me what the transcripts couldn't: whether an edit was actually what they wanted, and where the agent got in their way.

The failure that changed it was speed. Trainers told us the agent was too slow, and when I timed real requests, the reason was clear: every request went through the full agent loop, even simple ones that needed a single answer, and a single-shot call was 4-6x faster. So we split requests into latency tiers: simple requests got a single-shot call, and only multi-step work that needed tools went through the loop. Then we kept speeding up the slow queries underneath it. The lesson I took was that latency is a quality problem: an agent that's right but slow loses users' trust just as fast as one that's wrong.

What I'd add now is a small expert-labeled eval set used as a regression suite, so every prompt, model, or tool change has to pass it before it ships.
