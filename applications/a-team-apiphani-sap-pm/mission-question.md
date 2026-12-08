# A.Team mission: Apiphani, Agentic AI for Enterprise IT & SAP Operations (AI Product Manager)

Question: Describe an agent you owned that took real actions in production. How did you measure quality with evals, and what failure made you change its tools, guardrails or approvals?

Facts from Jack (2026-12-07) and earlier Coordinator material in this repo.

---

## Answer: Coordinator agent (production)

At Coordinator I owned the agent in an AI coaching platform, in production with real coaches, trainers, and athletes. It took real actions: it read a team's data and edited the apps coaches used to run their programs, customizing them for a coach and their athletes. I owned it end to end, from deciding how it should behave to building the runtime and the tools it called. Its guardrails started with the tools: exact tool contracts, read-only tools for cross-app data, write tools limited to the user's own copy of an app, and user confirmation before any edit applied.

Quality: we were an early, lightly funded startup and couldn't pay domain experts to grade outputs, so our evals were manual. I reviewed agent turns myself, and users' corrections went through a review pipeline that turned them into training data. The other half was talking to the trainers using it two or three times a week at the gym, which told me what the transcripts couldn't: whether an edit was actually what they wanted, and where the agent got in their way.

The failure that changed it was an oversight we found while testing with a beta client. A trainer approved the agent's changes to their app and liked them, then wanted to compare the result with the original, and there was no way to go back. Nothing was broken or lost, and the agent had only done what it was allowed and asked to do. But approval happens before you've lived with a change, and people want to see the before and after. So we added version history to every app copy, with one-click undo, which made every edit, the agent's or the user's, reversible and comparable. The lesson I took: in a system that takes real actions, an approval step isn't enough on its own. Users trust an agent with their real work when they know they can always get back to where they started.

What I'd add now is a small expert-labeled eval set used as a regression suite, so every prompt, model, or tool change has to pass it before it ships.
