# Building Domain Intelligence Loop: How SaaS Thrives in AI

**Hardik Tiwari** · 31 August 2026

Originally published on [Medium](https://medium.com/@tiwari.hardik36/building-domain-intelligence-loop-how-saas-thrives-in-ai-64326d14a9aa). Also on [LinkedIn](https://www.linkedin.com/pulse/own-domain-intelligence-how-saas-thrives-ai-hardik-tiwari--y76ic/). Post one of a series.

---

General models have gotten very intelligent — better than an average human — scoring perfect 42/42s at the International Mathematical Olympiad. However, they still perform poorly on real domain work. [APEX-Accounting](https://arxiv.org/abs/2607.27189), a Ramp × Mercor benchmark, puts frontier agents inside realistic close environments: the best model scores 56.4% on expert-written criteria, and 58% of the 160 tasks were never fully solved by any model. Pass^8 is the bar that matters — right on all eight runs, the standard an accountant meets every time they close your books. The best model today: 2.6%.

Which is why the SaaSpocalypse talk is overblown — anyone who has built software knows it. No one is vibe-coding a payroll engine that has to be right in fifty states, or a general ledger a public company closes its books on.

For the last 2 decades, SaaS has been encoding intelligence. We took what experts knew (the rules, the workflows, the edge cases) and froze them into code. Every feature was human judgment made deterministic: reliable, auditable, and completely bounded by what someone had written down.

Create the invoice. Apply the tax. Route the approval. Every workflow encoded to work for human experts.

Then general models arrived, and the deal seemed to flip. Why encode intelligence when you can rent it? Wrap a frontier API, write a skill, ship an agent. The model already "knows" so much. Your job, the argument went, is orchestration.

## The three eras

**Era 1: encoded intelligence.** The era above — human judgment frozen into code, one action at a time.

**Era 2: task intelligence.** Most companies have spent the last two years shipping AI copilots — skill after skill, one per task. Agents chain actions into tasks. Real progress — but a human still defines each task, writes the skill, and enumerates the edge cases. Encoding moved from code to prompts. When reality drifts, the skill does not know. You ship another document. The world keeps moving. You are still encoding; you just changed the file format. Era 2 is a better Era 1. It is not the destination.

**Era 3: domain intelligence.** Stop encoding. Start training via reinforcement learning. In accounting, the books balance; reconciliations close; accruals reverse when they should. You score outcomes in a world the model can act in, then update the policy when the score is wrong. The intelligence moves out of the prompt and into the weights, and the model starts to generalize beyond what you encoded, because it is learning the domain, not a script.

Accounting is the example, not the thesis — the same shift is coming for sales, support, legal, logistics, and HR. It lands first where feedback is loud; softer domains still need evals, so you have to invent a grade the world can give. In support, "sounds helpful" is not an eval. Whether the ticket stays closed under the real policy is.

## Four assets, one flywheel to Domain Intelligence

To build domain intelligence, you need 4 tools. The idea is to build the domain and rent the general intelligence.

1. **Your worlds:** environments you build that mimic the real work — your customers' attributes, the tools they touch, the scenarios they hit. In APEX-Accounting, each world is a synthetic company with its own accounting system, plus the spreadsheets, PDFs, and files real work runs on. Build one: a synthetic environment that mirrors your customers' real work, in the vertical you already know best.

2. **Evals:** golden tasks and rubrics written by people who do the job, with binary criteria an expert would sign — books balance, ticket stays closed, policy applied, nothing invented. Golden tasks, binary criteria, one domain expert setting the bar.

3. **An RL loop:** a trainer that runs the model against those evals, scores the trajectories, and updates the policy. Rent the base model and the trainer — [verl](https://github.com/volcengine/verl), [OpenRLHF](https://github.com/OpenRLHF/OpenRLHF), and [TRL GRPO](https://github.com/huggingface/trl) are all available. GRPO on a strong open-weight model is enough to start.

4. **A harness:** the scaffolding the agent runs inside — tools, retries, context, verification. On my personal experiment with APEX-Accounting tasks, moving to a custom harness drove 20-point gains, taking Opus 5 + a verifier from 56% to 76% on the paper's own Criteria@3. More on that in the next post.

## This is the SaaS defense and offense

**The defense:** general frontier models are trained on public data. Your world data, your evals, and your RL tuning are not public. So a general agent can be brilliant in general and still lose to your model inside your domain. Customers don't churn to a horizontal agent or model that can just call your product's MCPs. Instead customers stick to your product because it has all the context, domain and is always reliable.

**The offense:** you commoditize the model dependency. When the intelligence lives in your loop — the worlds, the evals, the rubric — the model underneath becomes swappable. Open-weight or closed, you have the controls: cost, latency, compliance, because the domain knowledge is yours, and general intelligence becomes swappable. The datasets, evals, and RL infra that keep general models out of your core also free you from any single one of them.

## The moat is the domain understanding — world and evals

SaaS encoded the work. Skills taught models to execute it. Domain intelligence teaches them to understand it. The moat is not the model, not the prompt. The moat is the world: the trajectories that only you have, the evals that only your experts can write, the reward that only your product can score.

This is post one of a series. Next up, one post per asset: how to build your worlds, write evals an expert would sign, stand up the RL loop, and tune the harness — including the 20-point harness experiment. Reach out if you want to chat, explore together.

---

**Further reading:** [APEX-Accounting paper](https://arxiv.org/abs/2607.27189) · [Ramp Labs](https://labs.ramp.com/apex-accounting) · [leaderboard](https://www.mercor.com/apex/apex-accounting-leaderboard/)

**Credits:** Sanchit Matta, Abhinav Gokari, Harsh Vaidya, and Robert Vis for reviewing.
