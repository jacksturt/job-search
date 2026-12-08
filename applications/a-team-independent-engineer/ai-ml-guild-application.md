# A.Team AI/ML Guild application

Placeholders in [BRACKETS] need a real number or detail from Jack before submitting.

---

## 1. Professional bio (3-5 sentences, for the directory)

I'm a full-stack and AI platform engineer and two-time founder/CTO with seven years of building for early-stage teams. Most recently, as lead engineer at Coordinator, I fine-tuned LLMs on H100s and served them quantized on vLLM, built a vision-language pipeline that reads football formations at the snap, and shipped production voice messaging. Before that I founded Ralli, a real-time social sports betting platform, and Lancer, a Solana freelance marketplace that won $30K at Grizzlython. I started out at AWS and Applied Intuition, and I work best embedded in a small team: scoping with founders, picking the simplest thing that works, and shipping it.

---

## 2. Why are you a great fit for the AI/ML Guild? What excites you about joining?

I work across the whole AI stack, from the GPU up to the product. At Coordinator I owned the full loop: data prep and fine-tuning on H100s, quantized vLLM serving, a feedback loop that turned user corrections into retraining data, and the app features that put those models in front of users. I've also built vision-language pipelines (Qwen3-VL, Cosmos-Reason2) and voice (STT/TTS), and earlier in my career I wrote robotics and ML code in C++ down to CUDA. That range means I can take a client from "we want AI in this product" to a model that's running in production and paying its way.

What excites me about the guild is the people. Most of my AI work has happened on small founding teams where I was the only one going deep on models and inference, so I've learned a lot by trial and error. I'd love to learn from engineers who have gone further in areas I've only touched: evals at scale, RAG and agent architectures in production, training infrastructure beyond a single cluster, and the corners of the field that move faster than any one person can track. AI changes every few months, and the best way I know to keep up is to learn alongside people building with it every day. I'd also like to trade notes on the questions we all face: when to fine-tune and when to prompt, when to self-host and when to call an API, and how to evaluate any of it honestly.

---

## 3. How might you positively impact or contribute to this guild?

I'd bring the practical side of shipping AI for small teams on small budgets. I can share concrete playbooks from real projects: setting up a fine-tune-and-serve pipeline on rented GPUs, quantizing for vLLM, building a retraining loop from user feedback, and deciding when a hosted API beats self-hosting (I prototyped a self-hosted Whisper pipeline at Coordinator, then shipped voice on a hosted API because it was the better trade for that team). I'm happy to run a session or write up one of these, review other members' architectures, and pair on scoping AI work for A.Team clients. As a two-time founder, I can also help translate between what a model can do and what a founder needs to hear when scoping and pricing the work.

I also love teaching, and I've done a lot of it. As Head of Special Projects at Turbin3, I taught engineers through project-based courses (Builders 101 and Advanced Solana), gave guest lectures at MIT, USC, and Deree College in Athens, and ran an Elites cohort where I trained the top students in the skills of a founding team. That cohort went on to become Ralli's engineering team. Watching engineers go from learning the basics to shipping production software together is one of the best things I've been part of. I'd love to bring that same energy to the guild: presenting at the monthly sessions, sharing what I've learned shipping AI in production, and helping other members upskill in fine-tuning, inference, and model serving.

---

## 4. Brag: one notable win or highlight in AI/ML

**Current version: the Coordinator app store**

My favorite win is the app store I built at Coordinator, an AI sports-coaching product. It started as a Go data gateway that let third-party apps read a team's data through scoped, revocable tokens, and it grew into a full app store with a template registry and per-app data storage. What made it unique was that users didn't just install apps, they could edit them. Anyone could take an app from the store and reshape it for their own program, and a 3-way merge meant they kept their changes when the original author shipped an update. Users wanted it badly. I literally had people walk up to me at the gym asking when they could get access. It was also the project that pulled everything I do together. On the AI side, the AI wasn't just answering questions in a chat box: it could make real edits to your copy of an app, customizing it for you and your clients. On the product side, I built the front end and the experience that made it something people wanted to use. It was a full product, end to end, and one of the most fun things I've built.

**Previous primary option: fine-tuning pipeline at Coordinator**

At Coordinator I built a multi-sport LLM fine-tuning pipeline on H100s, with quantized serving on vLLM and a feedback loop: when users corrected the model's output, those corrections fed back into the next training run. The result was a model that got better at the client's specific domain with every cycle, served on hardware we controlled, at [ADD: cost or latency compared with the hosted model it replaced, e.g. "a fraction of the per-call cost"]. [ADD: one quality number if you have it, e.g. accuracy before vs. after, or how many retraining cycles ran.]

**Alternate option: at-the-snap formation detection**

I built a video and vision-language pipeline (Qwen3-VL, Cosmos-Reason2) that looks at football film and identifies the offensive formation at the moment of the snap, turning raw video into structured data coaches can use. [ADD: accuracy, clips processed, or turnaround time.]

---

## 5. Loom video script (1-2 minutes, about 230 words)

Talk, don't read: use these as bullet prompts. Screen-share the COORDINATOR demo for 20-30 seconds if you can; showing beats telling.

> **[0:00 – Intro]**
> Hi, I'm Jack Sturtevant. I'm a full-stack and AI platform engineer, and I've spent the last seven years building products for early-stage teams, usually as the first or most senior engineer. I've been a founder/CTO twice, and I started out at AWS and Applied Intuition.
>
> **[0:20 – Recent AI work]**
> Most recently I was lead engineer at Coordinator, a sports tech startup. I built the AI side end to end: fine-tuning LLMs on H100s, serving them quantized on vLLM, and a feedback loop where user corrections became training data for the next run. I also built a vision-language pipeline that reads football formations at the snap, and shipped voice messaging to production.
>
> **[0:45 – Optional: quick demo]**
> *(Share screen.)* Here's a quick look at [what you're showing]...
>
> **[1:10 – How I work]**
> What I'm good at is taking a team from "we want AI in this" to something running in production. That means making the unglamorous calls: when to fine-tune versus prompt, when to self-host versus use an API, and how to actually measure whether it's working.
>
> **[1:30 – Why the guild]**
> I'm excited about the guild because most of my AI work has been on small teams where I was the only one going deep on models. I'd love to share what I've learned shipping on startup budgets, and learn from people solving the same problems. Thanks for watching.

---

## Before submitting

- Fill the [ADD] placeholders in the brag (a number makes it much stronger), or drop the bracketed sentence.
- The form has no character limits.
