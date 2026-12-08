# A.Team mission: Blaze, Senior AI Engineer for Chat & MCP Agent Orchestration

Question: Tell us about extending an LLM agent orchestrator already in production. How did you add tools or sub-agents quickly without it becoming bespoke or brittle?

Facts from earlier Coordinator material in this repo (resumes, cover letters, extra-question answers).

---

## Answer: Coordinator agent runtime

At Coordinator, an AI coaching platform, I extended our agent runtime while it was live in production. It already routed requests across three tiers with orchestration, memory, and recovery paths; I added the tools the agent used to act on users' data, a fourth tier, and the data layer underneath.

Tools: instead of wiring each new capability straight into the orchestrator, every tool went through the same narrow interface: an exact contract in Go, with typed inputs and outputs, testable on its own. Tools fell into two families with fixed rules: read-only tools that pulled data across a user's installed apps, and write and edit tools that could only change the user's own copy of an app. A new tool fit one of those families rather than inventing its own rules. Data access went through one gateway with scoped, revocable tokens, rate limits, and an audit log, covered by 28 tests, so new tools and third-party apps didn't each re-solve auth.

Tiers: when the quick-edit path felt slow, I timed it against a single model call on real requests. The single call was 4-6x faster. Rather than special-casing quick edits inside the agent loop, I added single-shot as a fourth tier in the router, and the existing tiers, tools, and memory didn't have to change.

Models: the runtime worked across several models, our fine-tuned ones served on vLLM and hosted APIs, and voice (speech-to-text and text-to-speech) went through OpenRouter.

What kept it from getting brittle was the same few habits every time: contracts tested in isolation, a CI suite that gated every release, and measuring before adding anything. A new tool or tier was a small addition to a known pattern, not a new special case.
