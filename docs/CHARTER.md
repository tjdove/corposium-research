# Corposium Research — Soros/ERM Stablecoin Depeg Simulator
## Project Charter (v0.6 — 2026-10-15)

> **Paused.** Further development and publication are paused pending additional experimental
> testing. The dates below are the original plan, kept as a record; none is current.

Owner: Tim Dove · Dev manager: Claude · Business ops: Muse (Meta)

---

## 1. Mission

Ship Corposium Research's first real-world artifact: a documented, reproducible, calibrated study of stablecoin depeg mechanics modeled on the 1992 Soros/ERM event. Public by **November 1, 2026**. Main Corposium push for Q4 2026.

**Thesis:** A peg is a price promise. The 1992 BoE defense failed because the promise exceeded reserve capacity under adversarial, reflexive pressure. The simulator asks the same question of DeFi: under what combination of pool depth, oracle delay, attacker capital and defense policy do reserves exhaust before the peg recovers?

**Audience:** crypto researchers first (X, DeFi research community); journalists second. Not hiring managers. Purpose is reputation in development and research.

**Bar:** calibrated to real-world parameters, validated against one historical depeg, with confidence bands. Not a toy sweep.

---

## 2. The Artifact — DECIDED: Option C

**Definition of done:**
- [ ] Public GitHub repo (open source): README, one-command install, `python run.py scenarios/<name>.yaml` reproduces every chart
- [ ] Research note (~2,000–3,500 words): framing, method, calibration sources, headline finding, limitations, next questions
- [ ] Charts: (1) threshold surface — reserve exhaustion over pool depth × attacker capital, (2) peg trajectory with defender intervention, with Monte Carlo bands, (3) oracle-lag sensitivity, (4) historical validation overlay (USDC Mar-2023), (5) defense-policy comparison
- [ ] Static results page on corposium site: abstract, charts, links to repo and note
- [ ] Launch thread on X, drafted and scheduled
- [ ] One-pager for media reuse

---

## 3. Roles

**Tim Dove — Owner.** Final decisions on goals, direction, business. Human interface to clients, chamber, social. Full-time through October.

**Claude (chat) — Dev manager / executive.** Writes epics, stories and story context (the BMAD SM/PM/Architect seats). Evaluates all proposals, directs all coding agents, reviews and closes stories, evaluates Muse's plans until proven. Owns build, calibration and technical write-up. Leaves build reports in Open Brain (`[claude]` tag) and emails Muse what ops needs.

**Claude Code on Seoul — Builder.** Implements one assigned story at a time per `CLAUDE.md`. Sonnet-tier builds; Opus/Fable-tier does the cold senior review.

**Muse (Meta personal agent) — Business ops.** Daily on-track check-in with Tim, time logs (one row per dev session), project email triage/drafts, social scheduling, calendar. Writes to Open Brain under `[muse-ops]` only. **Does not direct coding agents. Never holds dev credentials.**

---

## 4. Scope — MVP+ (revised after phase review, 2026-10-01)

### In
- Python 3.12, deterministic, seeded, discrete steps (configurable, default 12s)
- Scenario YAML validated by Pydantic; explicit, versioned step-phase order
- Kernel: engine, scheduler, clock, run context, JSON checkpoints
- Protocol: constant-product AMM (fees), oracle module (heartbeat + deviation threshold), redemption module (reserves, spread, per-step capacity, queue)
- Agents: Attacker, Arbitrageur, Defender (policy-parameterized: threshold, spend pace, spread adjustment)
- Environment: external reference price with stochastic shocks; oracle lag
- Experiment runner: grid sweeps, Monte Carlo over seeds, run manifest, parquet timeseries, run summaries, decision traces
- **Calibration:** pool depths from real Curve/Uniswap stable pools; oracle cadence from Chainlink heartbeat/deviation; attacker capital sized to historical events
- **Validation:** reproduce the shape of USDC March-2023 depeg (trough, recovery trigger)
- Core metrics: peg deviation, reserves remaining, time to recovery, attacker PnL, defender spend, reserves-exhausted flag
- pytest on AMM math, redemption accounting, termination conditions, determinism

### Stretch (only if Epic 2 done by Oct 14)
- LP withdrawal agent (single panic-threshold parameter) — reflexive liquidity flight, the core Soros dynamic
- Holder panic agent
- ~~Anvil/Foundry replay~~ (dropped 2026-10-05: touches no finding; see decision log)

### Out until after Nov 1
- Lending, collateral, liquidations, liquidator agent
- SQLite/SQLAlchemy persistence (files + manifest instead)
- Comparative architecture tests, fragility reports
- Named composite metrics (Promise-Capacity Ratio, Peg Pressure Index, Reflexivity Coefficient, Recovery Integrity) — derive after data exists
- Interactive web UI (Q1 2027)
- Local AI coding experiments
- Token-usage tooling (spreadsheet row per session only)

---

## 5. Phase review of the original spec (why each is in or out)

