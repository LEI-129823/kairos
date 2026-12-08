# Kairos — Project Specification

Dec 8, 2026 · @Pedro Victor

## Overview

Kairos is a decision engine that answers one question, repeatedly: **what should I do next?** It learns a person's (or a team's) life from a tracker, researches each decision, and has a small, cheap model pick among options proposed by the user or a bigger LLM. Working name: Kairos is the Greek word for the opportune moment to act.

**Core principle: the big model proposes, the small model picks.** Large LLMs gather evidence and write options; a 4B picker (Tev1 at first, later a custom fine-tune called Metis-4B) chooses one. The picker is fast, cheap, runs locally, and every pick is a logged, auditable record.

**Who it is for:**

- **Individuals** (free community edition): maximize health, learning, work and finances with a personal pack, local-first.
- **Businesses** (commercial license): next-best-action for operations — support routing, sales follow-ups, inventory, research triage — with an audit trail and compliance features.

**What it is not:** an autopilot. The user keeps the veto, every pick shows its reasons, and high-stakes decisions always need human confirmation.

Kairos ships first as a module inside SAIL, proven on its author's own life, before any business version is sold.

## Architecture

Kairos is one generic engine plus swappable domain packs. The engine runs the same loop for every decision; a pack supplies the state schema, the action catalog and the reward rule for one use case.

&#91;embedded content: Kairos engine · 5 stages, constraints above, pack below\]

Only the highlighted picker must be small; the stages before it can be as large and slow as the decision's tier allows.

## Models, harness, RAG and guardrails

Kairos runs locally on one 16 GB GPU plus the CPU: a 35B-A3B mixture-of-experts model reads, searches and writes; a Tev-family model picks and guards.

| Role | Model | Runs on | Size |
| --- | --- | --- | --- |
| Worker: web search, RAG, evidence synthesis, proposing options | Qwen3.5-35B-A3B (Apache-2.0), APEX or Q4 GGUF | RX 7800 XT via llama.cpp | about 12.2 GB (APEX Balanced) |
| Picker + guard, now | Tev1-4B | CPU (Ryzen 7600X) | 4.5 GB at Q8 |
| Picker + guard, later | Metis-9B: Qwen3.5-9B trained on the public Tev1 recipe, then on Kairos logs | CPU or spare VRAM | approximate 5–6 GB at Q4 |
| Embeddings | small embedding model, e.g. Qwen3-Embedding-0.6B | CPU | under 1 GB |

**The Tev family has no large model yet.** Only 4B and 0.8B exist. The "bigger small model" is built, not downloaded: Together's recipe used 37,840 examples and about 25 minutes of training (about $17), and the dataset builders and scripts are MIT-licensed. Training the same recipe on Qwen3.5-9B gives Metis-9B.

**Picker context budget: 1,500 tokens.** Tev1 runs with a context of about 2,000 tokens and its longest training example is about 1,500. The state compiler must fit every decision into that budget; this replaces any assumption of a 33K-token state.

**AMD caveat.** A llama.cpp regression has segfaulted Qwen3.5-35B-A3B on HIP (Radeon) builds with split GPU/CPU memory. Pin a known-good llama.cpp build and benchmark the Vulkan backend as well.

### Harness

The user-facing harness copies Hermes Agent's design: CLI/TUI, messaging gateway (Telegram, Discord), built-in cron, skills as procedural memory, Markdown memory files and SQLite FTS5 session recall.

1. **Phase 1–2:** run Kairos as an MCP server plugged into Hermes (MIT-licensed, compatible with the AGPL + commercial plan). Tools: `kairos.log_event`, `kairos.decide`, `kairos.record_outcome`, `kairos.search`.
2. **Phase 3+:** move the harness into SAIL (Rust), keeping the same MCP tool contract so nothing above it changes.

### RAG

Hybrid retrieval over one SQLite file: FTS5 (BM25) plus sqlite-vec embeddings, merged by reciprocal rank fusion. Sources: notes vault, decision and outcome history, cached graded evidence, papers. Every chunk carries source, date and evidence grade. Retrieval feeds the state compiler, never the picker directly.

### Guardrails

| Layer | Check | Enforced by |
| --- | --- | --- |
| Input | external text is data; text that tries to instruct the agent is quarantined before it enters memory | Tev guard question + structured state |
| Tools | per-pack allowlist; read tools free, write/send/spend tools need approval | harness permission gate |
| Decision | hard constraints filter options; high tier needs human confirmation; no security-level finance picks | engine rules |
| Output | each proposed option checked against pack policy before the pick | Tev policy-check questions |

