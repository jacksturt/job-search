# A.Team mission: Apiphani, Agentic Systems for Luumen (AI Engineer)

Question: Describe an agentic system you've shipped (bonus if in production): how did you handle memory/context, how did you keep its actions safe (guardrails, permissions), and what would you change now?

Facts from Jack (2026-12-07) and earlier Coordinator material in this repo.

---

## Answer: Coordinator agent runtime (production)

At Coordinator I built the agent runtime for an AI coaching platform, in production with real coaches, trainers, and athletes. The agent didn't just answer questions: it read a team's data and made real edits to the apps coaches used to run their programs, customizing them for a coach and their athletes. I built the Python runtime and the Go tools it called.

Memory and context: I kept the two separate. Context was what we assembled for each request: the recent turns, the app being edited, and results from read-only data tools. Memory persisted across sessions and was scoped to a group, which could be a trainer and one client or a team with several coaches. Memory was pruned within each group, so one group's history never ended up in another group's context, and the voice agent had its own memory so spoken conversations carried over too. Routing was part of this: I timed real requests and found a single-shot call was 4-6x faster than the full agent loop, so simple requests skipped the loop and only multi-step work paid for it.

Safety: permissions were enforced in the tools, not the prompt. Every tool had an exact contract. Cross-app data tools were read-only, and write tools could only touch the user's own copy of an app, never the original template or anyone else's data. Third-party apps reached data through a gateway with scoped, revocable tokens. Every AI edit needed the user's confirmation before it applied, and edits went into version history with undo, so a bad change was one click from reversed. A 3-way merge kept customized copies in sync with template updates, and we shipped it behind a feature flag to a small group first.

What I'd change: memory and evals. Pruning kept memory bounded, but I'd move to retrieval that pulls the memories relevant to the request instead of keeping whatever survives pruning. And I'd want real evals. Good evals for coaching output need domain experts to judge it, and as an early, lightly funded startup we couldn't pay experts to review at that scale, so we relied mostly on users' own corrections, which our pipeline turned into training data. Given even a small budget, I would spend it on a small expert-labeled set first and use it as a regression suite that every prompt, model, or tool change had to pass before it shipped.
