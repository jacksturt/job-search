# A.Team mission: Roger (Product Manager, AI platform for home health)

Question: Describe a workflow-heavy product you owned: how did customer discovery shape your specs, what technical tradeoff did you make with engineers, and what measurable operational impact did you achieve?

Brackets = facts Jack must confirm or replace. Everything outside brackets comes from the resume/profile.

---

## Option A (recommended): Applied Intuition support tooling

At Applied Intuition I owned our customer support workflow, built on a custom Zendesk setup tied into the internal platform I also built for managing developers, teams, and customers. When I took it on, our average response to a customer was more than a day. Instead of guessing at a fix, I sat with the people working the queue [CONFIRM: support engineers / solutions engineers] and followed tickets end to end. The problem wasn't effort, it was triage: every ticket landed in one shared queue, someone had to read it to work out which customer, product, and engineer it belonged to, and anything ambiguous sat. That became the spec: tag and route tickets on arrival using the customer and license data we already had internally, send an acknowledgement with useful context right away, and escalate anything untouched past a set window [CONFIRM these three].

The main tradeoff [CONFIRM]: the engineers wanted to build our own ticketing system on top of the intranet for full control. I pushed to stay on Zendesk and extend it with triggers, custom fields, and an integration to our internal data, because the team already lived in it and we could ship in weeks, not months. We gave up some flexibility to get adoption and speed.

The result: average response time dropped from over a day to under an hour [ADD: ticket volume or team size if known]. The same customer-usage data powered a license dashboard that showed clients how their teams used the product, and it helped close multiple million-dollar deals.

---

## Option B: Lancer (freelance marketplace, Founder/CTO)

At Lancer, a freelance marketplace I founded, I owned the full hiring-to-payment workflow: posting a job, quotes, shortlists, checkpoints, messaging, escrow, and payout. Talking to clients and freelancers every week shaped the specs directly. Clients didn't want to fund a whole job up front, so we added quotes and checkpoint-based releases. Many freelancers had no crypto and couldn't get paid, so I added ACH payouts through Coinflow. Developer clients wanted payment tied to the work itself, so I built a GitHub app and browser extension that paid the developer automatically when a linked pull request closed.

The key tradeoff with my 7-person team was what lived on-chain versus in our database [CONFIRM]. We kept only the money on-chain (escrow, disputes, vote-to-cancel) so funds were provably safe, and kept quotes, shortlists, and messaging in Postgres so we could change those flows quickly as feedback came in. That kept the contract small and the product fast to iterate.

The result: 55 clients funded 264 escrowed jobs on mainnet, with about 3,000 transactions and 574 referral accounts, and the PR-linked payouts removed the manual approve-and-pay step for developer jobs [ADD: any time-to-payment or dispute-rate number]. We also won $30K at Solana's Grizzlython.