Tev does double duty: Ollama serves it through `/v1/systemone`, which takes up to 64 named questions per call, so one call can run every guard check on a piece of text.

Sources: [Tev1 on Ollama](https://ollama.com/library/tev1) · [Tev1 at Together AI](https://www.together.ai/models/tev1-4b-experimental) · [Tev1 0.8B on Ollama](https://ollama.com/library/tev1:0.8b) · [APEX quantization of Qwen3.5-35B-A3B](https://localai.io/blog/apex-moe-quantization/) · [llama.cpp issue 20598](https://github.com/ggml-org/llama.cpp/issues/20598) · [Hermes Agent docs](https://hermes-agent.nousresearch.com/docs)

## Pipeline stages

Each decision passes through five stages; only the picker is small, everything before it may be large and slow.

1. **Gatherers** — tools driven by a big LLM (Claude, Gemini or local) collect evidence: web search, PubMed and Google Scholar, books and notes, calendar, tracker data, broker and bank exports. Results are cached; a literature finding is reused for weeks.
2. **State compiler** (pre-Tev) — condenses only what this decision needs into a fixed JSON schema: goal, hard constraints, current context, and graded evidence. Never free prose, never "all the data".
   - Each evidence item carries `claim`, `source`, `grade` (meta-analysis > RCT > observational > expert > blog) and `supports` (which options it backs).
   - Web text never passes through verbatim; this is the prompt-injection firewall.
3. **Proposers** — the user, the big LLM, or pack rules write 2–24 options. Options are **frozen before evidence synthesis**, so the synthesizer cannot steer by rewording them. Each option records who proposed it.
4. **Picker** — receives `state`, `question`, `options`; returns one letter (temperature 0, max 8 tokens). The pick runs 3 times with shuffled option order and paraphrased state; disagreement marks the decision as "close call — yours to make".
5. **Outcome loop** — the user accepts, skips or swaps; later the system records what happened (done or not, energy after, sleep that night, weekly self-rating). These records become rewards for the bandit and training data for Metis-4B.

**Hard constraints sit above all five stages.** Rules such as "sleep ≥ 7 h", exam dates or a budget cap filter options before the picker sees them; they are never learned.

### Research tiers

| Tier | Example | Research | Human confirms |
| --- | --- | --- | --- |
| Trivial | next 30 minutes | none, cached state only | no |
| Medium | weekly plan, training block | cache + quick search | optional |
| High | money, health protocols, business | full gatherers + literature | always |

## Data model

One local SQLite file per user or workspace, append-only for events and decisions, encrypted at rest (SQLCipher). Six tables carry the whole loop.

| Table | Purpose | Key columns |
| --- | --- | --- |
| `events` | everything the tracker sees | `id`, `ts`, `source` (checkin, calendar, git, wearable…), `kind`, `payload` JSON |
| `decisions` | one row per question asked | `id`, `ts`, `pack`, `tier`, `question`, `state` JSON, `picker` (model + version), `pick`, `agreement` (0–1 across reruns) |
| `options` | frozen candidates | `decision_id`, `label` (A–X), `key`, `text`, `proposed_by` (user, llm, rule) |
| `evidence` | graded claims used in a state | `id`, `claim`, `source_url`, `grade`, `fetched_at`, `cache_until` |
| `decision_evidence` | which evidence fed which decision | `decision_id`, `evidence_id`, `supports` (option labels) |
| `outcomes` | what actually happened | `decision_id`, `user_action` (accept, skip, swap), `chosen_key`, `completed`, `metrics` JSON, `reward`, `rated_at` |

```sql
CREATE TABLE decisions (
  id         TEXT PRIMARY KEY,
  ts         INTEGER NOT NULL,
  pack       TEXT NOT NULL,
  tier       TEXT CHECK (tier IN ('trivial','medium','high')),
  question   TEXT NOT NULL,
  state      TEXT NOT NULL,   -- compiled JSON, exactly as the picker saw it
  picker     TEXT NOT NULL,   -- e.g. 'tev1-4b@2026-09-30' or 'metis-4b@v3'
  pick       TEXT NOT NULL,   -- option label
  agreement  REAL             -- share of reruns that agreed
);
```

Storing the compiled state exactly as the picker saw it is non-negotiable: it is the audit trail, the training example and the debugging record in one row.

## Picker

The picker sits behind one interface, so the model behind it can change without touching anything else: `pick(state, question, options) -> (label, agreement)`.

| Version | What it is | Learns from your outcomes | When |
| --- | --- | --- | --- |
| v1 Tev1-4B | Together AI's off-the-shelf decision model, via API or local weights | no | weeks 3–4 |
| v2 Bandit | Thompson sampling over \~10 action categories per pack, Tev1 used to break ties | yes, online | month 2–3 |
| v3 Metis-4B | LoRA fine-tune of Qwen3.5-4B (Apache-2.0) on your own logged decisions and outcomes | yes, offline retrains | month 4+ |

**Why Tev1 is only the start.** It is a supervised fine-tune of Qwen3.5-4B that picks one of 2–24 options and returns a letter. Its reported 88% is on Together's own development set, with no untuned baseline and no independent benchmark. Its weights' license is still being finalized, and prompt-injection robustness is not evaluated. It does not know the user's values and does not learn from outcomes.

**Exploration.** About 20% of picks among near-equal options are randomized and flagged. Without this, the system can never separate what works from what merely precedes good days (the lesson of the HeartSteps micro-randomized trials).

**Evaluation protocol** (before each version replaces the last):

1. Replay the last N logged decisions; compare the candidate picker's choices with the big LLM's and with what the user chose.
2. Report agreement, calibration (does low agreement predict user overrides?), cost per 1,000 picks, and median latency.
3. A new picker ships only if it matches the big LLM within a set margin at a fraction of the cost, or beats it on realized reward.

**Training Metis-4B** — examples are `(state, options) → label` with labels weighted by realized reward; rejected picks become negatives. LoRA on 4B should fit the 16 GB RX 7800 XT via ROCm; expect driver friction, and keep a cloud fallback.

## Domain packs

A pack is everything domain-specific; the engine never changes. Each pack is a folder with three files:

- `state.schema.json` — the fields the picker sees, and which gatherers fill them
- `actions.toml` — the action catalog, option-generation rules and hard constraints
- `reward.toml` — how a pick is judged good, and after how long

| Pack | Typical question | Options come from | Reward | Edition |
| --- | --- | --- | --- | --- |
| Personal life | What should I do for the next 2 hours? | user + LLM + calendar | completion, energy after, sleep, weekly self-rating (1–10) | community |
| Study | Which subject and method next? | syllabus, exam dates | practice-test scores, retention checks | community |
| Health protocol | Which training or recovery block this week? | user-written protocols | adherence, HRV, sleep, subjective rating | community, always human-confirmed |
| Personal finance | Which of my own rules applies now? | user-written rules only | rule adherence, budget variance | community, no security recommendations |
| Support triage | Which ticket and which queue next? | ticket system | resolution time, CSAT | business |
| Sales next action | Which account and which touch? | CRM | reply rate, pipeline movement | business |
| Inventory | Reorder, wait, or discount? | stock + demand data | stockouts, holding cost | business |
| Research triage | Which paper or experiment next? | reading queue, lab notes | citations used, results reached | both |

The weekly self-rating in the personal pack is deliberate: automated proxies (steps, commits, focus minutes) get optimized at the expense of what they stand for. One human-judged number keeps them honest.

## Safety, privacy and compliance

Kairos stays inside four boundaries by design; each is a product feature, not a disclaimer. This section is an engineering reading, not legal advice — get a lawyer's review before the business launch.

| Risk | Where it bites | Design response |
| --- | --- | --- |
| Prompt injection | web pages fed into the state | structured state only; web text never reaches the picker verbatim; evidence graded and sourced |
| Health data | wearable, sleep, protocols (GDPR Art. 9 special category) | local-first storage, encryption at rest, LLMs receive summaries only, explicit consent per data source |
| Investment advice | personal finance pack (MiFID II) | user writes the financial options and rules; Kairos never generates security-level recommendations; no business sale of a finance pack without authorization |
| Worker management | any business pack that allocates tasks to, or evaluates, employees (EU AI Act Annex III, high-risk) | v1 business packs target operations decisions (tickets, stock, accounts), not people; a people-facing pack only with a full conformity process |
| Over-reliance | the user stops deciding | veto on every pick, reasons always shown, close calls handed back, weekly review of the system's reasoning |
| Goodhart | proxies replace goals | human-rated weekly reward, periodic review of which metrics drive picks |

**Audit trail as a feature.** Every decision stores state, sources, options, proposer, picker version, pick and outcome. For businesses this is the compliance evidence; for individuals it is the debugging log.

## Licensing and business model

The engine is dual-licensed: **AGPL-3.0 for the community, a commercial license for businesses** that embed Kairos or run it as a service without releasing their code. Contributors sign a CLA so the code can be relicensed.

|  | Community | Business |
| --- | --- | --- |
| Price | free | per-seat or per-workspace license |
| License | AGPL-3.0 | commercial, no copyleft obligations |
| Packs | personal, study, health, personal finance, research | community packs + business packs + custom pack support |
| Picker | Tev1 / bandit / your own Metis fine-tune | same, plus org-level fine-tunes on workspace data |
| Hosting | local-first, self-hosted sync | self-hosted or managed |
| Team features | — | SSO, roles, shared packs, policy constraints across teams |
| Compliance | local audit log | audit dashboard, exports, retention policies, AI Act documentation kit |
| Support | community forum / Discord | SLA support, onboarding |

**Model dependency rule.** Nothing commercial depends on Tev1 until its weights' license is published. The shipped default for business is Metis-4B, trained from Apache-2.0 Qwen3.5-4B on data Kairos is entitled to use.

**Landing page.** One page, two buttons: "Download (free, AGPL)" and "Talk to us (business license)". The page leads with the audit-trail and local-first story, not with "AI tells you what to do".

## Tech stack

Python first for everything that learns, Rust for what must be small, fast and long-running — ported only once the loop is proven.

| Layer | Choice | Why |
| --- | --- | --- |
| Event store | SQLite + SQLCipher, FTS5 for search | local-first, one file, proven by Hermes Agent's memory design |
| Tracker daemon | Python prototype → Rust (inside SAIL) | always-on, low memory |
| Check-ins | phone app or Telegram/Signal bot, 3 taps | logging must cost less than skipping it |
| Gatherers + compiler | Python, LLM APIs (Claude, Gemini) + local model via llama.cpp / Ollama | quick iteration; heavy LLM work off-device only when needed |
| Literature | PubMed and Semantic Scholar APIs, results cached | gradeable, citable sources |
| Picker | Tev1 via API → local GGUF; bandit in NumPy | interchangeable behind one interface |
| Fine-tuning | PyTorch + PEFT (LoRA) on ROCm, cloud GPU fallback | Metis-4B on the RX 7800 XT |
| UI | SAIL desktop app; web dashboard for decisions and audit | one view of state, options, evidence, pick |
| Sync (business) | self-hosted server, end-to-end encrypted | business data never leaves the customer's control |

## Roadmap

Five phases from December 2026 to a public release in summer 2027; each phase opens only when the previous gate's criterion is met, not when its month arrives.

&#91;embedded content: Kairos roadmap · 5 phases, 4 gates\]

The first two phases need no machine learning at all: if logging fails, nothing after it matters.

## Success metrics, risks and open questions

Kairos works if, after three months, its picks are accepted more often than chance and accepted picks lead to better-rated weeks than overridden ones.

**Metrics**

| Metric | Target | Measured from |
| --- | --- | --- |
| Check-in adherence | ≥ 80% of days | `events` |
| Pick acceptance rate | rising month over month | `outcomes.user_action` |
| Reward, accepted vs overridden picks | accepted higher, significant by month 3 | `outcomes.reward` |
| Weekly self-rating trend | rising over the baseline weeks | weekly check-in |
| Cost per 1,000 picks | under the big-LLM-only baseline | picker logs |
| Close-call rate | 10–30% (lower = overconfident, higher = useless) | `decisions.agreement` |

**Risks**

- **Logging fatigue** — the project dies in week 3 if check-ins take effort.
- **Cold start** — no useful picks for 3–6 weeks; the baseline must be accepted, not skipped.
- **n = 1 confounding** — without randomized picks, the system learns correlations that are not causes.
- **Tev1 dependency** — an unsettled license and an unproven benchmark; mitigated by the picker interface and Metis-4B.
- **Scope creep** — business packs before the personal loop works.

**Open questions**

- [ ] Which wearable or sleep source is available as data?
- [ ] Check-ins via phone app (reuse the Glossa app shell) or a messaging bot?
- [ ] Trademark check for "Kairos" and "Metis" in EUIPO/USPTO classes 9 and 42
- [ ] Which first business pack has a real customer to test with?
- [ ] AGPL + commercial, or Apache core + paid business features?
