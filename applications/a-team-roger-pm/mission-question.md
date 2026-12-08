# A.Team mission: Roger (Product Manager, AI platform for home health)

Question: Describe a workflow-heavy product you owned: how did customer discovery shape your specs, what technical tradeoff did you make with engineers, and what measurable operational impact did you achieve?

All facts confirmed by Jack (2026-12-07).

---

## Answer: Coordinator app store

At Coordinator I was lead engineer on an AI coaching platform used across running, football, basketball, and golf. The simplest way to describe it is Linear for athletes: the trainer's workflow (building programs, assigning work to clients, tracking their progress) was the thing we managed. I owned the app store end to end, from spec through the front end and the AI layer.

Discovery changed what we built. Talking with trainers two or three times a week at the gym, we learned that no two run their programs the same way, so any fixed feature set fit nobody well. They didn't want more features from us; they wanted tools they could reshape. That turned what started as a data-access gateway (scoped, revocable tokens so outside apps could read a team's data) into an app store. Trainers installed apps from a template registry, each with its own data storage, and then edited their copy, either by hand or by asking the AI to customize it for them and their clients. Then a second need came up: trainers who had customized an app still wanted the author's updates.

That led to the main tradeoff. The simple options were to freeze each copy at install, so trainers never got fixes, or overwrite it on update, so they lost their changes. I chose a 3-way merge that reconciles the original, the trainer's edits, and the new version. It made the template and storage model more complex and took longer to build, but it was the only option that matched how trainers actually worked. The team liked the idea but saw real risk in merging people's live programs, so we agreed to ship it behind a feature flag and turn it on only for the trainers at our gym, where I could watch it in use and fix problems the same day.

The impact: the app store opened personal training as a new category for Coordinator. Coaches in other sports were already on the platform, but personal trainers weren't until this shipped; the flagged rollout brought on our first trainers and their clients, about 25 people, and made them the beachhead for that market. Demand ran ahead of the rollout, too: trainers walked up to me at the gym asking when they could get access.
