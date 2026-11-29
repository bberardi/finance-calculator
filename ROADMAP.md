# PathWise Roadmap

> **BLUF**: PathWise forecasts net worth from all your loans, investments, and assets to answer one question most calculators can't: _"Where should my extra money go?"_ That question was answered at **v1.0.0** — this roadmap now sequences what comes after.

---

## 1. Product Vision

**The gap PathWise fills**: Free calculators handle one loan _or_ one investment at a time. Real decisions ("put $300/mo toward the mortgage, the car loan, or the brokerage account?") require seeing all positions together and comparing what-ifs across them.

**The destination — reached at v1.0.0, extended through v1.1**: PathWise already shows all of someone's loans, investments, and assets in one place, persists that data on-device, visualizes every position and overall net worth over time, overlays what-if scenarios on those projections, and — the founding question — ranks where an extra $X/month does the most good. The per-release record of how it got here is in the [CHANGELOG](./CHANGELOG.md).

Everything past this point (Phases 9–21) is forward-looking expansion, sequenced but revisitable.

---

## 2. Current State (v1.2 — Phases 0–8 shipped)

PathWise is feature-complete against its founding vision (v1.0.0), holds a whole-balance-sheet net worth (v1.1, Phase 7), and has sharpened the optimizer's answers across Phase 8 — employer match, one-time lump sums, true monthly payment, and allocation strategy presets & comparison (v1.2). The shipped, per-release history lives in [CHANGELOG.md](./CHANGELOG.md), and the current feature list in [README.md](./README.md); what follows is the forward-looking plan.

---

## 3. Key Technical Decisions

Decisions made up front so phases didn't relitigate them. All are now implemented; each records the outcome and any still-live guidance.

