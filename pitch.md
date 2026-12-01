# Ballast — Pitch Source Document

**Written for:** the Ballast maintainer, who will design the slides and present them in their own voice.

**How this file works.** CLAUDE.md (§0.3, §13) forbids AI-written presentation scripts and narration, because the hackathon rubric marks down AI-produced presentations. By your decision, the **Speaker Notes** and **Transition** fields below are facts and talking points, not scripted prose. You write the sentences. Everything else (headlines, slide content, visual direction, timings) is written out in full.

**Evidence date.** Test results were run on 2026-11-30 for this document. Market figures come from web searches on the same day and are marked for manual verification at the end.

**Hackathon context (from CLAUDE.md §1.3).** Uniswap v4 hooks, track *Active Management & Curated Liquidity*. The judging criterion this deck is built for: *"How clearly does the team communicate the problem, the solution, and the technical implementation? Judges reward presentations that explain the why before the what, use clear visuals, and keep within the time limit."* Target length is 6.5 minutes, within the 5–7 minute window you gave. The hackathon has not stated a different limit in the repo, so confirm it (Q-6 in CLAUDE.md is still open).

---

## 0. Ground truth: what is and is not built

Use this table to keep every slide honest.

| Item | Status | Evidence |
|---|---|---|
| Hook with 5 permission flags, vault-only liquidity gate | **Done** | `src/BallastHook.sol`, `HookPermissions`, `test/unit/hook/LiquidityGate`, fork test `HooksOnChain` |
| Custody, shares (ERC-6909), vault lifecycle, re-range, deployIdle | **Done** | `BallastVaults`, `BallastShares` |
| Stress machine (CALM/STRESS/RECOVERING), bounded lock, no re-arm | **Done** | `StressMachine`, `Crash`, `LiquidationDuringStress` scenarios |
| Oracle ring buffer + running accumulator | **Done** | `Observations`, differential tests |
| Standby fund and accrual, breach flow | **Done** | `BallastStandby`, `Breach`, `Drought` scenarios |
| Lens (`committedDepth`, `liveDepth`, `lockState`) and `SupplyCapAdvisor` | **Done** | `BallastLens`, `SupplyCapAdvisor` |
| Deployment on Unichain Sepolia (chain 1301), verified | **Done, demo parameters, mock tokens** | `deployments/1301.json`, README |
| Pre-registered crash comparison vs a control pool | **NOT RUN. No results exist.** | README "Results", `analysis/PREREGISTRATION.md`, `docs/SIMULATION.md` §7 is `_pending_` |
| CI-profile invariant run (1024 runs × depth 256) | **Not completed locally**, needs a controlled rerun | `docs/PROGRESS.md` |
| Pricing notebook / rate calculator (`ECONOMICS.md` §9) | **Not built** | `docs/ECONOMICS.md` §9 |
| Real lending-protocol integration | **Non-goal for v1** | CLAUDE.md §3.2 |
| Independent audit | **None** | README status banner |
| Mainnet deployment | **None** | README status banner |
| Revenue / fees to the protocol | **None. There is no owner, treasury or protocol fee.** | CLAUDE.md D-1 |

**Rules for the deck:** never say "Ballast reduces slippage" (not measured). Never say "protects depositors" (the lock traps risk by design). Never imply an Aave integration or adoption.

---

## Slide 1 — Project Introduction

**Purpose**
Name the project, state the one-line promise, and place it in the hackathon theme. Nothing else.

**Headline**
**Ballast: depth that can't leave when the liquidation arrives.**

