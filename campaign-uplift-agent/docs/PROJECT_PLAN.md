# Campaign Uplift Agent: Detailed Project Plan (v1, v2, v3)

*Public portfolio project #1 in `beyondcognition/ai-engineer-portfolio`. Written 13 Dec 2026. Replaces the existing "Campaign Uplift Agent" entry when v1 is done.*

---

## 0. How to use this document

- Read sections 1–4 once. They set the rules that every later step depends on.
- Work through section 5 (v1) one build item at a time. Each item has: **why it exists, concepts to learn first, steps, files, definition of done, pitfalls, and an interview question** you should be able to answer once it's finished.
- Don't start an item until the previous one's definition of done is met and reviewed.
- Keep a running `WHAT_BROKE.md` from day one. Every bug, wrong assumption or dead end gets one line with the date. It becomes the "what broke" README section that your repo's definition of done requires.
- Tag your own claims in notes the same way: [Certain], [Likely], [Guessing].

---

## 1. The project in one page

**Use case (README line 1):**
> Decide who *not* to send a marketing campaign to, without losing more than X% of the extra responses the campaign creates.

**Why this framing:** most campaign tools rank customers by *response* ("who is likely to buy"). That wastes money on people who would have bought anyway and can annoy people who react badly to being contacted. Uplift ranks customers by the *difference the campaign makes*. The product turns that into a send list that a human planner can question, override and audit.

**Who uses it:** a campaign planner. They don't read code or models. They ask questions like "Why are we dropping 8,000 customers?", "What if I allow 3% loss instead of 2%?", or "Who are the people we're excluding?"

**What it produces each run:**
1. A recommended send list (which cohorts or customers to include).
2. The expected trade-off: sends saved vs. incremental responses lost, with intervals.
3. An agent that explains and stress-tests that recommendation in plain language.
4. A decision log of what was recommended, what the planner chose, and why.

**Versions at a glance:**

| Version | Decision engine | Main new skill shown | Target |
|---|---|---|---|
| v1 | Fixed cohorts + shrunk uplift | Explainable agent, typed tools, evals, deploy | Ship first, end to end |
| v2 | Customer-level uplift model + Qini curve | Causal ML, model evaluation, regression tests | Upgrade the engine only |
| v3 | Contextual bandit + multiple treatments | Adaptive policies, simulation, production hardening | Roadmap / stretch |

---

## 2. Working mode and tooling

- **You write the code** in Claude Code inside VS Code. Claude (this project) designs, explains, and reviews like a hiring-bar interviewer.
- **Branch:** `feat/campaign-uplift-v1`. `main` keeps the old entry until v1 is complete.
- **Python:** 3.11 or 3.12 in a virtual environment. Keep a `requirements.txt` (or `pyproject.toml`) pinned once things work.
- **`CLAUDE.md` in `campaign-uplift-agent/`:**
  ```
  I am learning. Do not write analysis or core logic for me.
  - Explain concepts and review my code when asked.
  - You may write boilerplate only: config files, .gitignore, test skeletons.
  - When I am stuck, give a hint first, then a snippet only if I ask again.
  - Never commit data files. Never push without my explicit ask.
  ```
- **Commit rhythm:** one commit per finished build item, with a message that names the item ("item 2: cohort assignment from YAML").
- **Review loop:** when an item's definition of done passes, paste the key code + test output into the project thread for review before moving on.

---

## 3. Principles that hold across every version

1. **The data contract comes from the use case, not from a dataset.** One binary treatment, one binary outcome where `1` always means the desired event. Every dataset fits in through an adapter.
2. **The LLM never computes a number.** All numbers come from the analytics core via typed tools. The agent only chooses tools and explains their output. This is the single most important design rule and the one interviewers remember.
3. **Every uplift is quoted with its interval.** If the interval crosses zero, the answer says "not distinguishable from zero."
4. **Evaluate on data the method never saw.** Known true uplift (synthetic) or held-out data. Never report uplift on the data you fitted.
5. **No raw data in git.** Runtime loaders, `.gitignore` for `data/raw/` and `*.csv`, generic readable feature names (tenure band, spend band, channel).
6. **Each version replaces one layer, not the product.** Data contract, tools, agent, decision log, evals and deployment carry forward from v1 to v3.
7. **Config over code for business rules.** Cohort rules, loss limits and exploration share live in YAML so a planner-facing change never needs a code change.

