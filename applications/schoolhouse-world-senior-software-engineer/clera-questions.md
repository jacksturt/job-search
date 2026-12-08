# Schoolhouse World — Senior Software Engineer (via Clera)

## Q1: Walk us through a full-stack project where you identified a user problem and owned the solution end-to-end. What did you build and how did you decide what to prioritize?

At Coordinator, an AI coaching platform used across running, football, basketball and golf, I was the lead engineer and owned the app store end to end: spec, backend, front end and the AI layer.

The problem came from talking to users. I was at the gym with personal trainers two or three times a week, and the same thing kept coming up: no two trainers run their programs the same way, so any fixed feature set fit nobody well. They didn't want more features from us. They wanted tools they could reshape.

So I built in stages, each one answering the next thing users asked for. First came a data gateway, so apps could read a team's data through scoped, revocable tokens. That turned into an app store: trainers installed apps from a template registry, each with its own data storage, and then edited their copy, either by hand or by asking the AI to customize it for them and their clients. Then a second need surfaced. Trainers who had customized an app still wanted the author's updates.

That's where prioritizing got hard. The cheap options were to freeze each copy at install (no fixes ever) or overwrite it on update (lose your changes). I chose a 3-way merge that reconciles the original, the trainer's edits and the new version. It took longer and made the storage model more complex, but it was the only option that matched how trainers actually worked. To manage the risk of merging people's live programs, we shipped it behind a feature flag, only for the trainers at our gym, where I could watch it in use and fix problems the same day.

The flagged rollout brought on our first personal trainers and their clients, about 25 people, and opened a new market for Coordinator. Demand ran ahead of it: trainers walked up to me at the gym asking when they could get access. The lesson I took is the one I'd bring to Schoolhouse: stay close enough to users that they tell you what to build next, and spend complexity only where it protects something they care about.