**Slide Content**
- Ballast
- A Uniswap v4 hook for committed liquidity in lending-collateral markets
- Track: Active Management & Curated Liquidity
- Live on Unichain Sepolia (chain 1301)
- Maxwell Victor, [repository link](https://github.com/Maxwell316/Ballast)

**Visual Direction**
Title slide with one dominant element: the headline set large. Keep the background quiet. A single restrained graphic motif (for example, a depth curve with a floor under it) can sit to one side. Avoid the generic dark background with a neon accent and a stat tile, which reads as templated. Put the Unichain Sepolia and Uniswap v4 labels small, near the bottom. Keep the repo URL legible for judges.

**Speaker Notes**
- Introduce yourself and the project name.
- State the track.
- Do not explain anything yet. The next slide gives the one-sentence overview.
- Facts to have ready: the name "Ballast" is a working name and its availability is unchecked (Q-1). If a judge asks, say so.

**Transition**
Facts: the next slide states what the project does in one sentence. Link by moving from the name to what it does.

**Estimated Speaking Time**
0:15

---

## Slide 2 — Project Overview

**Purpose**
Give the value proposition in plain language, before any mechanism, for non-technical judges.

**Headline**
**Lending protocols size risk from liquidity that can leave. Ballast makes it stay.**

**Slide Content**
Three lines, in this order:
1. **What it is:** a Uniswap v4 hook plus a small set of contracts. Pools using it hold *only* vault-managed liquidity.
2. **What it enforces:** exits need notice, and freeze while the market is crashing (for a bounded time).
3. **What it publishes:** an on-chain view of how much depth is committed, so a lender can size a collateral cap from it.

Below, three small tags for the parties: *Sponsor pays for depth · Curator manages it · Depositor supplies it.*

**Visual Direction**
Three-column layout, one column per line above, each with a simple icon-free label. The reader should see a sequence: enforce, then publish, then use. Keep text short. Emphasise the first sentence of each column only. Do not add the architecture here (slide 8).

**Speaker Notes**
- Plain-language definition of "depth": how much you can sell before the price moves by a given percent.
- Plain-language definition of "supply cap": how much of an asset a lending protocol will accept as collateral.
- The three actors are in CLAUDE.md §2: Sponsor, Curator, Depositor. Risk consumers read the views.
- There is no owner, admin, pauser or upgrade path (D-1).

**Transition**
Facts: the overview ends on "depth a lender can size a cap from". The next slide explains why that depth is currently not reliable.

**Estimated Speaking Time**
0:25

---

## Slide 3 — Problem Statement

**Purpose**
Establish why the problem matters, with evidence, then the mechanism of failure. This is the "why before what" slide. It deserves the most care.

**Headline**
**Collateral caps are sized from DEX depth that any LP can pull out at the worst moment.**

**Slide Content**

*The chain of cause and effect (left to right):*
1. Lending risk teams set a collateral's **supply cap** partly from DEX liquidity. The methodology discussed in Aave governance sets it at roughly **2× the liquidity available at the liquidation-penalty price impact**.
2. That liquidity is **uncommitted**. LPs can withdraw at any time, including when a crash begins.
3. Governance threads warn that incentivised liquidity **may fall once incentives end**, and document **thin depth** (single-digit millions of dollars at 5.5–7.5% price impact) for LsETH, weETH (Plasma) and rsETH.
4. When liquidations meet thin depth: slippage rises, liquidations become unprofitable, and the protocol is left with **bad debt**.
5. Issuers already pay to bootstrap liquidity (Mantle deployment thread). They pay for TVL that is **free to leave**.

*Recent real-world evidence to cite (verify live, see checklist):*
- Chaos Labs' risk report on the 10 October 2025 market event reported that certain positions failed to clear because of thin liquidity and gas spikes, with about $400,000 in deficits outstanding at the time of writing.
- Chaos Labs' 2 February 2026 report on an AAVE-collateral position (about 2% of total AAVE supply) said effective on-chain liquidity was insufficient for the usual liquidation sizes (about 50% of the position).

**Visual Direction**
A causal flow of five short boxes, left to right, ending in "bad debt". Under the flow, one real chart or figure that shows depth versus price impact for a thin asset, taken from one of the governance threads (screenshot with source label), is stronger than any illustration. Emphasise the two words "uncommitted" and "free to leave" by position, not by colour tricks. Put source links in a footer in small type.

**Speaker Notes**
- Why depth matters: a liquidation is a forced sale. If the pool is thin, the liquidator's price impact eats the liquidation bonus, so liquidating becomes unprofitable and nobody does it.
- The 2× rule is from Chaos Labs' public supply-cap methodology post, cited in CLAUDE.md §1.2. Read the post before quoting it.
- Why existing approaches fall short: incentives (emissions, liquidity programs) buy TVL, not commitment. Time-locked liquidity exists but locks regardless of market state, so it is expensive to hold for LPs, and it does not give a lender a pool-wide committed-depth number. This is what ECONOMICS.md discusses.
- Be careful: the Aave threads are the evidence for the *premise*. They do not say Ballast is needed or that Aave would adopt it.
- Facts for Q&A: the Feb 2026 and Oct 2025 reports are governance posts, not academic studies.

**Transition**
Facts: the problem is that depth is a snapshot, not a promise. The next slide states the solution as the opposite: depth that is a promise, enforced by the pool.

**Estimated Speaking Time**
1:00

---

## Slide 4 — Solution

**Purpose**
Show the solution as a direct answer to the problem chain, and state what is new.

**Headline**
**Turn "depth that exists right now" into depth that is committed, enforced and measurable.**

**Slide Content**

| Problem | Ballast's answer |
|---|---|
| LPs can leave any time | **Only vaults can touch liquidity.** Everyone's liquidity is in the pool through one custody contract. Exits need notice. |
| They leave exactly when the crash starts | **Stress lock.** When the short-term price falls sharply against its own average, exits freeze until calm or a hard maximum (`maxStressLock`). |
| Incentives buy TVL that leaves | **Sponsor pays per second for verified depth**, only while coverage holds. |
| Risk teams can't see commitment | **A lens publishes** `committedDepth`, `liveDepth(impact, horizon)` and `lockState` on-chain. |

*What is new (state it narrowly):* time-locked liquidity already exists. Ballast's claim is the **stress gate** (the lock engages on a market condition), **pool-wide committed depth**, and **lender-facing views** that net out exits already in the queue.

*What it does not do:* it does **not** protect depositors from price loss. The lock traps risk on purpose. The standby fee is what depositors are paid for bearing it.

**Visual Direction**
Two-column "problem → answer" table aligned row by row to slide 3's five boxes (reuse the same order so the audience sees the match). Put the "does not protect depositors" line in a clearly visible box, not a footnote. It builds credibility with technical judges.

**Speaker Notes**
- The solution has five moving parts: gate, queue, stress lock, sponsor fee, lens. Name them once, do not elaborate (slide 5 does).
- Precedent: README "What is new" and ECONOMICS.md §1 discuss precedent. Do not claim novelty of "locked liquidity".
- G-1 to G-6 are the six product guarantees (CLAUDE.md §3.1). You can cite the count and name two.
- Be ready for: "doesn't this hurt LPs?" Answer from the facts: yes, by design; ECONOMICS.md §3 frames committed depth as short a put, and prices it through the standby fee. The pricing model is a framework, with no measured numbers yet.

**Transition**
Facts: the solution has five parts. The next slide walks through them in the order they happen in a real flow.

**Estimated Speaking Time**
0:45

---

## Slide 5 — How It Works

**Purpose**
Explain the workflow step by step: who does what, and what the protocol does in response, in calm and in stress.

**Headline**
**Commit in calm, hold in stress, release when it passes.**

**Slide Content**

*Calm phase*
1. **Curator** calls `createVault` with price ranges and a commitment (collateral they promise to absorb inside the band). Then `seed` mints the first shares.
2. **Depositors** call `deposit`. Shares are proportional and in kind. No price oracle is used to mint or redeem.
3. **Sponsor** calls `fundStandby` and `setStandbyRate`. Each checkpoint credits quote-currency rewards to the vault's idle balance, split pro rata among shareholders.
4. **Curator** re-ranges (`rerange`) as the anchor price drifts. If coverage falls below commitment for longer than the grace period, anyone can record a breach and rewards stop.
5. **Lender** reads `liveDepth(impactBps, horizon)` to size a cap.

*Exit*
6. `requestRedeem` starts the notice period (`exitNotice`). `claimRedeem` completes it if the lock is inactive.

*Stress phase*
7. On each swap the hook updates an on-chain TWAP oracle. If the 15-minute-style short TWAP is below the long anchor TWAP by at least θ in the liquidation direction, state goes CALM → **STRESS**.
8. In STRESS: claims are blocked, deposits are blocked, `rerange` is blocked. A curator can only add liquidity from idle balances. **Swaps are never blocked**, so liquidators can still sell.
9. When the deviation falls below the exit threshold for `calmDuration`, state moves to RECOVERING, then CALM. The lock also expires after `maxStressLock`, and cannot re-arm until the state has been CALM again.

**Visual Direction**
A horizontal timeline in two bands. The upper band is the state machine (CALM → STRESS → RECOVERING → CALM) with the lock shown as a shaded span capped at `maxStressLock`. The lower band shows what is allowed in each state: swaps (always), deposits, exits, re-range. Use one colour per state and keep it consistent across slides 5 and 8. Number the steps because this content is genuinely a sequence.

**Speaker Notes**
- Definitions: *liquidation direction* means the price direction caused by selling collateral into the pool. Ticks fall if collateral is currency0.
- Demo parameters on the live deployment are compressed: 1 h anchor, 5 min short window, 30 min max lock, 5 min exit notice (README). Production-like defaults are in CLAUDE.md §6.10 (24 h, 15 min, 24 h lock, 6 h notice). These are not recommended production values.
- Edge case worth stating: stress lock is bounded, so depositors are not trapped forever. "Depth plus notice, not forever."
- If standby funds run out, accrual stops, but an active stress lock still holds.

**Transition**
Facts: every step above is a function in `BallastVaults`, `BallastHook` or `BallastLens`. The next slide shows how those are built on Uniswap v4 primitives.

**Estimated Speaking Time**
1:00

---

## Slide 6 — Technical Implementation

**Purpose**
Show engineering depth and the specific v4 primitives used, and the decisions behind them.

**Headline**
**Five hook flags, no return deltas, no owner. Custody is split so the hook can't bypass its own gate.**

**Slide Content**

*Uniswap v4 primitives used*
- Permission bits mined into the hook's CREATE2 address (own `HookMiner`; deploy script asserts address bits equal `getHookPermissions()`)
- `beforeInitialize`: binds one pool, checks fee, tick spacing, tokens, initializer
- `afterInitialize`: seeds the oracle
- `beforeAddLiquidity` / `beforeRemoveLiquidity`: revert unless `sender == vaults` (G-1)
- `beforeSwap`: oracle update and stress evaluation
- Unlock-callback custody with **flash accounting**: `rerange` removes and re-adds liquidity in one unlock and settles only the net
- PoolManager **ERC-6909 claims** for idle balances; ERC-6909 shares
- **Transient storage** for the reentrancy guard and same-transaction flags (no swap and vault op in one transaction)
- OpenZeppelin `uniswap-hooks` v1.2.1 `BaseHook` and `CurrencySettler`

*Key engineering decisions*
- **Why custody is a separate contract.** The PoolManager skips a hook's callbacks when the hook itself calls `modifyLiquidity`. So the hook contains no such call (checked by a bytecode test) and the vaults contract is the only caller. The gate then actually runs (ADR-045, T19).
- **Oracle-free shares.** Shares are proportional to liquidity, in kind. No NAV, so no price manipulation of share value.
- **Exact running accumulator** for the TWAP: price only changes at swaps, so accumulating the pre-swap tick over elapsed time is exact. Never accumulate twice in one timestamp, so in-block manipulation is worthless.
- **Conservative maths.** Depth rounds down; rounding always favours the vault.
- **Pure libraries** for the logic: `Observations`, `BandMath`, `DepthMath`, `StressMachine`, `VaultMath`, `RewardMath`.
- **Size limit.** `BallastVaults` runtime is 24,268 bytes, against the 24,576-byte EIP-170 limit and a 24,300-byte project ceiling. Read-only code lives in `BallastLens`.

*Measured gas (from `docs/TESTING.md`, forge 1.8.4, `via_ir`, cold storage)*
| Operation | Gas |
|---|---|
| `deposit` (2 positions) | 593,603 |
| `requestRedeem` | 159,088 |
| `claimRedeem` (2 positions) | 590,811 |
| `rerange` (2 → 2) | 731,446 |
| `committedDepth()` worst case, 16 × 8 | 1,180,177 (view) |

Note: these exceed the initial targets in CLAUDE.md §9.3. The doc records the revised budgets (ADR-057). Do not present them as meeting the original targets.

**Visual Direction**
Left: a compact list of the v4 primitives, with the five hook flags visually grouped. Right: one callout diagram of "why custody is split": a hook that calls `modifyLiquidity` itself (callbacks skipped, gate bypassed) versus a hook with a separate vaults contract (callbacks run). That single diagram is the most defensible technical idea in the project. Gas table small, bottom right.

**Speaker Notes**
- Judges for this track look at `BaseHook` / `getHookPermissions` use and sound engineering (CLAUDE.md §1.3). Point to `getHookPermissions` having exactly five flags and no return-delta flags (tested).
- The T19 self-call point is verified in `docs/VERIFICATION.md` and tested; review it before presenting, since it is the likeliest technical question.
- The Unichain Sepolia PoolManager's runtime code equals Ethereum mainnet's apart from the embedded self-address (VERIFICATION F-3).
- Same-transaction guard (D-9) can break zap-style integrations, which is a recorded trade-off.
- Facts about ERC-6909 shares: vault id is the token id.

**Transition**
Facts: the claims on this slide are each tied to tests. The next slide gives the actual test results.

**Estimated Speaking Time**
0:50

---

## Slide 7 — Test Coverage and Implementation Proof

**Purpose**
Show that the implementation is real and tested, with actual numbers from an actual run.

**Headline**
**568 tests across 88 suites, all passing. Plus 13 fork tests against the real Unichain Sepolia PoolManager.**

**Slide Content**

*Run on 2026-11-30, `forge test --no-match-path "test/fork/*"`:*
- **88 test suites** (forge's count: contracts that ran)
- **568 tests passed, 0 failed, 0 skipped**
- Wall time 220 s

*Fork tests* (`test/fork/`, 3 files): 13 passed, 0 failed, recorded 2026-11-28 in `docs/PROGRESS.md`. **Not re-run for this document.** Rerun before presenting: `RPC_URL=https://sepolia.unichain.org forge test --match-path "test/fork/*"`.

*Quality figures recorded in `docs/PROGRESS.md` (not re-measured today):*
- 99.1% line and 96.8% branch coverage of `src/` (bar: ≥95% / ≥90%)
- Slither 0.11.4 with CI flags: no findings at low severity or above
- Mutation testing: 17 of 17 vault, standby and lens mutations caught (`docs/MUTATION_LOG.md`)
- Requirement-to-test matrix: 85 of 86 requirement IDs tested, one documented waiver (`docs/COMPLIANCE.md`)

*Test layers (test files by directory, not suites):* unit 29 files · fuzz and differential 7 · invariant 2 · scenario 6 · fork 3 · gas 3.

*What the tests prove:*
- **Differential:** depth maths against brute-force swapping through a real PoolManager; the oracle against a naive model; the stress machine against table-driven vectors
- **Invariants (INV-1 to INV-15):** custody, share supply, claims solvency, round-trip rounding, lock safety, reward caps, stress-machine legality
- **Scenarios:** crash through the band, coverage breach, sponsor drought, liquidation executes during stress, manipulation, exit race
- **Adversarial:** hostile-token reentrancy, self-call bypass, access-control enumeration of every external selector

*Measured attack results from scenario tests (test pool, raw units, not mainnet estimates):*
- An in-block price spike never enters stress and cost about 98% of two swap fees
- A sustained push locks exits after 180 s of holding, and the lock releases at `maxStressLock`
- Exit race at crash onset: liquidity that can leave before the lock engages equals the matured share exactly (10%, 50%, 90% measured). **This is a known limitation, not a fix.**

**Visual Direction**
Left half: a screenshot of the terminal summary line (see evidence list below). Right half: a bar or table of the test layers and a short list of what each proves. Put the four quality figures in a small strip. Show the exit-race result as an honest limitation, not hidden. Keep numbers large only for 568 and 88.

**Evidence to capture (do not fabricate):**
1. Terminal screenshot of the final line of `forge test --no-match-path "test/fork/*"`: `Ran 88 test suites ...: 568 tests passed, 0 failed, 0 skipped (568 total tests)`.
2. Terminal screenshot of the fork-test run, once rerun (expected 13 passed).
3. The coverage summary table from `forge coverage` (rerun first; the 99.1% / 96.8% figures are from `docs/PROGRESS.md`).
4. Optional: one scenario output, for example `forge test --match-contract CrashScenario -vv`, to show a readable crash narrative.

**Speaker Notes**
- Distinguish files from suites: 50 `.t.sol` files, 88 suites (forge counts contract-level suites, including variants of the same file).
- The "568 total tests" counts invariant tests as tests, not individual fuzz runs.
- A prior CI-profile invariant run (1024 × 256) did not finish locally and still needs a controlled rerun. State this if asked.
- The simulation comparison versus a control pool has not been run. Say it plainly on this slide or on the roadmap slide.

**Transition**
Facts: tests validate pieces. The next slide shows how the pieces connect.

**Estimated Speaking Time**
0:45

---

## Slide 8 — System Architecture & Schematic Design

**Purpose**
Show the real component graph and the call flows, matching the deployed contracts.

**Headline**
**One hook, one custody contract, one pool. Every liquidity change goes through the vaults.**

**Slide Content**

*Components (as deployed on chain 1301)*
| Contract | Role |
|---|---|
| `BallastHook` | v4 hook. Gate, oracle, stress machine. No `modifyLiquidity`, no `unlock`. |
| `BallastVaults` | Custody. Owns every position. Vault lifecycle, flash-accounted settlement. |
| `BallastShares` | ERC-6909 vault shares |
| `BallastStandby` | Sponsor fund and accrual |
| `BallastDepth` | Stateless depth maths |
| `BallastLens` | Read-only views (`IBallastDepthOracle`) |
| `SupplyCapAdvisor` | Reference view: multiplier × live depth |

*Three call flows to draw*
1. **Deposit:** Depositor → `BallastVaults.deposit` → `PoolManager.unlock` → `modifyLiquidity` → PoolManager calls `BallastHook.beforeAddLiquidity` → hook checks `sender == vaults` → net settle.
2. **Swap:** Trader/liquidator → `PoolManager.swap` → `BallastHook.beforeSwap` (accumulate tick, maybe write snapshot, maybe evaluate stress) → swap executes.
3. **Read:** Lender → `BallastLens.liveDepth` → reads hook state and vault positions.

*Binding:* the hook is constructed with the vaults address and checks the binding; `script/VerifyBinding.s.sol` passes against the deployed addresses.

*Deployed addresses (Unichain Sepolia):* see README table and `deployments/1301.json`. Hook `0x7ce8358E9b1071DCCa2D50faEC683aE3C7E4ba80`, pool ID `0x4474e61f…ef64`, fee 0.30%, tick spacing 60.

**Visual Direction**
Reuse the structure of the Mermaid diagram in README (it is accurate). Redraw it cleanly as one diagram: actors on the left, the Ballast box in the middle, the PoolManager on the right, the lender on the bottom reading via the lens. Colour the three flows differently and label the arrows with function names. Keep the same state colours as slide 5. Leave addresses to a footer.

**Speaker Notes**
- Why six deployed contracts and not two: the vaults contract is near the contract-size limit, so shares, standby accounting and depth maths were split out (ADR-045 through ADR-058 in `docs/DECISIONS.md`).
- Storage layout is in `docs/storage-layout.md`, generated from `forge inspect`.
- Idle balances and the standby fund are held as PoolManager claims, so idle movements stay inside flash accounting.
- Standby rewards are paid in the quote currency (D-8), straight into vault idle balances, so no per-user reward debt is needed.

**Transition**
Facts: the architecture shows who pays and who is paid. The next two slides are about who might use this and how the money flows.

**Estimated Speaking Time**
0:40

---

## Slide 9 — Market Opportunity

**Purpose**
Size the real, narrow market honestly, with sourced figures. No inflated TAM.

**Headline**
**Every lending market that sizes caps from DEX depth has this problem. The first buyers are collateral issuers.**

**Slide Content**

*The market, stated narrowly*
- **Who has the problem:** lending protocols and their risk teams that set collateral caps from on-chain DEX liquidity.
- **Who would pay:** collateral issuers and risk DAOs that already spend on liquidity programs for their assets (Mantle thread; LsETH, weETH, rsETH threads).
- **Scale of the surrounding lending market (context, not a TAM for Ballast):**
  - DeFi lending TVL: about **$52–56 billion** in recent snapshots (DefiLlama, September–November 2026 search results; verify live)
  - Aave alone: roughly **$15–20 billion** TVL depending on tracker and date (verify live)
- **Observed demand signal:** Chaos Labs' public reports from October 2025 and February 2026 describe liquidity that was insufficient at liquidation time for specific assets.

*What we do not claim*
- No claim of total addressable revenue. Ballast has no protocol fee, so there is no revenue to project.
- No claim that any lending protocol will adopt the views.

**Visual Direction**
One simple bar of lending TVL with Aave highlighted as context, labelled "context, not our market size", and a source link and date in the footer. Next to it, three small cards for the three assets (LsETH, weETH, rsETH) with their thread links. Do not show a funnel or a "$X billion opportunity" figure.

**Speaker Notes**
- Explain the difference between *context* (how big lending is) and *addressable* (the subset of assets with thin depth where caps are depth-constrained). The repo does not quantify the latter. Say it is unquantified.
- TVL figures differ by tracker (one source said $27B in February 2026, another $57B for January from a different methodology). Pick one tracker, name it, and date it.
- Adoption path in facts: the views are a read-only interface (`IBallastDepthOracle`). A risk team could read them without any protocol change. The `SupplyCapAdvisor` is a reference only.
- Honest gap: no lending team has been contacted, as far as the repo shows. Do not imply otherwise.

**Transition**
Facts: the buyer is a sponsor who pays a standby fee. The next slide shows how that fee is set and who earns it.

**Estimated Speaking Time**
0:30

---

## Slide 10 — Economic Model & Economics

**Purpose**
Explain who pays, who earns, why each participates, and what is and is not proven.

**Headline**
**Sponsors pay for depth that stays. Depositors are paid to carry the tail risk.**

**Slide Content**

| Party | Gives | Gets |
|---|---|---|
| **Sponsor** (issuer, risk DAO) | Standby fee in the quote currency | Verifiable committed depth for cap sizing |
| **Curator** | Range management, coverage upkeep | Capped fee (`maxCuratorFeeBps` ≤ 20% in defaults) on fees and rewards, never on principal; public record |
| **Depositor** | Capital; accepts exit notice and stress lock | Trading fees + standby share |
| **Lender / risk team** | Reads views | Depth they can size from |
| **Protocol** | Nothing | Nothing. No owner, treasury or protocol fee |

*How the fee works*
- Rate: quote-currency units per collateral unit of eligible depth per second, bounded by an immutable `maxStandbyRate`.
- Eligible depth = the minimum of start-of-interval depth, end-of-interval depth and the vault's commitment, so flash depth earns nothing. It is also limited by the vault's live depth from spot, so depth consumed by a falling market stops earning.
- Rewards stop on a coverage breach and when the fund runs dry. Sponsor funds are not withdrawable in v1; the sponsor stops spending by setting the rate to zero.

*The economic framing*
- Committed tail liquidity is short a put. If price falls through the band, depositors end up holding collateral bought above market. The standby fee is the premium for that, plus the cost of the lock.
- Necessary condition for a depositor: `r·T ≥ π·ℓ + c·V·T − φ` (`docs/ECONOMICS.md` §4).

*Sustainability, honestly*
- Sustained only while sponsors keep funding. The guarantee is "depth plus notice", not forever.
- No pricing study has been done. The notebook, rate calculator and sensitivity tables in `ECONOMICS.md` §9 are **not built**. The doc contains no numbers by design.

**Visual Direction**
A flow of value: Sponsor → standby fund → vaults → depositors (and a small curator branch), with trading fees flowing from traders into vaults. Use arrows only for money. On the right, the put-payoff sketch (a hockey-stick curve) labelled "committed depth ≈ short a strip of puts" — it explains the economics in one picture. A visible "not yet priced" tag on the fee level is more credible than a made-up number.

**Speaker Notes**
- Why the fee is in the quote currency (D-8): it lands directly in vault idle balances, so rewards are shared by shares pro rata with no reward-debt accounting.
- Anti-gaming measures with measured results (slide 7): a sniper captured one wei less than their fair share; a re-range into 3× depth earned exactly the baseline reward for that interval.
- Known limitation: depth is counted equally anywhere in the band, so far-edge depth earns the same as near-edge depth.
- Answer to "why would anyone sponsor?": the repo's argument is the sponsor currently pays for uncommitted TVL. Whether committed depth is cheaper per unit of cap is untested; ECONOMICS.md says so.

**Transition**
Facts: the model works only if depth is actually delivered under stress. The next slide covers impact and what scaling it requires.

**Estimated Speaking Time**
0:45

---

## Slide 11 — Impact, Scalability & Ecosystem Value

**Purpose**
Describe the benefit to each stakeholder and be honest about scale limits.

**Headline**
**A cap sized from committed depth is a number a risk team can defend.**

**Slide Content**

*By stakeholder*
- **Lending protocols and risk teams:** a depth figure with an enforced floor and a stated horizon, readable on-chain, instead of a snapshot.
- **Collateral issuers:** a way to pay for depth that stays, with fee payments tied to verified depth.
- **Liquidators and traders:** swaps are never blocked by the hook (tested in every stress state, `LiquidationDuringStress`). Depth is still present when it is needed.
- **Liquidity providers:** a yield product with explicit, bounded tail-risk terms.
- **Uniswap v4 ecosystem:** a worked example of hook-only liquidity, flash-accounted re-ranging and a read-only depth oracle, all open source (MIT).

*Scalability facts*
- One hook instance serves exactly one pool. Scaling means deploying more instances.
- Bounded loops: `MAX_VAULTS = 16`, `MAX_POSITIONS = 8`. Worst-case `liveDepth()` view costs about 1.74M gas (measured).
- Runs on Unichain Sepolia today; the PoolManager code matches mainnet's apart from the self-address.

*Limits to state*
- Not audited; testnet only; mock tokens.
- Cold or sparse pools have no stress protection until the oracle is warm.
- A shallow pool can be pushed into a lock by a well-capitalised attacker (bounded by `maxStressLock`).
- Matured exit tickets can leave before the lock engages (T18).

**Visual Direction**
A stakeholder grid, one row per stakeholder: "gets" on the left, "gives up" on the right. The "gives up" column matters, since it shows the trade-offs. Put the limits list as a visible, equally weighted block.

**Speaker Notes**
- Facts on impact: the repo has no measured impact on slippage or bad debt. The crash comparison is pre-registered and not run.
- Pre-registered bar (for reference): Ballast's price impact on the liquidation sell at least 25% lower than the control's under an assumed LP-flight model, zero lock violations, zero swap reverts. If the comparison is not run before the deadline, say so.
- Do not project mainnet outcomes.

**Transition**
Facts: what has been done and what has not. The next slide separates them.

**Estimated Speaking Time**
0:30

---

## Slide 12 — Roadmap & Next Steps

**Purpose**
Show completed, in-progress and future work with no overlap and no overstatement.

**Headline**
**Built and tested. Next: prove it against a control pool.**

**Slide Content**

*Done*
- Hook, custody, shares, standby, depth, lens, advisor (7 contracts)
- 568 non-fork tests, 13 fork tests, invariant suite, mutation log, Slither triage
- Verified deployment on Unichain Sepolia with demo parameters and mock assets
- Docs: spec, contracts, architecture, math, threat model, ADRs

*In progress / remaining (from `docs/PROGRESS.md`)*
1. **M10 simulation:** run the pre-registered crash comparison (Ballast vs plain v4 pool, 12% fall, liquidation-sized sell) and publish results unchanged, including a missed bar.
2. **M9 scripts:** pool creation, seeding, standby funding and crash-replay scripts, and smoke checks. (The deployment itself exists; check the repo for which scripts have landed, since `script/` currently has `DeployBallast`, `VerifyBinding`, utilities, config and mocks.)
3. Controlled rerun of the CI-profile invariant suite.

*Future (not started)*
- Pricing notebook and rate calculator (`ECONOMICS.md` §9)
- Independent audit
- Faster stress trigger to narrow the exit race (T18, ADR-026), needing its own analysis since spot triggers are manipulable
- Weighted depth (near-edge vs far-edge) for rewards
- Outreach to a lending risk team; weighting curators by their on-chain record (explicitly not implied by the current code)

**Visual Direction**
Three-lane roadmap (Done / Next / Later), with the simulation item visually emphasised as the next gate. Use checkmarks only on genuinely finished items. Date-free: the repo gives no schedule, so do not invent one.

**Speaker Notes**
- Q-6 (submission deadline) is open. Which of "Next" lands before submission is your call; update this slide accordingly.
- If the simulation is run before presenting, replace "Next" with the actual result and bar status, copied unchanged from `docs/SIMULATION.md`.

**Transition**
Facts: closing returns to the problem statement from slide 3.

**Estimated Speaking Time**
0:25

---

## Slide 13 — Closing

**Purpose**
Restate the why, the what and the proof in one frame. Leave the audience with the single idea.

**Headline**
**Depth that can't leave when the liquidation arrives.**

**Slide Content**
- The problem: caps are sized from liquidity that can leave.
- The fix: commit it, enforce it, publish it.
- The proof: 568 passing tests, 13 fork tests, live on Unichain Sepolia.
- The honest limit: unaudited, testnet, crash comparison not yet run.
- Repo URL, deployed hook address, your contact.

**Visual Direction**
Return to the title slide's composition so the deck is bookended. Add the repo link and a QR code (you create it). Nothing else.

**Speaker Notes**
- Facts to land: one problem, one mechanism (commit and gate on stress), one proof (tests and deployment).
- Prepare for Q&A on: T19 self-call, why the lock traps depositors, why no simulation result, pricing of the standby fee, why six contracts.

**Transition**
End of deck; open for questions.

**Estimated Speaking Time**
0:20

---

## Timing summary

| Slide | Time |
|---|---|
| 1 Introduction | 0:15 |
| 2 Overview | 0:25 |
| 3 Problem | 1:00 |
| 4 Solution | 0:45 |
| 5 How it works | 1:00 |
| 6 Technical implementation | 0:50 |
| 7 Test proof | 0:45 |
| 8 Architecture | 0:40 |
| 9 Market | 0:30 |
| 10 Economics | 0:45 |
| 11 Impact | 0:30 |
| 12 Roadmap | 0:25 |
| 13 Closing | 0:20 |
| **Total** | **8:10** |

This is over the 5–7 minute target. To land at about 6:30, merge slides 9 and 11 into a single 0:40 slide, fold slide 8 into slide 6 as a single 1:10 slide, and cut slide 2 to 0:15. Alternatively, keep all 13 and cut each by about 20%. Rehearse with a timer; these figures are estimates, not measurements.

## Design principles applied to the Visual Direction

I looked for an Emil Kowalski design-engineering skill in the installed skills. **None is installed** (only `frontend-design` from the official plugins marketplace and a synced skills folder with an opaque ID). I applied `frontend-design`'s guidance instead, and I did not research Kowalski's principles separately. If you want his specifically, say so and I can search for them.

Principles taken from `frontend-design` and applied above:
- One element carries the slide; everything else is quiet.
- Avoid template tells: a single accented word in a headline, all-caps eyebrow labels on every block, identical rounded cards, and numbered markers on non-sequential content. Numbers appear only on slide 5's genuine sequence.
- Structure is information: borders and labels should encode meaning, such as state colour and money-flow arrows.
- Line length under about 80 characters; readable type scale; one or two typefaces.
- Spend visual emphasis in one place per slide.

---

## Final Verification Checklist

**Facts from the repo that you should re-confirm before presenting**
- [ ] Re-run `forge test --no-match-path "test/fork/*"` and screenshot the summary. Today's result: 88 suites, 568 passed, 0 failed, 0 skipped. (The older doc said 3 skipped; today none.)
- [ ] Re-run the fork tests with a live `RPC_URL`. The 13 passed figure is from 2026-11-28 and was not re-run for this document.
- [ ] Re-run `forge coverage` to confirm 99.1% lines / 96.8% branches. The figure is from `docs/PROGRESS.md`; note that doc cites 402 tests in the coverage run versus 568 in the full suite, so check why.
- [ ] Re-run Slither to confirm the clean result.
- [ ] Confirm every contract in the README table is verified on Uniscan (README says so; not checked here).
- [ ] Confirm which scripts exist in `script/` before claiming any demo scripts. The current directory has `DeployBallast.s.sol`, `VerifyBinding.s.sol`, utils, config and mocks. CLAUDE.md lists more (`SeedVaults`, `FundStandby`, `RunCrash`) that I did not see.
- [ ] Decide whether the crash simulation can be run before submission. If it is, replace "not run" statements on slides 4, 7, 11, 12 and 13.
- [ ] `docs/DEPLOYMENT.md` and `docs/PROGRESS.md` say a funded deployment was pending; the README and manifest say it is live. Confirm the on-chain state with a block explorer.
- [ ] Confirm the submission deadline and time limit (Q-6).
- [ ] Confirm the name "Ballast" is available (Q-1).
- [ ] I did not read every doc in full (`SPEC`, `MATH`, `ARCHITECTURE`, `VERIFICATION`, `DECISIONS`). I used README, CLAUDE.md, `PROGRESS`, `ECONOMICS`, `THREAT_MODEL`, `TESTING` (gas section), `RUBRIC_MAP`, `SIMULATION`, `COMPLIANCE`, `MUTATION_LOG` and `PREREGISTRATION`. Spot-check the T19 explanation against `docs/VERIFICATION.md`.
- [ ] The "5.5–7.5% price impact" and "single-digit millions" phrasing comes from CLAUDE.md §1.2. Read the linked governance threads yourself before quoting.

**External figures that need manual verification**
- [ ] Aave and DeFi lending TVL figures (slide 9). The search results disagreed across trackers and dates. Pick DefiLlama, open the live page, and record the figure and the date.
- [ ] The Chaos Labs October 2025 and February 2026 report details (slide 3). I only saw search-result summaries, not the full posts. Open them, confirm the figures ($400,000 deficit; about 2% of AAVE supply; about 50% liquidation size), and quote nothing you have not read.
- [ ] The "2× liquidity at liquidation-penalty impact" rule. Confirm against the Chaos Labs supply-cap methodology post.

## Source References

All accessed 2026-11-30 via search; publication dates not captured from the search summaries and must be added when you verify.

- Aave governance, supply-cap methodology: https://governance.aave.com/t/chaos-labs-supply-cap-methodology/12842
- Aave governance, USDe onboarding: https://governance.aave.com/t/arfc-onboard-usde-to-aave-v3-on-ethereum/17690
- Aave governance, LsETH: https://governance.aave.com/t/arfc-onboard-lseth-to-aave-v3-core-instance/22957/3
- Aave governance, weETH on Plasma: https://governance.aave.com/t/direct-to-aip-weeth-e-mode-risk-parameter-adjustment-on-aave-v3-plasma-instance/23381
- Aave governance, rsETH: https://governance.aave.com/t/arfc-prime-instance-wsteth-borrow-rate-rseth-supply-cap-update/20644
- Aave governance, Mantle: https://governance.aave.com/t/arfc-deploy-aave-v3-on-mantle/20542/14
- Chaos Labs risk report, 10 Oct 2025 event: https://governance.aave.com/t/chaos-labs-risk-report-insights-from-recent-market-events-10-11-25/23248
- Chaos Labs risk report, 2 Feb 2026: https://governance.aave.com/t/chaos-labs-risk-report-insights-from-recent-market-events-02-02-26/23986
- DefiLlama, Aave: https://defillama.com/protocol/aave
- S&P Global, Aave DeFi lending analysis: https://www.spglobal.com/en/research-insights/special-reports/aave-defi-lending-protocol-analysis
- Cointelegraph, Aave $1 trillion cumulative volume: https://cointelegraph.com/news/aave-reaches-1-trillion-lending-volume

## Presentation Preparation Notes

Visual evidence to prepare, in priority order:
1. **Test summary screenshot** (slide 7): the last line of the full `forge test` run, plus the fork-test run.
2. **State machine diagram** (slides 5 and 8): CALM / STRESS / RECOVERING with the lock span and the allowed-actions row. Reuse the same colours on both slides.
3. **Custody-split diagram** (slide 6): hook-calls-`modifyLiquidity` (callbacks skipped) versus separate vaults contract (callbacks run). This is the strongest technical visual.
4. **Architecture diagram** (slide 8): redraw the README's Mermaid diagram, with the three call flows.
5. **Depth-versus-price-impact chart** from one governance thread (slide 3), with source and date.
6. **Crash scenario output** (optional, slide 7): `forge test --match-contract CrashScenario -vv` shows the lock engaging and a liquidation-sized sell executing.
7. **Block explorer screenshot** of the verified hook on Uniscan (slide 8 or 13): https://sepolia.uniscan.xyz/address/0x7ce8358E9b1071DCCa2D50faEC683aE3C7E4ba80
8. **Put-payoff sketch** (slide 10): a simple hockey-stick curve you draw yourself.
9. **QR code** to the repository (slide 13).

If time allows before the deadline, the single highest-value addition is the pre-registered crash comparison result. It would let slides 4, 11 and 13 make a measured claim in place of a mechanism claim. Report it unchanged whatever it shows.