---

## 4. Data

### 4.1 Datasets and roles

| Role | Dataset | How it's used |
|---|---|---|
| **Main** | Hillstrom MineThatData email challenge (64,000 customers, 2008) | Womens E-Mail vs No E-Mail; outcome `visit`; `conversion` reported as a secondary metric |
| **Stress test** | Orange telecom churn-uplift (OpenML 45580) | The honest "hard case" README section. Adapter flips `y` to `retained = 1 − churn` |
| **Validation bench** | Synthetic generator you write | Known per-row true uplift, so evals can prove the method recovers the truth |
| **Optional later** | X5 RetailHero or Lenta (SMS campaigns) | Bigger, more realistic. Check feature readability before committing. Not in v1 |

### 4.2 Canonical data contract (v1)

| Column | Type | Rule |
|---|---|---|
| `unit_id` | string | unique, not null |
| `treatment` | int | exactly {0, 1}, no nulls |
| `outcome` | int | exactly {0, 1}, no nulls, **1 = desired event** |
| `secondary_outcome` | int, optional | same rules; e.g. Hillstrom `conversion` |
| feature columns | numeric or category | named in a config list; no target leakage |
| `dataset_version` | string | stamped by the adapter (name + load date or hash) |

The validator must fail loudly (raise) on any violation. "Binary" means exactly {0, 1} with no nulls. Remember that pandas `nunique()` ignores NaN, so it is not a sufficient check.

### 4.3 Orange result (done, 13 Dec 2026)

- 11,896 rows, 180 columns (including `t` and `y`); treatment = `t`, target = `y` (1 = churn).
- Control 2,886 (24%), treated 9,010 (76%).
- Churn: control 3.64%, treated 3.36%.
- Uplift −0.28pp, 95% CI [−1.05, +0.50]pp, so not distinguishable from zero.
- Lesson recorded: with a rare outcome, the smaller arm (control) drives most of the uncertainty. Doubling control tightens the interval far more than doubling treated.

**README paragraph (keep as is):**
> On the Orange telecom churn-uplift dataset (11,896 customers, 24% control), the campaign's effect on churn is −0.28pp with a 95% interval of [−1.05, +0.50]pp. The data can't distinguish the campaign from no effect, so no uplift model can be expected to rank customers reliably here. That's why Orange is the stress test, not the main dataset.

### 4.4 Statistics you'll reuse everywhere

**Uplift and its 95% confidence interval (normal approximation):**
- uplift = p_t − p_c
- SE = √( p_t(1−p_t)/n_t + p_c(1−p_c)/n_c )
- CI = uplift ± 1.96 × SE (use 1.645 for 90%)
- Unreliable when an arm has fewer than roughly 5–10 outcome events. That's where shrinkage takes over.

**Sample size rule of thumb:** for a ±1pp half-width at a 3.5% base rate, a cohort needs about 6,900 customers with 25% control, but about 14,400 with 10% control. A small control group limits how many cohorts you can measure.

**Confidence vs credible interval:** a 95% *confidence* interval (frequentist) means the procedure captures the true value in 95% of repeated experiments. A 90% *credible* interval (Bayesian, used with shrinkage) means there's a 90% probability the true value is in this range, given the prior and data. Be able to say this in one sentence.

---

## 5. Version 1: cohort optimizer + explainable agent

### 5.1 Goal and definition of done (from the repo README)

v1 is done when all of these are true:
- [ ] Working demo: the agent answers planner questions end to end.
- [ ] Eval set with results printed in the README (three tiers, section 5.4).
- [ ] Deployed on GCP (Cloud Run) with a dated cost and latency note.
- [ ] "What broke" section from `WHAT_BROKE.md`.
- [ ] Clean setup instructions that work on a fresh machine.

### 5.2 v1 flow

