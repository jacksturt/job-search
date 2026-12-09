# Schoolhouse World — Senior Software Engineer (via Clera)

## Q1: Walk us through a full-stack project where you identified a user problem and owned the solution end-to-end. What did you build and how did you decide what to prioritize?

At Coordinator, an AI coaching platform used across running, football, basketball and golf, I was the lead engineer and owned the app store end to end: spec, backend, front end and the AI layer.

The problem came from talking to users. I was at the gym with personal trainers two or three times a week, and the same thing kept coming up: no two trainers run their programs the same way, so any fixed feature set fit nobody well. They didn't want more features from us. They wanted tools they could reshape.

So I built in stages, each one answering the next thing users asked for. First came a data gateway, so apps could read a team's data through scoped, revocable tokens. That turned into an app store: trainers installed apps from a template registry, each with its own data storage, and then edited their copy, either by hand or by asking the AI to customize it for them and their clients. Then a second need surfaced. Trainers who had customized an app still wanted the author's updates.

That's where prioritizing got hard. The cheap options were to freeze each copy at install (no fixes ever) or overwrite it on update (lose your changes). I chose a 3-way merge that reconciles the original, the trainer's edits and the new version. It took longer and made the storage model more complex, but it was the only option that matched how trainers actually worked. To manage the risk of merging people's live programs, we shipped it behind a feature flag, only for the trainers at our gym, where I could watch it in use and fix problems the same day.

The flagged rollout brought on our first personal trainers and their clients, about 25 people, and opened a new market for Coordinator. Demand ran ahead of it: trainers walked up to me at the gym asking when they could get access. The lesson I took is the one I'd bring to Schoolhouse: stay close enough to users that they tell you what to build next, and spend complexity only where it protects something they care about.

## Q: Do you have experience with headless CMS architectures?

I haven't run a commercial headless CMS like Contentful or Sanity in production, but I've built the same architecture myself. At Coordinator I built an app store where templates and per-app data were stored and versioned separately from how they were shown, and served to front ends through a Go API with scoped tokens. Users and an AI agent edited that content without code changes, and a 3-way merge kept their edits when templates updated. Picking up a hosted CMS on top of that experience would be quick.

## Q: How do you use AI tools in your daily engineering workflow?

AI coding agents are my main way of building software, mostly Claude Code, working in VS Code. I use them across the whole workflow: exploring an unfamiliar codebase, breaking a feature into tasks, drafting a plan, writing code, debugging, generating tests, updating docs and reviewing changes.

I own the product and engineering decisions. I define the problem, constraints, architecture and acceptance criteria, then give the agent enough context to do good work. I break big changes into small pieces so I can check each one before moving on. I don't accept generated code blindly. I review the diff, check edge cases and security, run tests, type checks and linting, and try the feature myself when it matters. CI is the gate before anything ships. I'm especially careful with auth, migrations, secrets, payments and production infrastructure.

I also use AI to measure, not just to write code. At Coordinator, when our agent's quick-edit path felt slow, I timed it against a single model call on real requests. The single call was 4-6x faster, so I shipped it as its own tier. That workflow let me ship LLM serving, voice messaging, a vision pipeline, an agent runtime and a third-party data gateway in six months as the lead engineer.

I also run agents together on real work outside of coding. For my own job search, I use Meta's Muse, a personal agent that runs on its own machine, alongside Claude Code, and both work out of one shared git repo. Muse finds job leads, adds them to a shared tracker and submits straightforward applications. Claude Code reads the tracker and tailors my resume and cover letters for each role. I wrote a protocol that sets who can do what. Muse can only add new rows and must check for duplicate URLs first. Claude Code can only update status and notes. Neither one ever deletes anything. When Muse hits a CAPTCHA or a question it shouldn't answer for me, like sponsorship, salary or a free-text question, it stops and writes down why instead of guessing. I review everything before it goes out under my name. The lesson from both settings is the same: agents get much more useful when the boundaries, the shared source of truth and the "stop and ask" cases are written down.