| Spec phase | By Nov 1? | Verdict |
|---|---|---|
| 1. Kernel + one protocol world | Yes, 3–5 days | Build fully as specified (Epic 1) |
| 2. Persistence + runner | Sweeps/MC/parquet/traces yes; SQL no | Files + manifest; SQL adds no value for outside reproducibility (Epic 2) |
| 3. Research experiments | Yes, ~1 week | The artifact. Calibration + historical validation is what makes results real (Epic 2–3) |
| 4. Extended mechanics | Defender policies yes; LP/holder stretch; lending no | Lending adds a second feedback loop + ~10 params; finding becomes unattributable (Epic 3) |
| 5. Anvil verification | Stretch, 2–3 days | Strong credibility signal for crypto readers if time allows |
| Named metrics | No | Define after looking at data or they read as marketing |

Principle: credibility comes from grounded parameters and a validated trajectory, not from mechanism count.

---

## 6. Timeline

- **Oct 2–6 — Epic 1, Kernel.** One scenario end to end; first chart; first build-in-public post.
- **Oct 7–13 — Epic 2, Finding.** Runner, sweeps, Monte Carlo, calibration sources documented, USDC validation run. Headline threshold identified. *(Actual: Oct 3–5, nine stories, eleven findings.)*
- **Oct 14 checkpoint:** if no clear finding, cut scope, not time (fall back to well-documented sensitivity study). *(Met early, 2026-10-05: F-08 validated against USDC March 2023; F-03/F-11 mechanism; F-10.)*
- **Oct 6–20 — Epic 3, What the model asked for** (re-planned 2026-10-05). Holder fill-price fix; defender policy comparison; 1992 switch-sides test; budget vs attack; test hardening and repo polish. Stretch: mean-reverting reference, multi-tranche holder, LP agent. Anvil dropped. *(Actual: Oct 5–8, all eight stories including stretch.)*
- **Oct 21 — Feature freeze.** *(Moved to Oct 9, end of Story 4.1 — all planned mechanics built; Tim confirmed 2026-10-08.)*
- **Oct 9–14 — Epic 4, Write-up (first pass).** Figure pass and freeze (4.1, Oct 9), note v1.0 (4.2, Oct 9), USDC-2023 background and plain-language guide (Oct 13). *(Actual.)*
- **Oct 15 — Outside review 1** (model, finance-professor persona): "do not publish in this form." Verdict accepted as "not these claims." See `docs/reviews/`.
- **Oct 15–17 — Epic 5, Referee Response.** Freeze lifted for seven stories on the existing code: par-reference replay (5.1), joint D\*×C\* identification (5.2), policy under a gradual attack with a cost of discount (5.3), LP that disposes of withdrawn inventory (5.4), closed weekend channel (5.5), closed-channel capital scan (5.6), re-freeze (5.7). *(Actual: Oct 15–17, all seven; planned Oct 15–25.)* **Re-frozen Oct 17**, tag `v0.95-freeze`.
- **Oct 17–24 — Note v2** (was Oct 26–31). Dev manager rewrites the note from the Epic 5 results and the review disposition table; trader and hostile-referee passes on v2; human readers (Tim via Twitter) if secured.
- **Nov 1–12 — Epic 4, second pass.** Site page (4.3), one-pager (4.4), launch thread (4.5); outside comments addressed.
- **Nov 13–14 — Buffer.**
- **Nov 15 — Publish** (was Nov 1; moved 2026-10-15 by Tim: "We're not going to let this project slip. We are just moving the final date a little bit.").

Cadence: Tim + Claude review Mondays; Muse daily check-in; one public post per milestone.

---

## 7. Coordination architecture

- **Email is the bus.** Claude drafts briefs/status to Muse's own email address; Tim cc's Muse on project threads. Muse never receives dev credentials.
- **Open Brain (Supabase)** = shared memory. Claude writes `[claude]`, Muse writes `[muse-ops]`, neither deletes or edits the other's entries.
- **Seoul** = this repo and builds. **iPhone** = Muse, Corposium line, real-world interface. **Claude project "Corposium Research Lab"** = charter and plans (mirror of `docs/`).
- **Process** = BMAD-style: `docs/epics.md` → `docs/stories/N-M-slug.md` (+ `.context.xml`) → build → senior review → retro per epic. The operating manual, review checklist and process lessons are in `docs/PROCESS.md`.

---

## 8. Communications & Brand

- Build in public on X: one post per milestone from real output.
- Local/chamber: light in October, message "AI engineering for local business." Ramp in November with the artifact as proof.
- Press: crypto-research readers first; one-pager for journalists after publish.

---

## 9. Principles

- One concrete question first; let friction decide what's next
- Deterministic and replayable, always
- Grounded parameters over more mechanisms
- Python first; Rust only if measured
- No live-chain dependencies in the core path (Anvil is verification only)
- Honest results over impressive architecture
- **The analogy is a tool, not a thesis.** 1992 gives the model its question and its first calibration; where on-chain mechanics diverge from 1992 is a result to report, not a caveat to bury. The note's spine is where the analogy holds and where the mechanism changes (Tim, 2026-10-06). *Sharpened 2026-10-15 after outside review 1:* 1992 lives in the introduction and the "where the analogy breaks" section; it does not appear in a results section unless it names the experiment it is reporting. The 1992 replay is a comparative static inside the model, not a historical explanation.
- **A fitted number is not a prediction.** "Validation" means a test whose target was not used in fitting. Everything else is calibration or replay, and is called that (2026-10-15).