```mermaid
flowchart TD
  A[Raw dataset<br/>Hillstrom / Orange / Synthetic] --> B[Adapter maps to canonical schema]
  B --> C{Schema valid?}
  C -- no --> X[Fail loudly, stop]
  C -- yes --> D[Assign fixed cohorts<br/>rules from cohorts.yaml]
  D --> E[Per-cohort uplift<br/>treated rate minus control rate]
  E --> F[Shrink small cohorts<br/>+ 90% credible interval]
  F --> G[Optimizer: exclude lowest-uplift cohorts<br/>until incremental loss hits the limit]
  G --> H[Add exploration share<br/>5-10% of excluded still get the offer]
  H --> I[Recommended send list + scenario_id]
  I --> J[Planner asks agent:<br/>why / what-if / who to target]
  J --> K[Agent calls tools only<br/>never does the maths itself]
  K --> L[Answer with numbers + intervals]
  L --> M{Planner decision}
  M -- what-if --> J
  M -- approve / override --> N[Decision log<br/>recommendation, choice, reason]
  N --> O[Campaign runs, outcome window passes]
  O --> P[New outcomes appended to data]
  P --> D
```

### 5.3 Build items

---

#### Item 0: Data check (Orange ✅, Hillstrom next)

**Why:** confirm the files match what we think they contain before any design depends on them.

**Concepts:** two-proportion confidence interval; randomised control; Simpson's paradox (an overall effect can hide opposite subgroup effects).

**Steps (Hillstrom):**
1. Try `pip install scikit-uplift` and `from sklift.datasets import fetch_hillstrom`. If installation fails, stop after 10 minutes and load the raw CSV from the MineThatData challenge page with pandas.
2. Table per arm (`Mens E-Mail`, `Womens E-Mail`, `No E-Mail`): n, visit rate, conversion rate.
3. Visit uplift of Womens E-Mail vs No E-Mail overall, using `uplift_ci`.
4. Same uplift split by buyer type: `mens=1 & womens=0`, `womens=1 & mens=0`, and `both=1`. Handle the overlap group explicitly.
5. One line: does the split support Womens E-Mail for v1 (strong for women's buyers, weak or zero for men's-only buyers)?

**Files:** `notebooks/01_data_recon.ipynb`.

**Done when:** the table and split, each with 95% intervals, are posted for review.