- **D1 — Charting: `@mui/x-charts` v9.** ✅ Confirmed by the Phase 2 spike. Matches the MUI stack (theming, dark mode, legend show/hide, tooltips, dashed scenario overlays), MIT-licensed. Recharts was the named fallback; not needed.
- **D2 — State: React Context + `useReducer`.** ✅ Phase 0 (#50). Two collections + UI state in one reducer; no store library. Revisit (Zustand) only if state grows unwieldy.
- **D3 — Forecast engine: one pure, date-indexed, scenario-aware module.** ✅ `src/helpers/forecast-helpers.ts` is the _only_ place projections are computed (`forecastLoan`/`forecastInvestment`/`forecastNetWorth`, anchored to today's balances); `loan-helpers`/`investment-helpers` remain the inner math on a common monthly axis.
- **D4 — Persistence: `localStorage`, opt-in, inputs-only, versioned.** ✅ Phase 1 (#20). Explicit toggle, disabling clears storage, hydration reuses import validation and runs the D8 ladder.
- **D5 — Versioned export schema.** ✅ v2 in Phase 0 (#41), v3 for scenarios in Phase 4, v4 for assets in Phase 7. Import accepts older versions via the D8 ladder.
- **D6 — Keep MUI; modernize deps.** ✅ Phase 0 (#54). No UI-library switch; stack modernized in one pass (MUI 6→9, x-date-pickers 7→9, React 18→19, Vite 5→8), which also unblocked x-charts v9.
- **D7 — Core math is a boundary-enforced layer, not a separate package (yet).** ✅ ESLint forbids `src/helpers/**` and `src/models/**` from importing `react`/`react-dom`/`@mui/*` or any UI folder — purity is a build failure. Kept the engine worker-safe for the Phase 5 optimizer. _Packaging deferred_ until a **graduation trigger**: a genuine second consumer (CLI, second frontend, or publishing `@pathwise/engine`, Phase 11). The boundary makes the eventual `packages/core` extraction a file move, not a refactor.
- **D8 — One versioned schema-migration ladder.** ✅ Seeded in Phase 1; first real step (v2→v3, scenarios) in Phase 4, second (v3→v4, assets) in Phase 7. JSON import and `localStorage` hydration both route through a single `schemaVersion`-keyed `migrate(data)` ladder, so every future bump adds exactly one tested migration step.

---

## 4. Math Correctness Charter (non-negotiable)

PathWise's entire value proposition is that users trust its numbers enough to move real money based on them. A plausible-looking chart on top of a subtly wrong formula is worse than no chart at all. Therefore: **every financial calculation must be provably correct, and the proof must be executable** — tests, not review confidence. This charter applies to the existing helpers and to every future phase. No PR that touches math merges without meeting it.

### Verification layers

Each layer catches a class of error the others miss; all five are required for the math modules (`src/helpers/**`).

| Layer                                   | What it proves                                            | How                                                                                                                                                                                                                                                                                         |
| --------------------------------------- | --------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1. Reference (oracle) tests**         | Formulas match the financial canon                        | Every formula is asserted against externally computed values: spreadsheet functions (`PMT`, `FV`, `IPMT`, `CUMIPMT`), published amortization tables, or closed-form hand derivations. Minimum **two independent reference points per formula**, source cited in a comment next to the test. |
| **2. Cross-implementation consistency** | The forecast engine and the schedule helpers can't drift  | `forecastLoan` run from `today = StartDate` with `CurrentAmount = Principal` must reproduce `generateAmortizationSchedule` month-for-month within the rounding policy; `forecastInvestment` anchored at the start must match `generateInvestmentGrowth` at every compounding boundary.      |
| **3. Property / invariant tests**       | The math can't be wrong in ways nobody thought to example | Property-based tests (fast-check) over randomized inputs assert invariants: money conservation in cents; balances never negative; more extra payment ⇒ never-later payoff and never-more lifetime interest; net worth = Σ investments − Σ loans pointwise; step-ups only at anniversaries.  |
| **4. Edge-case catalog**                | Boundaries behave                                         | Named tests for: leap-day starts; month-end dates (Jan 31 + 1 month); zero and extreme rates; one-month terms; payment < interest; horizon = today; horizon mid-month; 50-year horizons; float accumulation over 600+ months staying within the rounding policy.                            |
| **5. Precision policy**                 | Rounding is a decision, not an accident                   | One documented policy (`PRECISION.md`) for where values round to cents and where unrounded intermediates are allowed. Tests assert exact values (`toBe`) wherever the policy defines them; every `toBeCloseTo` carries a comment justifying its tolerance.                                  |

### Enforcement

- **Coverage gate**: 100% line + branch coverage on `src/helpers/**`, wired into CI as a hard threshold. (UI code gets pragmatic targets in Phase 6.)
- **Mutation testing**: Stryker over `src/helpers/**` on a scheduled/pre-release run; surviving mutants triaged to zero or explicitly waived with a comment.
- **Process rules**: a formula change and its reference tests ship in the same PR; every math bug found gets a failing regression test committed before the fix; UI components never re-implement math (enforced by the D7 boundary).

---

## 5. Phased Roadmap

Everything shipped through **v1.2 (Phase 8)** now lives in the [CHANGELOG](./CHANGELOG.md) — this section tracks only what is still planned. Phases keep their original numbers for continuity with the shipped history.

### Non-goals (identity guardrails for all phases below)

Declared once, up front, so future feature debates have a reference point. Every Phase 9–14 item passes three filters: it serves the core question (forecasting net worth and deciding where money goes), it works with no backend (client-side, data stays on device), and it doesn't turn PathWise into a budgeting app.

- **No transaction/expense tracking, categorization, or budgets** — the BLUF says not a budgeting app; this is the line.
- **No bank account linking** (Plaid etc.) — requires a backend and credentials; would destroy the privacy story.
- **No real-time market data** — PathWise models average rates, not tickers; keeps results deterministic and avoids API keys. (The exploratory holdings/property context item in Phase 9 stays within this line: any news feed is user-supplied and opt-in, stored on device, never hosted by PathWise.)
- **No tax advice** — computing someone's tax _return_ is out of scope. (A flat, user-set effective-tax-rate haircut on investment gains — post-processing in the same vein as the inflation toggle — stays in-bounds and is tracked as Phase 15.1; it discounts a projection, it does not compute anyone's taxes.)

---

### Phase 9 — Honest Uncertainty — _target v1.3_

Stop overstating certainty on long horizons, and model the growth/decline of the assets Phase 7 added (shipped v1.1); 9.3–9.4 build on that property model.

| #   | Work item                                                            | Notes / acceptance                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| --- | -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 9.1 | **Monte Carlo mode** ✅ _shipped v1.11.0_                            | Replaces the single average-return line with volatility-driven percentile bands (a 10th–90th fan chart around the median), seeded/reproducible. Implemented as a lightweight GBM overlay on the deterministic forecast — so it runs inline and memoized, no Web Worker needed. Biggest credibility upgrade.                                                                                                                                                                                                                                             |
| 9.2 | **Inflation toggle** ✅ _shipped v1.12.0_                            | Real vs. nominal view: a dashboard toggle discounts the forecast chart (Monte Carlo fan included) and the +5/+10/+30y net-worth milestones to today's dollars at an assumed 3%/yr. Pure post-processing on the nominal forecast — no engine change.                                                                                                                                                                                                                                                                                                     |
| 9.3 | **Asset appreciation & enhancement** ✅ _shipped v1.13.0_            | Model an existing asset appreciating or being enhanced (add a pool/deck, renovation ROI); answers "is this improvement worth it?" A property row opens a closed-form calculator: enter an improvement's cost and the value it adds, see the recoup %, the immediate net-worth change, and — as the added value appreciates with the home — when it breaks even.                                                                                                                                                                                         |
| 9.4 | **Holdings & property context (news/research)** ✅ _shipped v1.14.0_ | User-curated research links **and area real-estate references** attached per holding (investments and property), each with an optional note. Zero-backend and in-character: links are stored on device, travel with export/import, and are **never fetched** — the app stays offline/deterministic/key-free. Every URL is normalized and validated as a safe `http(s)` link before it can be added or imported. Shipped as an on-device link manager rather than a live RSS/API feed reader, keeping the "no real-time data / no API keys" line intact. |

---

### Phase 10 — From Calculator to Plan — _target v1.4_

Move from "what is" to "what happens," and make the math legible.

| #    | Work item                                   | Notes / acceptance                                                                                                                                                                                                                                                    |
| ---- | ------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 10.1 | **Life-event timeline**                     | Dated one-time events that modify the forecast (buy a house, tuition, windfall, sell a car). Generalizes scenarios from "extra $/month" to events.                                                                                                                    |
| 10.2 | **Payoff strategies (avalanche/snowball)**  | Ordered-payoff modes with freed-payment redirection after each payoff — the "snowball" API slot reserved in 5.1.                                                                                                                                                      |
| 10.3 | **Retirement / FI mode**                    | Annual-spending input → FI number, projected FI date, coast-FI date. Introduces a lightweight spending-drawdown model over the engine.                                                                                                                                |
| 10.4 | **"Show the math" mode**                    | Step-by-step calculation breakdowns behind any number (popover) + a filled-in glossary. Serves the founding "no math done by the user" ethos.                                                                                                                         |
| 10.5 | **Contextual field help & inline glossary** | Short helper text / info tooltips on inputs (Current Value vs. Starting Balance, compounding frequency, step-up) linked to the README glossary. Complements 10.4 by guiding _inputs_ rather than explaining outputs; reduces input errors and mis-anchored forecasts. |

---

### Phase 11 — Beyond Personal — _target v2.0_

Take PathWise off the single device without taking on a backend.

| #    | Work item                                   | Notes / acceptance                                                                                                                                                                       |
| ---- | ------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 11.1 | **Shareable links**                         | Compressed state in the URL fragment — share a scenario with zero backend; also doubles as a backup. Serialization (D5).                                                                 |
| 11.2 | **PWA / offline install**                   | Installable app, works offline — a natural fit since there's no backend to lose. Uses the Phase 6.7 icons.                                                                               |
| 11.3 | **Printable / PDF report**                  | One-page position summary (holdings, net-worth chart, milestones, active plan) — the artifact for a financial conversation.                                                              |
| 11.4 | **Publish the engine** (`@pathwise/engine`) | Release the charter-verified forecast/optimizer core as an open-source npm package — the D7 graduation trigger; core moves to `packages/core`.                                           |
| 11.5 | **CSV export of schedules & positions**     | CSV alongside the existing JSON for the amortization/growth schedules and the position list — lets users take the numbers into the spreadsheets and accountants' tools they already use. |
| 11.6 | **Forecast chart image export (PNG/SVG)**   | One-click download of the current chart — a lightweight, immediate version of the 11.3 PDF report, sharable with no backend.                                                             |

---

### Phase 12 — Accessibility & Interaction Polish — _target v2.1_

Close the accessibility gaps left after Phase 6 and make the multi-position
workflow fast for power users. Surfaced by a June 2026 UX/codebase review; each
item passes the §5 non-goal filters.

| #    | Work item                                | Notes / acceptance                                                                                                                                                                                                                                                      |
| ---- | ---------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 12.1 | **Live-region announcements**            | `aria-live`/`role="alert"` so screen readers hear dynamic results — optimizer re-rank, snackbar undo offers, sort and data-load changes. Phase 6.1 shipped labels/landmarks/skip-link but no announcements, leaving the most dynamic surfaces silent to assistive tech. |
| 12.2 | **`prefers-reduced-motion` support**     | Gate dialog/alert/chart transitions on the OS "reduce motion" preference — a WCAG 2.3.3 expectation currently unhandled; cheap to add and removes a vestibular trigger.                                                                                                 |
| 12.3 | **Keyboard shortcuts & command palette** | App-level accelerators (add loan, add investment, undo, toggle persistence) plus a `Ctrl/Cmd-K` palette and a discoverable shortcut help sheet. Navigation today is native tabbing only; speeds up the power-user workflow.                                             |
| 12.4 | **General edit-level undo**              | Extend the existing soft-undo (today scoped to delete and import merges) to cover form edits — saving an edit over a good value currently has no recovery path, unlike every other mutation in the app.                                                                 |

---

### Phase 13 — Data Safety & Goal-Setting — _target v2.2_

Surfaced by a June 2026 follow-up UX/codebase review. These close a data-loss
gap, turn the read-only milestones into something users can aim at, and finish
the spreadsheet round-trip. Each item passes the §5 non-goal filters
(client-side, data stays on device, not a budgeting app). Items are grouped by
category; the rationale column says why each earns a slot.

**Data safety (UX)**

| #    | Work item                 | Rationale / acceptance                                                                                                                                                                                                                                                                                                                                                                                                          |
| ---- | ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 13.1 | **Unsaved-changes guard** | A `beforeunload` warning when positions exist but on-device persistence is **off**, so an accidental refresh or tab-close can't silently wipe everything the user just entered. There is no such guard today (no `beforeunload` listener anywhere), and the opt-in persistence toggle is the only safety net — a user who hasn't opted in loses all data on reload. Cheap, no backend, prevents the worst first-run experience. |

**New features**

| #    | Work item                    | Rationale / acceptance                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| ---- | ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 13.2 | **Net-worth / savings goal** | A user-set target (e.g. "$1M by 2040" or "debt-free by 2030") drawn as a reference line on the forecast chart, with a projected hit/miss and ETA against the current plan. The milestone callouts today are read-only _projections_ (`milestone-helpers.ts`); a goal turns them into something the optimizer and scenarios can be aimed at — directly serving the founding "where should my money go?" question. Pairs with the Phase 10 FI mode (10.3). |

**Portability**

| #    | Work item                             | Rationale / acceptance                                                                                                                                                                                                                                                                                                                                                                                    |
| ---- | ------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 13.3 | **CSV import (round-trip with 11.5)** | Pair the planned CSV _export_ (11.5) with CSV _import_ of positions, so users can bulk-add loans/investments/assets from the spreadsheets they already keep instead of one dialog at a time. Import is JSON-only today (`data-manager.tsx` accepts `.json` only); CSV is the format most users' existing position data actually lives in. Reuses the D8 validation/migration boundary on the parsed rows. |

**Power-user UX**

| #    | Work item                          | Rationale / acceptance                                                                                                                                                                                                                                                                                                               |
| ---- | ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 13.4 | **Quick filters by type & status** | Filtering today is a name/provider substring match only (`filter-helpers.ts`); add quick toggles to filter the positions view by type (loan / investment / cash / property / custom) and by active-scenario membership. Helps users with many positions find a row fast — a small, purely-derived UI addition with no engine impact. |

---

### Phase 14 — Dashboard Insight — _target v2.3_

Surfaced by a June 2026 follow-up UX/codebase review. This phase adds the one
read-only dashboard view the "where is my money?" story is still missing. The
item passes the §5 non-goal filters (client-side, data stays on device, not a
budgeting app); the rationale column says why it earns a slot.

**Dashboard insight (UX / visualization)**

| #    | Work item                           | Rationale / acceptance                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| ---- | ----------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 14.3 | **Net-worth composition breakdown** | The dashboard today is four scalar cards (`net-worth-summary.tsx`) and a time-series forecast chart; there is no _composition_ view answering "what is my money in **right now**?" Add a derived allocation breakdown (donut or stacked bar) of current net worth across investments / cash / property / other assets vs. debt. Purely derived from `summarizePositions`, no engine or schema change, and it directly serves the founding "where does my next dollar go?" framing by showing where the dollars already are. |

---

### Phase 15 — Credibility & Accessibility Follow-ups — _target v2.4_

Surfaced by a July 2026 UX/codebase review. Two items close a stated-but-unplanned
gap and a chart-accessibility gap the earlier reviews left open; two extend the
honesty and onboarding stories. Each passes the §5 non-goal filters (client-side,
data stays on device, not a budgeting app); the rationale column says why each
earns a slot.

**Credibility (extends Phase 9 — Honest Uncertainty)**

| #    | Work item                                   | Rationale / acceptance                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| ---- | ------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 15.1 | **After-tax view toggle**                   | A dashboard toggle applies a flat, user-set _effective_ tax rate to investment **gains** (not principal, and not a tax return), completing the nominal → today's-dollars → after-tax honesty trio. The assumptions panel already advertises this — `assumptions-panel.tsx` reads "an after-tax view is still planned" — but nothing on the roadmap tracks it. Pure post-processing on the nominal forecast, exactly like the Phase 9.2 inflation toggle; no engine change. Resolves the mismatch between the in-app copy and the plan, and stops pre-tax growth from overstating what a taxable account is actually worth. |
| 15.2 | **Assumption sensitivity ("tornado") view** | Deterministic single-variable sweeps: nudge one assumption at a time (return rate, appreciation, inflation) by ±X and rank the levers by how much each moves net worth at the horizon. Monte Carlo (9.1) shows the _random_ spread of outcomes; this shows _which assumption matters most_ — a complementary form of honesty about a fixed-rate projection, telling a user which input is worth getting right. Reuses the existing forecast engine over a small parameter grid; memoized, no Web Worker needed.                                                                                                            |

**Accessibility & visualization (extends Phase 12)**

| #    | Work item                                | Rationale / acceptance                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| ---- | ---------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 15.3 | **Perceptually-accessible chart series** | Chart lines are told apart by **color alone** today — `series-colors.ts` cycles a 10-hue palette by an id hash. Add colorblind-safe hues **and** a non-color channel (dash pattern or per-series marker), and make the legend's hidden/visible state not color-only. Roughly 8% of users can't reliably separate color-only series, and the distinction vanishes in grayscale print (paired with the Phase 11.3/11.6 report/image export). Phase 12 covered motion, keyboard, and live regions but not chart perceptibility. |

**Onboarding UX**

| #    | Work item                                | Rationale / acceptance                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| ---- | ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 15.4 | **Guided first-run & starter templates** | Beyond today's sample data + first-visit notice, offer one-click starter templates ("renter with student loans," "homeowner with a mortgage," "near-retiree") and a short guided tour of the optimizer. The empty state is the highest-friction moment: a multi-position forecast is the product's whole point, and a template lets a newcomer _see_ one — and reach the "where should my next dollar go?" answer — before typing in their own numbers. Purely client-side seed data reusing the sample-data path. |

---

### Phase 16 — Cashflow & Rate Realism — _target v2.5_

Consolidated from four July–August 2026 follow-up reviews (#171, #177, #181,
#186), which each proposed a "Phase 16" and overlapped on several items; the
union is de-duplicated and re-sequenced across Phases 16–18 by theme and size.
This first phase is the **engine-touching** set: the forecast currently drops
freed cash flow when a debt retires, holds every rate fixed for the whole
horizon, and assumes a monthly cadence — limitations the app itself advertises
in `assumptions-panel.tsx`, which is the same in-app-copy-vs-plan mismatch that
earned 15.1 its slot. Each item passes the §5 non-goal filters (client-side,
data stays on device, not a budgeting app); the rationale column says why each
earns a slot. **Every item here touches the forecast/amortization math, so the
Math Correctness Charter (§4) applies** — cited reference tests, upheld
invariants, and 100% `src/helpers/**` coverage.

**Forecast credibility (extends Phase 9 — Honest Uncertainty)**

| #    | Work item                                  | Rationale / acceptance                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| ---- | ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 16.1 | **Freed-cashflow modeling after payoff**   | When a loan retires within the horizon, `forecastLoan` holds its balance at 0 (`forecast-helpers.ts:129`) but the freed monthly payment is redirected **nowhere** — so paying a debt off early shows no net-worth benefit beyond interest saved, which is why a user reported "my net worth ends the same" (#168). Redirect a retired loan's freed payment to a user-chosen destination (cash / a chosen investment / the next debt). Extends the Phase 10.2 snowball "freed-payment redirection" to the _terminal_ case (the last or only debt, and a standalone loan) and to a savings destination, and makes the optimizer's debt-vs-invest ranking value early payoff correctly. **Partly shipped in v1.15.0 (#168):** a freed payment now builds up as cash; choosing an investment or the next debt as the destination is still open. |
| 16.2 | **Scheduled rate changes (ARM/promo)**     | The forecast holds every loan rate fixed for the whole horizon (`forecastLoan` amortizes on a single `Loan.InterestRate`), and the assumptions panel openly says so — "no rate changes, ARM resets, or promo expiries" (`assumptions-panel.tsx:20`). That is an **advertised limitation with no roadmap item tracking it**. Add an optional ordered list of dated rate changes (effective date → new rate) the engine steps through, so ARMs, promo-rate balance transfers, and HELOC resets amortize with the rate they will actually carry. The fixed-rate case stays the default; deterministic, backend-free, on the shared monthly axis.                                                                                                                                                                                               |
| 16.3 | **Refinance comparison**                   | Refinancing a mortgage or auto loan is one of the highest-dollar "where does my money go?" decisions, and today it is only reachable by cloning a loan and eyeballing two rows — the code even calls clone the "refinance/what-if" path (`Body.tsx:238`). Model replacing a loan with a new rate/term (optionally rolling closing costs into the balance) and compare payoff date, lifetime interest, break-even month, and net worth at horizon **before vs. after** — the same _"is this worth it?"_ framing as the 9.3 enhancement-ROI calculator. Distinct from the Phase 10.1 life-event timeline: it re-terms a position rather than adding a dated event. Reuses `forecastLoan` and the 16.2 rate model.                                                                                                                             |
| 16.4 | **Biweekly / accelerated payment cadence** | The amortization and forecast engines assume a **monthly** payment cadence; a biweekly schedule (26 half-payments ≈ one extra monthly payment per year) is among the most common real payoff accelerators and today can only be faked by hand-inflating `MonthlyPayment`. Add a payment-frequency option to the loan and convert it to a monthly-equivalent on the existing axis, with charter reference tests against a published biweekly amortization table.                                                                                                                                                                                                                                                                                                                                                                             |

**Planning & goals (extends Phase 13)**

| #    | Work item                    | Rationale / acceptance                                                                                                                                                                                                                                                                                                                                                                                                                       |
| ---- | ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 16.5 | **Goal contribution solver** | The Phase 13.2 goal draws a target line and reports a projected hit/miss; the milestones (`milestone-helpers.ts`) are read-only projections. Users hit a goal by asking the **inverse** question — "what monthly contribution (or extra payment) reaches $X by date Y?" A closed-form/bisection solver over the existing engine answers it directly, turning a goal from a verdict into a plan and feeding the optimizer and FI mode (10.3). |

---

### Phase 17 — Deeper What-Ifs — _target v2.6_

The second consolidated slice: the what-if surface is **shallower than the
optimizer's** — scenarios are additive-only, compare one at a time, can't be
edited from the UI even though the edit path is already built, and the
assumptions behind a projection aren't user-tunable. No item here changes the
engine; all are wiring, post-processing, or derived views over results the
engine already produces.

**What-if depth (extends Phase 4 — Scenarios)**

| #    | Work item                                    | Rationale / acceptance                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| ---- | -------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 17.1 | **Surface scenario edit & clone**            | Scenario editing is already built end-to-end — the reducer's `UpdateScenario`, the context's `updateScenario`, and the builder dialog's edit mode (its optional `scenario` prop, "Edit scenario" / "Save scenario" labels) — but **nothing in the UI reaches it**: `scenario-bar.tsx` only creates, activates, and deletes. Wire an Edit affordance onto each scenario chip and add clone. Every other first-class entity (loan / investment / asset) can be edited and duplicated; the scenario — which the app itself calls "real work" — is the one object a user must delete and rebuild to change one number. Cheap wiring of an existing capability. |
| 17.2 | **Multi-scenario overlay & compare**         | `activeScenarioId` holds a single id and the chart overlays exactly one scenario's dotted lines, so a user who builds "aggressive payoff" and "max investing" can't see them together. Let the chart overlay 2+ saved scenarios and add a comparison table (net worth at +5/+10/+30y, interest saved, debt-free date), turning isolated what-ifs into the head-to-head the founding "which path?" question asks for. The optimizer already ships an equivalent for its presets (`optimizer/strategy-comparison.tsx`); scenarios have none. Purely derived, no engine change.                                                                               |
| 17.3 | **Reduction / pause scenarios (negative Δ)** | Scenario inputs are additive-only — every field is an "extra" payment or contribution (`scenario-model.ts`, `ExtraLoanPayments` / `ExtraContributions`), so the builder can model a windfall but not a **cutback**. Allow a negative delta (down to pausing a contribution or lowering a payment) so a user can model a job loss, sabbatical, or 401(k) pause — the downside what-if that matters most for planning. Smaller and nearer-term than the Phase 10.1 life-event timeline, and reuses the existing scenario engine and impact summary.                                                                                                          |
| 17.4 | **Combined & stepped optimizer budget**      | The optimizer's budget is an exclusive toggle between "per month" and "one-time" (`optimizer-panel.tsx`), so a user with both a monthly surplus and a windfall ("$500/mo _plus_ a $10k bonus") can't rank them together, and the recurring amount can't grow — even though investments already model contribution step-ups. Let one search consider a recurring + one-time budget (optionally stepping up), matching how real surpluses arrive.                                                                                                                                                                                                            |

**Assumptions & reading the chart (extends Phase 9.2 / Phase 12)**

| #    | Work item                          | Rationale / acceptance                                                                                                                                                                                                                                                                                                                                                                                             |
| ---- | ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 17.5 | **User-adjustable inflation rate** | The "today's dollars" view deflates at a hardcoded `DEFAULT_INFLATION_PCT = 3`/yr that `assumptions-panel.tsx` even advertises, with no way to change it — a user who assumes 2% or 4% can't. A single rate input (pure post-processing on the nominal forecast, exactly like the Phase 9.2 toggle itself; no engine change) makes the real view honest to the user's own assumption. Extends Phase 9.2.           |
| 17.6 | **Zoom/pan & pinned date cursor**  | The forecast chart's only time control is the fixed 5Y/10Y/30Y/Full toggle (`forecast-chart.tsx`); there is no drag-to-zoom, pan, or pinned vertical cursor to read every series' value at one chosen month. On a 30-year line users can't focus on years 12–15 or lock a readout at a specific date. Adds close-reading of the projection without leaving the app; distinct from the planned image export (11.6). |

---

### Phase 18 — Position Control, Tracking & Data Safety — _target v2.7_

The remainder of the consolidated union: per-position control and context that
never reached parity across position types, the one honesty view the "trust the
numbers" thesis is still missing (plan vs. reality), two data-safety gaps at the
import/backup boundary, and the performance work the growing overlay count
implies.

**Position control & context**

| #    | Work item                                   | Rationale / acceptance                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| ---- | ------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 18.1 | **Include / exclude a position**            | A per-position _"include in net worth"_ toggle that keeps the row and its data but drops it from the projection, so a user can see net worth **with and without** a position — a car loan they are about to retire, a speculative holding — without deleting it and re-entering it later. Distinct from the planned 13.4 quick-filters, which filter the _table view_ rather than the _math_; purely derived, one boolean of new state, no engine change. |
| 18.2 | **Notes & context parity for loans & cash** | The per-holding note / reference-link affordance (9.4) exists only for investments and property (`ResearchLinks` on `Asset`); loans and cash accounts have no freeform note for the context that actually governs them — _"0% until Mar 2027," "CD matures 2026-09," "recast after $10k principal."_ Extend the same on-device, never-fetched note/link model to every position type. Small, in-character, no math impact.                                |

**Progress tracking (honest "am I on track?")**

| #    | Work item                                 | Rationale / acceptance                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| ---- | ----------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 18.3 | **Net-worth snapshots & actuals overlay** | The dashboard shows four scalar cards (`net-worth-summary.tsx`) and a forward-looking forecast, but nothing records where net worth **actually was** over time, so a user can't tell whether they are tracking to plan. Let the user capture dated net-worth snapshots (opt-in, on-device) and plot them as points against the forecast line. This is a single scalar over time — **not** transactions, categories, or budgets — so it stays inside the §5 line, and it is distinct from the deferred "balance check-ins" (which re-anchors each position's balance); this compares plan vs. reality. |

**Data safety & portability**

| #    | Work item                                  | Rationale / acceptance                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| ---- | ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 18.4 | **Backup staleness reminder**              | Data lives in `localStorage` and the only durable copy is a manual JSON export; nothing records or surfaces when the user last exported, so there is no nudge before browser-storage loss. A lightweight "last backed up N days ago · export now" indicator closes the gap between opt-in persistence and a real off-device copy. Complements the planned unsaved-changes guard (13.1), which only covers the persistence-**off** case.                                         |
| 18.5 | **Selective import & conflict resolution** | JSON import commits the entire pending file at once (`data-manager.tsx`) and an Id collision always silently overwrites the existing entity — the preview dialog only _lists_ items, with no way to deselect them, so a file that shares one Id forces overwriting it to import anything else. Add per-item checkboxes and a keep-mine / keep-theirs / keep-both choice on collisions, so a merge can't clobber data the user meant to keep. Reuses the D8 validation boundary. |

**Performance / technical**

| #    | Work item                          | Rationale / acceptance                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| ---- | ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 18.6 | **Shared memoized forecast cache** | The deterministic net-worth forecast is recomputed independently by the chart, milestones, Monte Carlo overlay, strategy comparison, the planned tornado sweeps (15.2), and every scenario added to the 17.2 overlay — a redundancy that grows with each new view. A single inputs-keyed memo layer over `forecastNetWorth` would cut the repeated recompute and keep interaction smooth on large position sets **without changing any result**. Upholds D3 (one engine); not user-visible. |

---

### Phase 19 — Input Integrity & Quality Guardrails — _target v2.8_

This phase and Phases 20–21 consolidate eight August–September 2026 follow-up
reviews (#193, #196, #198, #205, #209, #212, #216, #220). Each of those PRs
proposed a competing "Phase 19", and they overlapped heavily: six proposed
passphrase-encrypted export, and five proposed a shared import ↔ form
validation schema. The 36 proposed rows reduce to 21 distinct items, split by
theme as in #186. Three proposals are not carried forward because the v1.14.3
bug sweep (#226) already shipped them: the correctness bug burndown, Monarch
account-name disambiguation (#167), and making the dashboard commitments match
the forecast (#173, #179).

The bug sweep fixed every instance of the "uneditable round-trip" class, but
only one at a time. This first phase makes that class impossible by
construction, and extends the §4 "executable proof" discipline from the math to
the input boundary and to accessibility. Each item passes the §5 non-goal
filters (client-side, data stays on device, not a budgeting app); the rationale
column says why each item earns a slot.

**Data integrity (the input-boundary analogue of §4)**

| #    | Work item                                                                  | Rationale / acceptance                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| ---- | -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 19.1 | **Single shared validation schema (import ↔ form parity by construction)** | The JSON import boundary (`data-helpers.ts`) and the edit-form validators (`validation-helpers.ts`) enforce the same rules in **two hand-synced places**, and they kept drifting apart. That drift is the source of a whole bug class: import accepted a value the form then rejected (#184, #194, #201), the form accepted what import rejected (#183, #223), and malformed raw JSON threw a raw `TypeError` (#175, #178, #202). v1.14.3 fixed every known instance one at a time. Define **one schema/parser per model that both boundaries call**, with the import side owning the raw-shape guards the forms never need, so a rule cannot exist on only one side. No schema-version bump; pure (D7) and routed through the D8 migration ladder unchanged. |
| 19.2 | **Import → edit round-trip & lossless-converter harness**                  | Nothing asserts the invariant behind 19.1: anything `importFromJson` accepts, the edit form can open and re-save, and every convert/clone path keeps all fields (the #172 research-link loss) and keeps distinct inputs distinct (the #167 Monarch collapse). Add fast-check property tests over generated loans, investments and assets, wired into CI, so a future change that reopens the drift fails the build. Reuses the Charter's layer-3 property-test tooling.                                                                                                                                                                                                                                                                                       |

**Accessibility & visual quality (extends Phases 12 / 15)**

| #    | Work item                                                     | Rationale / acceptance                                                                                                                                                                                                                                                                                                                                                         |
| ---- | ------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 19.3 | **Automated accessibility regression tests (axe-core in CI)** | The accessibility work of Phases 6, 12 and 15 has **no automated guardrail**, so a dropped label or a contrast regression can merge silently. Add `axe-core` assertions over the key surfaces (dashboard, forms, the chart's table fallback, dialogs) in the existing Vitest/Playwright suites.                                                                                |
| 19.4 | **Text-scaling & high-contrast support**                      | Phase 12 covered motion, keyboard and live regions, and 15.3 covered chart color. Nothing tracks reflow at 200% zoom or a large OS font size (WCAG 1.4.4 / 1.4.10), or the OS high-contrast preference (`prefers-contrast`, forced-colors). Audit for fixed-`px` layouts that clip when text is scaled, and honor the high-contrast signal in the MUI theme. No engine impact. |
| 19.5 | **Visual-regression guard on key views**                      | The forecast chart, dashboard and tables/cards in light and dark mode have only one smoke E2E (`e2e/smoke.spec.ts`) and no snapshot guard, so a clipped legend or a broken dark-mode contrast can ship silently. Add a small Playwright screenshot baseline over a few seeded, deterministic views. Test-only.                                                                 |

---

### Phase 20 — Privacy & Data Resilience — _target v2.9_

The headline promise is "your numbers never leave your device", but today the
on-device copy and the export are plaintext, there is one dataset with no
history, and two tabs can silently overwrite each other. This phase hardens the
promise at rest and makes local data recoverable. Everything here is
client-side with no backend and no key escrow.

| #    | Work item                                                  | Rationale / acceptance                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| ---- | ---------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 20.1 | **Passphrase encryption (export, and optionally at rest)** | Proposed by six of the eight reviews. `saveData` writes plaintext JSON to `localStorage`, and the export is an unencrypted `.json` file. Anyone with the browser profile or the file (a shared computer, a synced drive, an email attachment) can read the whole balance sheet. Offer an opt-in passphrase that encrypts the export, and optionally the persisted blob, with Web Crypto (AES-GCM + PBKDF2). **Acceptance:** a versioned envelope that carries its salt, nonce and KDF parameters; a wrong passphrase or tampered file fails loudly; plaintext import keeps working; and a clear warning that a forgotten passphrase is unrecoverable. Plaintext stays the default for portability. |
| 20.2 | **"Clear all data now" control + optional idle auto-lock** | Today the only way to wipe data is to toggle persistence off (`persistence-toggle.tsx`), which is indirect. Add a confirmed (soft-undo) _clear-all_ action and an opt-in "auto-clear after N minutes idle" for shared machines. Pairs with 20.1.                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| 20.3 | **Rolling on-device backup history**                       | Recovery today is a single-step soft-undo or a manual export. A bad import, or a mass delete confirmed past the snackbar, has no fallback. Keep the last _N_ committed states in a bounded `localStorage` ring (opt-in with persistence) and offer a "restore a previous version" picker. This differs from 12.4 (a single edit undo), 18.3 (snapshots on one timeline) and 18.4 (a reminder to export).                                                                                                                                                                                                                                                                                           |
| 20.4 | **Multi-tab state synchronization**                        | With persistence on, `use-persistence.ts` writes but never subscribes to the `storage` event. Two open tabs each hold a stale copy, and whichever saves last silently overwrites the other. Subscribe to the event and reconcile (or prompt) when another tab commits.                                                                                                                                                                                                                                                                                                                                                                                                                             |
| 20.5 | **Named on-device profiles**                               | Only one dataset persists (the single `pathwise:data` key). Modeling a second household, or a "current" vs. "planned" life, means juggling exports. Add named, switchable profiles kept on-device, reusing the existing serialization and the D8 boundary. This differs from 11.1 (a shareable snapshot link) and 18.3 (points on one timeline).                                                                                                                                                                                                                                                                                                                                                   |

---

### Phase 21 — Decision Depth & Insight — _target v2.10_

This phase deepens the founding "where should my next dollar go?" question and
makes the forecast easier to read. Items that touch the forecast math
(21.3, 21.5) fall under the **Math Correctness Charter (§4)**: cited
reference tests, upheld invariants, and 100% `src/helpers/**` coverage.

**Dashboard insight (extends Phase 14)**

| #    | Work item                          | Rationale / acceptance                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| ---- | ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 21.1 | **Key financial ratios strip**     | Merges three reviews' versions. The dashboard shows four raw scalars and (with 14.3) a composition view, but none of the _relationships_ that answer the debt-vs-invest question. The most on-point is the balance-weighted average loan rate beside the balance-weighted expected investment return. Alongside it: debt-to-assets, loan-to-value (already computed for PMI), cash runway (cash ÷ monthly commitments), and debt-to-income (commitments ÷ the salary already captured for the 401(k) match). Every ratio needs an explicit empty state (an em dash, never `NaN` or a misleading `0%`). Derived from existing inputs only, with no expense tracking, so it stays inside §5. |
| 21.2 | **Live, linked assumptions panel** | `assumptions-panel.tsx` states its assumptions as fixed copy. That copy will contradict the live settings once 15.1 (after-tax) and 17.5 (inflation) become adjustable. Make each line read the user's actual setting and link to the control that changes it. Showing the Monte Carlo state means lifting it out of `ForecastChart` into shared state. Sequence after 15.1 and 17.5.                                                                                                                                                                                                                                                                                                      |

**Forecast credibility (extends Phases 9 / 15 / 16)**

| #    | Work item                                         | Rationale / acceptance                                                                                                                                                                                                                                                                                                                                                |
| ---- | ------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 21.3 | **Investment fee / expense-ratio drag**           | Investments grow at a single gross `AverageReturnRate`, so a fund's expense ratio or an advisor's AUM fee (often 0.5–1.5%/yr) is invisible. Add an optional annual cost that nets against the return, extending the nominal → today's dollars → after-tax honesty chain with an after-fee link. A small engine change.                                                |
| 21.4 | **Per-account tax treatment (extends 15.1)**      | The planned 15.1 after-tax view applies one flat rate to all gains. A Roth or 401(k) balance is taxed nothing like a taxable brokerage account. Add a per-investment tag (**taxable / tax-deferred / tax-free**) so the 15.1 haircut only applies where it should. Still post-processing on the nominal forecast, and still not tax advice. Ships with or after 15.1. |
| 21.5 | **Asset-side scheduled rate changes & glidepath** | 16.2 adds dated rate changes for **loans only**. Assets still project at one fixed `GrowthRate`: a CD or HYSA whose promo APY steps down, a portfolio that de-risks toward retirement, a cooling property market. Give assets the same optional ordered list of dated rate changes. Deterministic, on the shared monthly axis.                                        |

**New decision tools (extends the founding "where should my money go?")**

| #    | Work item                                                | Rationale / acceptance                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| ---- | -------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 21.6 | **Emergency-fund / cash-runway target in the optimizer** | The optimizer ranks debt vs. invest but has no notion of the cash buffer that conventional guidance funds first. Add one user-set "months of essential expenses" target. It is **a single scalar, not a budget**, in the same way the employer-match % is a single input. It flags when liquid cash is below target, and the optimizer can prioritize topping it up.                                                                                         |
| 21.7 | **Rent vs. buy comparison**                              | Buying a home is the largest "where should my money go?" decision most users face, and PathWise already models both sides (a mortgage with appreciation, and an investment growing the difference). Add a comparison of down payment + monthly outlay vs. renting and investing the gap. It reports net worth at the horizon and the break-even year, in the same "is this worth it?" framing as 9.3 and 16.3. Reuses `forecastLoan` / `forecastInvestment`. |

**Chart reading (extends Phases 12 / 17)**

| #    | Work item                               | Rationale / acceptance                                                                                                                                                                                                                                                                                     |
| ---- | --------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 21.8 | **Optional logarithmic net-worth axis** | On a linear 30-year compounding curve, the early years are crushed and differences in growth _rate_ stay unreadable until late in the horizon. An opt-in log scale draws constant-growth lines straight. Display-only; complements 17.6 zoom/pan, and keeps the "view as table" fallback for exact values. |

---

### Phase 22 — Loan-Structure & Income Realism — _target v2.11_

Consolidated from eight October–November 2026 follow-up reviews (#234, #239,
#246, #250, #251, #256, #258, #261), which each proposed a competing "Phase 22"
and overlapped heavily — seven proposed debt consolidation, five proposed
retirement income streams, and four each proposed a recast and an
interest-only/balloon structure. The union is de-duplicated and re-sequenced
across Phases 22–23 by theme and size, exactly as #186 consolidated the Phase 16
proposals and #228 the Phase 19 proposals. Two proposed rows are **not** carried
forward because they are already shipped: multi-select / bulk row actions
(`components/bulk-actions-toolbar.tsx` + `hooks/use-row-selection.ts`, wired into
`holding-table.tsx`) and a bundle-size budget (`scripts/check-bundle-size.mjs`,
`npm run check:size`).

This first phase is the **engine-touching** set: the `Loan` model carries one
fixed-term, fully-amortizing structure, and the retirement/FI story (10.3) models
spending out but no income in. **Every item here touches the forecast/amortization
math, so the Math Correctness Charter (§4) applies** — cited reference tests,
upheld invariants, and 100% `src/helpers/**` coverage. Each passes the §5 non-goal
filters (client-side, data stays on device, not a budgeting app, not tax advice);
the rationale names the adjacent planned item it is distinct from.

**New debt & loan structures (extends Phase 16 — Cashflow & Rate Realism)**

| #    | Work item                                         | Rationale / acceptance                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| ---- | ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 22.1 | **Debt consolidation (N → 1)**                    | Seven of the eight reviews proposed this. 16.3 refinances **one** loan (1→1); folding several balances (cards, a personal loan, a car note) into one new loan is the most common high-dollar debt move and can only be faked today by deleting rows and re-entering the result. Model combining N selected loans into one (balances summed, optional fee rolled in, originals retired) and compare blended-vs-new rate, lifetime interest, payoff date, and net worth at horizon before vs. after — the "is this worth it?" framing of 9.3 / 16.3. Reuses `forecastLoan`. |
| 22.2 | **Loan recast (re-amortization)**                 | After a lump-sum principal payment a lender can recast — re-amortize the lower balance over the **remaining** term at the **same** rate, cutting the payment while keeping maturity. The roadmap names it only as a free-text note example (18.2, "recast after $10k principal"). Distinct from 16.3 refinance (new rate/term, closing costs) and from an extra one-time payment (keeps the payment, shortens the term). Model a dated recast and compare payment, lifetime interest, and net worth; charter reference tests against a published recast table.            |
| 22.3 | **Interest-only / balloon / deferred structures** | The engine amortizes P&I for the whole term and treats a payment below the monthly interest as the error case (`loan-helpers.ts`), so HELOC draw periods, construction and balloon loans, and deferred/graduated student loans can only be faked. Add an optional per-loan structure (interest-only window → amortize; balloon due at `EndDate`; deferred/ramping early payments) the engine steps through on the shared axis. Distinct from 16.2 (rate changes), 16.3 (refinance), 16.4 (cadence); fully-amortizing stays the default.                                   |
| 22.4 | **Revolving / credit-card debt type**             | The `Loan` model is fixed-term only; a card or line of credit has no term and a payment set as a percent of the balance (or a floor), so the highest-rate debt most users hold is faked as a short fake-term loan and the optimizer's debt-vs-invest ranking — the founding question — scores it wrong. Add a revolving type: balance, APR, and a minimum-payment rule (greater of X% or $Y), amortized to payoff.                                                                                                                                                        |
| 22.5 | **Prepayment penalty**                            | The freed-cashflow (16.1) and refinance (16.3) "is early payoff worth it?" math assume retiring a loan early is free, but some mortgages and auto/private loans charge a penalty (flat, % of balance, or N months' interest, often with an expiry), so the app **overstates** the benefit exactly where the decision is closest. Add an optional penalty the payoff, refinance and optimizer scoring net against. No-penalty stays the default.                                                                                                                           |

**Retirement & income realism (extends Phase 10.3 — Retirement / FI mode)**

| #    | Work item                                       | Rationale / acceptance                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| ---- | ----------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 22.6 | **Retirement income streams**                   | Five of the eight reviews proposed this. The planned FI mode (10.3) sizes a spending drawdown but models **no income in** — Social Security, a pension, an annuity, rental income — so every FI / coast-FI date it produces overstates what the user must save. Add optional dated streams (start date/age, monthly amount, optional COLA, optional end) that net against drawdown on the shared axis. Not tax advice — it offsets spending, it computes no benefit. Prerequisite for an honest 10.3. |
| 22.7 | **Contribution as % of salary + salary growth** | `AnnualSalary` is already captured for the 401(k) match cap, but contributions are a flat dollar amount and salary never changes. Real savings are usually a percentage of pay that rises with pay. Add an optional "contribute X% of salary" mode and an optional salary-growth rate so contributions **and** the match cap (8.1) scale over the horizon. Extends the existing step-up machinery.                                                                                                    |
| 22.8 | **Income-producing property / asset net yield** | A property `Asset` grows only by appreciation (`GrowthRate`), so a paid-off rental and an empty lot that appreciate alike look identical. Add an optional **net annual yield** (one rate, net of costs — not rent/expense tracking) that accrues to cash in the roll-up, exactly as a loan's freed payment does post-16.1. One input on the existing model, deterministic.                                                                                                                            |

---

### Phase 23 — Insight, Workflow & Product Quality — _target v2.12_

The derived / UI remainder of the same eight-review consolidation: none of these
touch the forecast math (all are post-processing, derived views, or
presentation over results the engine already produces), so they follow the
correctness-first Phase 22 work. Each passes the §5 non-goal filters; the
rationale names the adjacent planned item it is distinct from.

**Goals & decision tools (extends Phase 13 / Phase 21)**

| #    | Work item                        | Rationale / acceptance                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| ---- | -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 23.1 | **Multiple concurrent goals**    | The planned goal (13.2) is **singular** — one target drawn as one reference line. Real plans juggle several at once (emergency fund **and** a down payment **and** a retirement number), each with its own date and ETA. Generalize 13.2 to a small list of named goals, each with a projected hit/miss and ETA, listed on the dashboard. Reuses the 13.2 reference-line and 16.5 solver per goal; purely derived. Sequence after 13.2.                                                                    |
| 23.2 | **Contribution-limit awareness** | With the per-account tax tags from 21.4 in place, a **tax-deferred** or **tax-free** holding has a statutory annual cap. A plan that contributes past it is silently infeasible. Add a non-blocking informational flag when a tagged holding's annual contributions exceed the limit for its type — a factual limit lookup, exactly like the HPA 80%-LTV PMI rule the loan model already encodes, **not** tax advice. A small versioned table; no filing, return, or deduction logic. Sequence after 21.4. |

**Dashboard & forecast insight (extends Phases 9 / 14)**

| #    | Work item                                    | Rationale / acceptance                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| ---- | -------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 23.3 | **Net-worth change attribution (waterfall)** | 14.3 shows **what** net worth is in right now and 21.1 shows the relationships, but neither shows **why** it moves year to year. Decompose a period's net-worth change into contributions, investment/asset growth, principal paid down, and interest/fees paid, so a user can see whether a gain comes from saving or from the market (and avoid over-crediting "the market"). Decomposes the forecast's **own** movement, not transactions, so it stays inside §5. Derived from `forecastNetWorth` / `summarizePositions`; no engine change. |
| 23.4 | **Natural-language forecast & plan summary** | The chart has a "view as table" fallback and 10.4 plans per-number "show the math" popovers, but no plain-language synopsis of the whole projection ("net worth grows from $X to $Y by 2056; debt-free Mar 2031; the largest driver is investment growth"). Both an insight and an accessibility win — it gives screen-reader users and newcomers the gist without parsing a 360-row table. Distinct from 10.4 (per-number) and the raw table fallback; derived, no engine change.                                                             |

**Organization & power-user UX (extends Phases 12 / 13)**

| #     | Work item                                    | Rationale / acceptance                                                                                                                                                                                                                                                                                                                                                                                                          |
| ----- | -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 23.5  | **User-defined tags / groups**               | Positions group only by their built-in `AssetType` today. Add an optional freeform tag/group label per position ("retirement," "spouse," "house fund") with per-group net-worth subtotals and optional grouped chart series. Distinct from 13.4 (filters the built-in type), 20.5 (separate datasets), and 21.4 (a tax-treatment tag only). One optional `string[]` through the D8 ladder; subtotals derived, no engine change. |
| 23.6  | **Custom position ordering (pin & reorder)** | Ordering is column-sort only (`sort-helpers.ts`); a user can't pin the mortgage to the top or keep a stable chosen order. Add per-collection drag/move-up-down reordering and a pin, persisted on-device, keyboard-accessible. Distinct from 13.4 (hides rows) — this orders the rows a user keeps. Derived UI state, no engine change.                                                                                         |
| 23.7  | **Customizable table columns**               | The tables ship search, filter, bulk actions and virtualization, but a fixed column set — a user with many positions can't hide unused columns or surface a secondary field (rate, LTV, true payment). Add per-table show/hide (optional reorder) with an on-device preference. Distinct from 13.4 (filters rows); derived, no engine change.                                                                                   |
| 23.8  | **Display & number-format preferences**      | Currency always renders to the cent (`format-helpers.ts`), which is visual noise on a large balance sheet. Add opt-in, on-device preferences — hide cents, compact magnitudes ($1.2M) in tables, or a chosen precision. A presentation layer over the existing formatters; locale/multi-currency stays out of scope per the note below.                                                                                         |
| 23.9  | **Grouped / aggregate chart series**         | The chart draws one line per position plus net worth; with many holdings the legend is crowded and the per-category trend is lost. Add an opt-in grouped view that collapses lines into category aggregates (all investments / all loans / cash / property) while keeping the net-worth line — the time-series complement to the 14.3 composition snapshot. Derived, no engine change.                                          |
| 23.10 | **In-page section navigation (jump-to)**     | The app is one long scroll (positions → optimizer → forecast → scenarios) with only the skip-to-main link (`App.tsx`) as an aid. Add a lightweight sticky section nav / anchor menu — discoverable for mouse and touch users and present without a keystroke, complementing (not duplicating) the planned `Ctrl/Cmd-K` palette (12.3). No engine change.                                                                        |

**Accessibility (extends Phases 12 / 15 / 17)**

| #     | Work item                                | Rationale / acceptance                                                                                                                                                                                                                                                                                                                                             |
| ----- | ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 23.11 | **Keyboard-navigable chart data cursor** | 17.6 adds a mouse-driven pinned cursor and 15.3 adds non-color series cues, but there is no **keyboard** path to read a series' value at a chosen month — the only non-pointer route is the separate table fallback. Make the data cursor focusable and arrow-key steppable, announcing the focused month/value via the 12.1 live region. Test-only engine impact. |

**Product quality (purely client-side)**

| #     | Work item                                                | Rationale / acceptance                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| ----- | -------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 23.12 | **In-app "What's new" / release notes**                  | `CHANGELOG.md` is maintained carefully but never surfaced in-app, so a returning user never discovers what shipped since their last visit (Monte Carlo, the inflation toggle, enhancement ROI, freed cashflow). Show a dismissible panel keyed to the `package.json` version on the first load after an update, sourced from the bundled changelog. On-device dismissal state. Complements 15.4 (which targets **new** users — this targets **returning** ones).                                    |
| 23.13 | **One-click diagnostic capture from the error fallback** | When the error boundary catches a crash (`app-error-fallback.tsx`), the user has no structured way to report it, yet the project's quality loop runs on precise, reproducible reports. Add a "copy diagnostic" action bundling the app version and error/stack, with an **opt-in**, redacted-by-default state snapshot (shapes and counts, not values). Strictly manual — nothing is auto-sent, nothing leaves the device — upholding the privacy promise while making a failing case easy to file. |
| 23.14 | **Route & chart code-splitting**                         | The bundle **size** is already budgeted (`check:size`) but shipped as one eager chunk, so the heaviest dependencies — `@mui/x-charts`, the data-manager dialog, the optimizer worker — load on first paint even though the first-run user sees only an empty state. Lazy-load those surfaces (`React.lazy` / dynamic import) to cut time-to-interactive. Distinct from 18.6 (which memoizes _compute_) — this trims _payload_. Build-only, no result change.                                        |

---

### Considered but not currently planned

Reviewed against the roadmap and intentionally **not** scheduled. Recorded here so
the decision is explicit and these aren't re-proposed without new justification.

- **Locale & multi-currency display** — making `format-helpers.ts` (today hardcoded
  to `en-US`/`USD`) honor a selected/detected locale and currency symbol. A real
  gap for non-US users, but **not currently planned support**; revisit only on
  demonstrated demand.
- **Balance check-ins** — a periodic prompt to refresh each position's real current
  balance (`Loan.CurrentAmount` / `Investment.CurrentValue`) to keep the
  today-anchor tied to reality. **Not currently planned support.** The underlying
  `CurrentValue` drift is tracked directly as bugs #110 and #125.

---

## 6. Sequencing at a Glance

Phases 0–8 have shipped (v0.7.0 → v1.2); the per-release record is in the [CHANGELOG](./CHANGELOG.md). What remains:

```
Phase 9  Honest Uncertainty               v1.3   (builds on the Phase 7 property model)
Phase 10 From Calculator to Plan          v1.4
Phase 11 Beyond Personal                  v2.0
Phase 12 Accessibility & Interaction Polish  v2.1
Phase 13 Data Safety & Goal-Setting       v2.2
Phase 14 Dashboard Insight                v2.3
Phase 15 Credibility & Accessibility Follow-ups  v2.4  (July 2026 review)
Phase 16 Cashflow & Rate Realism          v2.5   (Jul–Aug 2026 reviews)
Phase 17 Deeper What-Ifs                  v2.6   (Jul–Aug 2026 reviews)
Phase 18 Position Control, Tracking & Data Safety  v2.7  (Jul–Aug 2026 reviews)
Phase 19 Input Integrity & Quality Guardrails  v2.8  (Aug–Sep 2026 reviews)
Phase 20 Privacy & Data Resilience       v2.9   (Aug–Sep 2026 reviews)
Phase 21 Decision Depth & Insight        v2.10  (Aug–Sep 2026 reviews)
Phase 22 Loan-Structure & Income Realism v2.11  (Oct–Nov 2026 reviews)
Phase 23 Insight, Workflow & Product Quality  v2.12  (Oct–Nov 2026 reviews)
```

Rationale for the order: completeness (the true net-worth line) shipped in Phase 7 and answer quality in Phase 8, so what's left is statistical honesty, then planning, then distribution, then accessibility & interaction polish on the now-complete surface, then a data-safety/goal-setting follow-up from the v2.x review, then a dashboard-insight follow-up that adds the last read-only "where is my money?" view, then a credibility/accessibility follow-up that finishes the after-tax honesty trio, makes the chart perceptible without color, and lowers the empty-state barrier. Phases 16–18 consolidate four overlapping July–August 2026 reviews and stay in that order for the same reason the earlier ones do — **correctness first**: 16 retires the engine limitations the app already advertises (freed cash flow after payoff, fixed rates, monthly-only cadence) and makes goals solvable, because every later view inherits those numbers; 17 then deepens the what-if surface on top of a forecast worth comparing; and 18 closes the per-position control, plan-vs-reality tracking, and data-safety gaps, plus the memoization the added overlays make worthwhile. Phases 19–21 consolidate eight overlapping August–September 2026 reviews, and follow the same principle: 19 first makes the input boundary and the UI provably correct (parity by construction, round-trip and accessibility guardrails), because every later feature adds inputs; 20 then hardens the privacy promise and makes local data recoverable; and 21 adds the insight, credibility and decision tools that build on a trustworthy foundation. Phases 22–23 consolidate eight overlapping October–November 2026 reviews (#234, #239, #246, #250, #251, #256, #258, #261) and keep the same **correctness-first** split: 22 retires the last single-structure limitations in the loan engine (consolidation, recast, interest-only/balloon/deferred, revolving debt, prepayment penalty) and gives the planned FI mode a real income side (streams, salary-scaled contributions, income-earning assets), because every later view inherits those numbers; 23 then adds the derived insight, goal, organization, accessibility and product-quality work that sits on top of a forecast worth reading.

---

## 7. Working Agreements (from repo conventions)

- Every PR: `npm test`, `npm run build`, `npm run check:lint`, `npm run check:format` green.
- New business logic lands in `helpers/` with unit tests; UI stays thin.
- **Math Correctness Charter (§4) is non-negotiable**: math-touching PRs ship with cited reference tests, uphold the invariants, and keep `src/helpers/**` at 100% line+branch coverage; math bugs get a failing regression test before the fix.
- Semver bump in `package.json` for behavior changes; update `.github/copilot-instructions.md` and README when structure changes.
- Keep models input-only; derived data is computed, never stored.