---

## 10. Risks

| Risk | Mitigation |
|---|---|
| Scope creep | Section 4 Out list; Claude vetoes until Nov 1 |
| Calibration takes longer than code | Start source-gathering Oct 6 in parallel with kernel polish |
| No clear finding | Oct 14 checkpoint; sensitivity-study fallback |
| Coordination overhead | One dev manager; email bus; Muse on ops only |
| Launch to nobody | Build-in-public from Oct 5 |
| Owner pace | Bounded weeks; buffer built in |

---

## 11. Open Questions

1. Muse's email address and tier
2. Does corposium site have a Research section, or does the page need building?
3. Historical validation case: USDC Mar-2023 (recommended) vs UST May-2022 (algorithmic; different mechanics)
4. ~~GitHub org/user for the public repo~~ → github.com/tjdove/corposium-research

---

## 12. Decision Log

| Date | Decision | By |
|---|---|---|
| 2026-03-07 | MVP = 3 agents, 1 AMM, 1 redemption, CSV | Tim + Claude |
| 2026-09-30 | Reactivated; publish Nov 1 2026 | Tim |
| 2026-09-30 | Claude = dev manager; Muse = ops; Tim = owner | Tim |
| 2026-10-01 | Artifact = Option C | Tim |
| 2026-10-01 | Code open source | Tim |
| 2026-10-01 | Audience = crypto researchers, then journalists | Tim |
| 2026-10-01 | Open Brain = shared memory; email = Muse handoff | Tim + Claude |
| 2026-10-01 | Scope raised to MVP+ (calibration, MC, defender policies); lending/SQL/named metrics out | Claude, pending Tim |
| 2026-10-01 | Muse does not direct coding agents | Tim |
| 2026-10-01 | Open Brain write rules: Muse `[muse-ops]`, Claude `[claude]`, no deletes, no overwrites | Tim + Claude |
| 2026-10-02 | Engine language = Python (credibility, tooling) | Tim |
| 2026-10-02 | Process = BMAD-style epics/stories; Claude writes them, Claude Code builds | Tim + Claude |
| 2026-10-02 | New repo `corposium-research`, MIT license | Tim |
| 2026-10-04 | Epic 2 gains Story 2.6 (par-expecting buyer) after the USDC replay failed validation (F-08); Epic 2 ends Oct 15; freeze stays Oct 21 | Tim (confirmed 2026-10-04: "Let the date slip. We need to address this issue.") |
| 2026-10-04 | Epic 2 gains Story 2.8 (reference-relative recovery criterion + budget × depth probe) after the 2.7 surface measured recovery speed against a wandering reference, not the attack (F-11); figures move to 2.9; Epic 2 end Oct 15 and freeze Oct 21 unchanged | Claude; Tim to confirm at merge |
| 2026-10-05 | Epic 2 closed eight days early. Epic 3 re-planned from the findings (fill-price fix, policy comparison, 1992 switch-sides test, budget vs attack, hardening; stretch OU reference, multi-tranche holder, LP agent); starts Oct 6; freeze Oct 21 and Nov 1 unchanged | Tim (agreed in Monday review 2026-10-05) |
| 2026-10-05 | Anvil/Foundry replay dropped from stretch: no finding depends on it and it costs 2–3 days of plumbing | Claude, Tim agreed |
| 2026-10-05 | Note outline (`docs/NOTE.md`) drafted during Epic 3, not after the freeze; outside reader to be secured by Oct 15 | Claude, Tim agreed |
| 2026-10-06 | Principle added: the analogy is a tool, not a thesis; divergences from 1992 are results and structure the note | Tim |
| 2026-10-08 | Epic 3 closed in three days with all stretch items. Freeze at the end of Story 4.1 (Oct 9) instead of Oct 21; Epic 4 runs Oct 9–28; buffer and Nov 1 unchanged | Tim (confirmed 2026-10-08: "Option A") |
| 2026-10-15 | Outside review 1 (model, finance-professor persona) returned "do not publish in this form": in-sample calibration presented as validation; observed price fed to the model; "only redemption breaks the peg" wrong by our own definition; 1992 analogue carrying no analytical weight; "spend slower" conditional on shock design and a missing cost of discount; ~36 factual/wording items. Accepted. Freeze lifted for Epic 5 (four stories); note v2; publish moves Nov 1 → Nov 15. Tim's correction recorded: 1992 was pushed harder than it deserved as core to the results. Full record `docs/reviews/2026-10-15-outside-review-1-finance-professor.md` | Tim + Claude |
| 2026-10-17 | Epic 5 closed in three days (seven stories, F-16, F-17, three refinements, one revision, ADR-0033…0039). Re-frozen at `v0.95-freeze` (code hash 446e73ef…, 25 figures, 6 fit records, 1,033 tests). Note v2 starts Oct 17 against that tag; publish Nov 15 unchanged | Claude; Tim to confirm at merge |