**Pitfalls:** double-counting customers who bought both; reporting conversion uplift without noticing how wide its interval is; using Mens E-Mail because its overall lift is bigger (it's a weaker segmentation story).

**Interview question:** "Why didn't you use all three arms and all three outcomes?"

---

#### Item 1: Data contract + synthetic generator

**Why:** every later layer needs data with a **known true uplift** to be tested against. Real data has no counterfactual, so you can never check whether an uplift estimate is right on it.

**Concepts:** potential outcomes (Y(1), Y(0)); individual treatment effect; why randomisation makes the average difference unbiased; schema validation (pandera or pydantic).

**Steps:**
1. Write `data/contract.py`: the column spec from section 4.2 and a `validate(df)` function that raises on any violation.
2. Write `data/adapters/synthetic.py` with `generate(n=50_000, control_share=0.25, seed=42)`:
   - 6 readable features, e.g. `tenure_band`, `spend_band`, `channel`, `region_type`, `is_new`, `recency_months`.
   - A baseline response probability that depends on features.
   - A **true uplift per row** that depends on features, including one segment with **negative** true uplift (sleeping dogs) and one with near-zero uplift.
   - Random treatment assignment at `control_share`.
   - Outcome drawn from baseline + uplift × treatment.
   - Keep `true_uplift` as a column that is **dropped before the core sees the data**. Only evals may read it.
3. Write `tests/test_synthetic.py`: generated data passes `validate`; the negative segment's observed uplift is below zero; the average observed uplift is within its interval of the average true uplift.

**Files:** `data/contract.py`, `data/adapters/synthetic.py`, `tests/test_synthetic.py`.

**Done when:** `pytest` passes, with a fixed seed so results are reproducible.

**Pitfalls:** letting probabilities go below 0 or above 1 (clip them); leaking `true_uplift` into the features; a negative segment so small that its interval always crosses zero (make it big enough to detect).

**Interview question:** "How do you know your uplift estimator is correct, given that you can never observe both outcomes for one customer?"

---

#### Item 2: Cohort assignment

**Why:** cohorts are the unit of decision in v1. They must be stable (same definition every run) so you can track them over time and planners can trust them.

**Concepts:** mutually exclusive, exhaustive segmentation; config-driven rules; why the number of cohorts is limited by control size.

**Steps:**
1. Write `configs/cohorts.yaml`: an ordered list of named rules, e.g. `name: new_low_spend_online`, `rule: "is_new == 1 and spend_band == 'low' and channel == 'web'"`, plus a final catch-all.
2. Write `core/cohorts.py` with `assign(df, config) -> df` that adds `cohort_id` and `cohort_name`. The first matching rule wins.
3. Print a size table per cohort, with treated and control counts.
4. Use the sample-size rule (section 4.4) to check that each cohort has enough control customers. Merge cohorts that don't.

**Files:** `configs/cohorts.yaml`, `core/cohorts.py`, `tests/test_cohorts.py`.

**Done when:** every row is in exactly one cohort (test it), rules live only in YAML, and no cohort has fewer than a minimum number of control rows you choose and justify.

**Pitfalls:** overlapping rules that silently assign by order; 50 tiny cohorts whose intervals all cross zero; rules written with column names specific to one dataset (use contract feature names).

**Interview question:** "Why fixed cohorts in v1 rather than discovering them from data?"

---

#### Item 3: Uplift with shrinkage and intervals

**Why:** small cohorts give extreme, noisy uplift estimates. Shrinkage pulls them towards the overall average in proportion to how little data they have, which stops the optimizer from excluding a cohort on pure noise.

**Concepts:** empirical Bayes; Beta–Binomial model; prior strength as "pseudo-customers"; credible intervals; bias–variance trade-off.

**Steps:**
1. `core/uplift.py`: per cohort, compute raw response rates in each arm, raw uplift and the 95% CI (`uplift_ci`).
2. Shrinkage: for each arm, fit a Beta prior from the spread of rates across cohorts (method of moments is fine), then compute each cohort's posterior Beta for treated and control.
3. Uplift posterior: draw samples (e.g. 10,000) from both posteriors, take the difference, and report the mean and the 5th/95th percentiles as a 90% credible interval.
4. Output a table: cohort, n_t, n_c, raw uplift, raw CI, shrunk uplift, credible interval, `prob_uplift_positive`.

**Files:** `core/uplift.py`, `tests/test_uplift.py`.

**Done when:** on synthetic data, the true cohort uplift lies inside the credible interval for at least 90% of cohorts, and the mean absolute error with shrinkage is lower than without it for the smallest cohorts. Both numbers are printed.

**Pitfalls:** fitting the prior on all data and then evaluating on the same data (acceptable here, but say so); priors so strong that every cohort looks average; forgetting that uplift can be negative.

**Interview question:** "What does shrinkage do, and when would it hurt you?"

---

#### Item 4: Simulator + optimizer

**Why:** this turns uplift into a decision: which cohorts to drop, and what it costs.

**Concepts:** incremental responses = uplift × number sent; constrained optimisation (greedy ranking is enough here); exploration vs exploitation; scenario reproducibility.

**Steps:**
1. `core/simulator.py`: `simulate(uplift_table, excluded_cohorts, exploration_share) -> ScenarioResult` with sends, sends saved, expected incremental responses kept and lost, and intervals (propagate via the posterior samples).
2. `core/optimizer.py`: rank cohorts by shrunk uplift (or by `prob_uplift_positive`), exclude from the bottom until incremental loss would exceed `max_loss`, then apply exploration (5–10% of excluded customers are still sent, chosen at random with a fixed seed).
3. Every result gets a `scenario_id` (hash of inputs + dataset version) so the same inputs always give the same ID.
4. `configs/policy.yaml`: `max_loss: 0.02`, `exploration_share: 0.05`.

**Files:** `core/simulator.py`, `core/optimizer.py`, `configs/policy.yaml`, `tests/test_optimizer.py`.

**Done when:** `run_scenario(max_loss=0.02)` returns sends saved and responses lost, the loss never exceeds 2% in tests, cohorts with negative uplift are always excluded first, and the same inputs give the same `scenario_id`.

**Pitfalls:** measuring loss as a share of *total* responses instead of *incremental* responses (they differ hugely); forgetting that excluding a negative-uplift cohort *gains* responses; non-reproducible random exploration.

**Interview question:** "Why keep sending to 5% of customers you've decided to exclude?"

---

#### Item 5: Hillstrom (and Orange) adapters

**Why:** proves the core is dataset-agnostic, which is the whole point of the contract.

**Steps:**
1. `data/adapters/hillstrom.py`: download at runtime, keep Womens E-Mail and No E-Mail, map to the contract (`treatment`, `outcome = visit`, `secondary_outcome = conversion`), build readable features, stamp `dataset_version`.
2. `data/adapters/orange.py`: load via OpenML, `treatment = t`, `outcome = 1 − y` (retained), stamp version.
3. A Hillstrom cohort config (`configs/cohorts_hillstrom.yaml`) using Hillstrom's readable features.
4. One entry point: `python -m pipeline --dataset hillstrom` runs items 2–4.

**Done when:** switching dataset changes config only, not code, and the pipeline runs on synthetic, Hillstrom and Orange.

**Pitfalls:** committing the CSV; adapter-specific logic leaking into `core/`; forgetting to flip Orange's outcome.

**Interview question:** "How would you plug in your company's real data?"

---

#### Item 6: Tool layer

**Why:** tools are the contract between the deterministic core and the LLM. Good tool design decides whether the agent behaves well.

**Concepts:** function calling; pydantic input/output models; tool descriptions as prompts; idempotent, side-effect-free reads vs. logged writes.

**Tools (v1):**

| Tool | Input | Output | Side effects |
|---|---|---|---|
| `list_cohorts` | none | cohorts with size, shrunk uplift, interval | none |
| `explain_cohort` | `cohort_id` | rule, sizes, rates per arm, uplift, interval, rank, included or not | none |
| `run_scenario` | `max_loss`, `exploration_share`, `force_include`, `force_exclude` | `ScenarioResult` with `scenario_id` | caches result |
| `compare_scenarios` | two `scenario_id`s | differences in sends, responses lost, cohorts changed | none |
| `log_decision` | `scenario_id`, `decision`, `reason`, `planner` | confirmation | appends to decision log |

**Steps:** write `tools/schemas.py` (pydantic models) and `tools/tools.py` (thin wrappers over `core/`). Every output includes `scenario_id` (where relevant) and `dataset_version`. Write a one-paragraph description per tool, because the model reads it.

**Done when:** each tool has unit tests, invalid inputs (e.g. `max_loss = 5`) are rejected with a clear message, and no tool does more than one job.

**Pitfalls:** one giant `do_everything` tool; returning free text instead of structured data; tools that recompute everything on every call (cache by `scenario_id`).

**Interview question:** "How did you design tools so the model picks the right one?"

---

#### Item 7: Agent (Google ADK + Gemini)

**Why:** the agent is the planner-facing product and the main AI-engineering signal.

**Concepts:** agent loop (model → tool call → result → model); system prompt design; context management; failure handling (tool errors, out-of-scope questions); why one agent, not several.

**Steps:**
1. Check the current `google-adk` version on its GitHub releases page the day you install. It changes fast.
2. `agent/agent.py`: one agent, the five tools, Gemini Flash-class model through Vertex AI on a **personal** GCP project.
3. `agent/prompt.md`, system prompt rules:
   - Use tools for every number; never calculate.
   - Always quote the interval; say "not distinguishable from zero" when it crosses zero.
   - Name the `scenario_id` when describing a recommendation.
   - Refuse questions outside campaign targeting.
   - If a tool fails, say so; don't make up a result.
4. Try 10 planner questions locally (`adk web` or a small script), e.g. "Why are we dropping cohort 4?", "What if we allow 3% loss?", "Which cohorts react negatively?", "Compare today's plan with no exploration."

**Done when:** all 10 questions are answered with correct tool calls, every number in every answer appears in that turn's tool outputs, and an out-of-scope question is refused.

**Pitfalls:** the model rounding or recombining numbers (your grounding eval will catch this); prompt rules that contradict each other; leaking API keys into the repo (use environment variables and Secret Manager).

**Interview question:** "Why one agent rather than a multi-agent system?"

---

#### Item 8: Decision log + feedback loop

**Why:** without a record of what was recommended and what the planner chose, you can't measure the product's value or attribute results.

**Steps:**
1. `core/decision_log.py`: append-only storage (SQLite or parquet locally; BigQuery in v3) with `scenario_id`, recommendation, decision (approve / override), overrides, reason, planner, timestamp.
2. `core/feedback.py`: append a batch of new outcomes (simulated from the synthetic generator), rerun items 3–4, and show how cohort numbers changed.

**Done when:** an approve and an override are stored and retrievable, and rerunning after appending outcomes changes at least one cohort's estimate.

**Pitfalls:** allowing log rows to be edited; not storing *why* a planner overrode.

**Interview question:** "How does the system learn from what happened?"

---

#### Item 9: Evals

**Why:** your repo's definition of done needs eval results in the README, and evals are the skill most junior AI engineers can't show.

**Tier A: method correctness (no LLM, runs in CI)**
- Coverage: share of cohorts whose true uplift lies in the credible interval (target ≥ 90%).
- Error: mean absolute error of shrunk vs raw uplift, especially on small cohorts.
- Policy check: the optimizer's chosen plan vs the plan you'd choose knowing true uplift (responses lost, sends saved).

**Tier B: grounding (automatic, uses agent transcripts)**
- Extract every number from an answer; check each appears (allowing rounding) in that turn's tool outputs.
- Check every uplift mention has an interval.
- Report: % of answers fully grounded.

**Tier C: behaviour (golden set, ~30 questions)**
- Write `evals/golden.yaml`: question, expected tool(s), key facts the answer must contain, and whether it should be refused.
- Score tool-choice accuracy automatically.
- LLM-as-judge with a short rubric (correctness, states uncertainty, clarity for a non-technical planner; 1–5 each). Validate the judge on 10 answers you score by hand first.

**Also log per turn:** tokens in/out, latency, estimated cost.

**Files:** `evals/run_tier_a.py`, `evals/run_tier_b.py`, `evals/run_tier_c.py`, `evals/golden.yaml`, `evals/results/`.

**Done when:** one command runs all three tiers and writes a results table that you paste into the README.

**Pitfalls:** an LLM judge you never checked against your own judgement; golden questions that only test the easy path; evaluating on the same synthetic seed you developed on (use a fresh seed).

**Interview question:** "How do you evaluate an agent whose answers are free text?"

---

#### Item 10: Serving + deployment

**Why:** "it runs on my laptop" doesn't count. Cloud Run deployment with a cost note is part of done.

**Steps:**
1. `api/main.py` (FastAPI): `POST /chat`, `POST /scenario`, `POST /decision`, `GET /health`.
2. `Dockerfile`: slim Python base, non-root user, pinned dependencies, no data or secrets in the image.
3. Run locally with `docker run`; then deploy to Cloud Run on your **personal** GCP project with min instances = 0 (no 24/7 billing).
4. Optional small Streamlit chat for the demo.
5. Measure: p50/p95 latency per `/chat` call, cost per 100 questions. Write the dated note in the README.

**Done when:** a live URL answers a planner question, and the README has setup steps that work on a fresh machine plus the cost/latency note.

**Pitfalls:** secrets in the image or repo; leaving the service public without any limit; forgetting to set min instances to 0.

**Interview question:** "What would you change to serve 1,000 planners?"

---

### 5.4 v1 README structure

1. One-line use case.
2. Demo GIF + live URL.
3. Architecture diagram (the Mermaid flow).
4. Datasets and why (including the Orange hard-case paragraph).
5. Eval results (three tiers).
6. Cost and latency note (dated).
7. What broke.
8. Setup.
9. Roadmap (v2, v3).

### 5.5 Deliberately out of v1

BigQuery store (local parquet first), a UI beyond FastAPI docs + small Streamlit chat, multiple agents, multiple treatments, customer-level models.

---

## 6. Version 2: customer-level uplift model

**What changes:** only the uplift engine in the core. Cohorts become the *explanation* of the model rather than the model.

**Why:** cohorts give every customer in a group the same decision, even if one has +6% uplift and another −2%. A model scores each customer, finds sleeping dogs inside otherwise decent cohorts, and gives a principled cutoff (the Qini peak) instead of a fixed loss threshold.

**Concepts:** meta-learners (T-, S-, X-learner); uplift trees and causal forests; Qini and uplift curves; AUUC; uplift calibration by decile; train/validation/test discipline for causal models.

**Steps:**
1. Train/test split stratified by treatment; never touch the test set until the end.
2. **T-learner baseline:** two classifiers (treated, control), uplift = difference of predicted probabilities.
3. Compare one stronger method: uplift tree / causal forest (`causalml`, `scikit-uplift` or `econml`; check versions and installability first).
4. Plot the Qini curve on test data; find the peak (optimal number to send) and compare with the budget constraint.
5. Bin predicted uplift into deciles; check calibration (predicted vs observed uplift per decile, with intervals).
6. New tools: `get_qini_curve`, `explain_decile(d)`, `score_segment(filters)`. The agent now talks in deciles ("this customer is in the bottom uplift decile").
7. Regression test: v2 ships only if it beats the v1 cohort policy on the same test split.

**Done when:** Qini on held-out data beats v1; on synthetic data, per-customer uplift error is lower than v1's cohort estimate; README has a v1-vs-v2 comparison table.

**Pitfalls:** reporting Qini on training data; tuning on the test set; a model that's better on average but badly miscalibrated in the bottom decile.

**Interview questions:** "What's a T-learner's main weakness?" "How do you choose how many customers to send to?"

---

## 7. Version 3: learning loop and multiple treatments

**What changes:** the decision policy becomes adaptive, and the system chooses between more than one treatment.

**Concepts:** multi-armed and contextual bandits; Thompson sampling; regret; off-policy evaluation (basic); multi-treatment uplift.

**Steps:**
1. **Thompson sampling** replaces the fixed exploration share: sample uplift from each cohort's or decile's posterior and send where the sampled uplift is positive. Exploration then focuses where uncertainty is highest.
2. **Simulated live loop:** replay synthetic data (and Hillstrom in batches) week by week; track cumulative regret against v1 (fixed exploration) and v2 (static model).
3. **Multiple treatments:** for each customer, choose Mens E-Mail, Womens E-Mail or nothing (Hillstrom already has all three arms).
4. **Production hardening:** BigQuery adapter, Cloud Logging and Cloud Trace, scheduled weekly reruns (Cloud Scheduler), a cost dashboard, basic auth on the API.

**Done when:** the simulated loop shows lower cumulative regret than fixed exploration, and the agent can explain why a customer got a particular arm.

**Pitfalls:** evaluating a bandit on the same logged data it learned from; ignoring the contact-frequency rules a real business has.

**Interview question:** "How is your explore-and-relearn loop a bandit, and why does that matter?"

---

## 8. Risks

| Risk | Why it matters | Mitigation |
|---|---|---|
| Small control group | Wide intervals, few measurable cohorts | Sample-size check before fixing cohorts; shrinkage |
| Hillstrom `mens`/`womens` overlap | Double counting | Explicit "both" group |
| Reporting uplift on training data | Numbers look great and fail live | Synthetic truth + held-out test only |
| Polishing items 0–5 too long | AI-engineering items 6–10 slip | Time-box data science work |
| `scikit-uplift` install issues | Lost evening | Raw CSV fallback after 10 minutes |
| Fast-moving ADK/Gemini APIs | Tutorials go stale | Check release notes on install day |
| Cloud cost | Surprise billing | Personal project, min instances 0, budget alert |

---

## 9. Learn-in-public angles (post only after the related build step is finished)

1. "My first uplift number had an interval that crossed zero. Here's why that's the useful finding." (after Orange, ready now)
2. "Same email, opposite effect: who a campaign *doesn't* work on." (after Hillstrom split)
3. "I built fake data on purpose, so I'd know the right answer." (after item 1)
4. "Why small groups lie: shrinkage in one chart." (after item 3)
5. "The LLM in my agent is not allowed to do maths." (after the grounding eval)
6. "How I evaluate an agent whose answers are free text." (after item 9)
7. "Cohorts vs uplift models: what I gained moving to v2." (after v2)

---

## 10. Immediate next step

Item 0, Hillstrom part: per-arm table, Womens vs No E-Mail visit uplift overall and split by buyer type (men's only, women's only, both), each with a 95% interval, plus one line on whether it supports Womens E-Mail for v1. Post results in the project thread for review.
