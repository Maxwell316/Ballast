# Ballast: Gamma input (13 slides)

Paste everything below the line into Gamma as the source text. Use "Generate from text", keep the text as written ("preserve this text"), and select your template. Do not let Gamma add statistics, claims or slides. Each `---` is one slide. On each slide, the `#` line is the section title (Project Overview, Problem Statement, and so on) and the `##` line is the headline. Show both. Square-bracket notes are design hints, not slide text.

Instruction to give Gamma along with the text:
"Create exactly 13 slides, one per section separated by ---. Keep my wording. Do not add facts, numbers or claims. Use diagrams or simple visuals where I mark a [visual] note, and leave a clear space for a screenshot where I mark [screenshot]."

---

# Project Introduction
## Ballast: depth that can't leave when the liquidation arrives

A Uniswap v4 hook for committed liquidity in lending-collateral markets

Track: Active Management & Curated Liquidity
Live on Unichain Sepolia (chain 1301)
Maxwell Victor · github.com/Maxwell316/Ballast

---

# Project Overview
## Lending protocols size risk from liquidity that can leave. Ballast makes it stay.

- **What it is:** a Uniswap v4 hook plus a small set of contracts. Pools hold only vault-managed liquidity.
- **What it enforces:** exits need notice, and freeze while the market is crashing, for a bounded time.
- **What it publishes:** on-chain committed depth, so a lender can size a collateral cap from it.

Ballast is a Uniswap v4 hook that lets curators commit liquidity to the price band where liquidations will sell, locks that liquidity against withdrawal while the market is under stress, and publishes the committed depth on-chain so lending risk models can size collateral caps from depth that is actually guaranteed.

Sponsor pays for depth · Curator manages it · Depositor supplies it

[visual: three columns, enforce → publish → use]

---

# Problem Statement
## Collateral caps are sized from DEX depth that any LP can pull out at the worst moment

1. Risk teams set a supply cap partly from DEX liquidity: roughly 2× the liquidity available at the liquidation-penalty price impact.
2. That liquidity is uncommitted. LPs can leave at any time, including when a crash begins.
3. Governance threads warn liquidity may fall once incentives end, and document thin depth for LsETH, weETH and rsETH.
4. Thin depth means higher slippage, unprofitable liquidations and bad debt.
5. Issuers already pay to bootstrap liquidity. They pay for TVL that is free to leave.

Evidence: Chaos Labs risk reports on Aave, October 2025 and February 2026: positions that could not clear because of thin on-chain liquidity.

[visual: five-step cause-and-effect flow ending in "bad debt"]
Sources: governance.aave.com threads (links in footer)

---

# Solution
## Turn "depth that exists right now" into depth that is committed, enforced and measurable

| Problem | Ballast's answer |
|---|---|
| LPs can leave any time | Only vaults can touch liquidity. Exits need notice. |
| They leave exactly when the crash starts | Stress lock: exits freeze until calm, or a hard maximum |
| Incentives buy TVL that leaves | A sponsor pays per second for verified depth |
| Risk teams can't see commitment | A lens publishes committed depth, live depth and lock state on-chain |

**What is new:** the stress gate, pool-wide committed depth, and lender-facing views that net out queued exits. Time-locked liquidity already exists.

**What it does not do:** it does not protect depositors from price loss. The lock holds risk in place on purpose.

---

# How It Works
## Commit in calm, hold in stress, release when it passes

**Calm**
1. Curator creates a vault with price ranges and a commitment
2. Depositors deposit for proportional, in-kind shares. No price oracle.
3. Sponsor funds a standby fee, paid per second on verified depth
4. Curator re-ranges as price drifts. Coverage lost past the grace period stops rewards.
5. Lender reads live depth to size a cap

**Exit:** request, wait for the notice period, then claim if no lock is active

**Stress**
6. Short-term price falls below its longer-term average by a set threshold → STRESS
7. Exits, deposits and re-range are blocked. Swaps are never blocked.
8. Calm returns, or the maximum lock expires → released. It cannot re-arm until the market has been calm.

[visual: timeline CALM → STRESS → RECOVERING → CALM, lock shown as a capped span, with what is allowed in each state]

---

# Technical Implementation
## Five hook flags. No return deltas. No owner. Custody is split so the hook can't bypass its own gate.

**Uniswap v4 primitives**
- Permission bits mined into the CREATE2 address
- `beforeInitialize`, `afterInitialize`, `beforeAddLiquidity`, `beforeRemoveLiquidity`, `beforeSwap`
- Liquidity gate: callbacks revert unless the caller is the vaults contract
- Flash accounting: re-range removes and re-adds in one unlock, settling only the net
- PoolManager ERC-6909 claims for idle balances; ERC-6909 shares
- Transient storage for the reentrancy guard and same-transaction flags
- OpenZeppelin `uniswap-hooks` `BaseHook`

**Key decisions**
- The PoolManager skips a hook's callbacks when the hook calls `modifyLiquidity` itself. So custody lives in a separate contract and the hook has no such call (bytecode-tested).
- Shares are proportional to liquidity. No NAV, no oracle in share maths.
- Exact running TWAP accumulator: in-block manipulation is worthless.
- Rounding always favours the vault.

[visual: diagram, hook calls modifyLiquidity itself (callbacks skipped) versus separate vaults contract (callbacks run)]

---

# Test Coverage and Implementation Proof
## 568 tests across 88 suites, all passing

- **568 passed, 0 failed, 0 skipped** across 88 suites (run 2026-11-30)
- **13 fork tests** against the Unichain Sepolia PoolManager
- 99.1% line / 96.8% branch coverage of `src/`
- Slither: no findings at low severity or above
- Mutation testing: 17 of 17 mutations caught

**What the tests cover:** differential tests against brute-force swaps · invariants INV-1 to INV-15 · crash, breach, drought, liquidation-during-stress, manipulation and exit-race scenarios · reentrancy and access-control tests

**Known limitation, measured:** holders with already-matured exit tickets can leave before the lock engages.

[screenshot: terminal summary line of forge test]

---

# System Architecture & Schematic Design
## One hook, one custody contract, one pool. Every liquidity change goes through the vaults.

| Contract | Role |
|---|---|
| BallastHook | Gate, oracle, stress machine |
| BallastVaults | Custody, vault lifecycle, settlement |
| BallastShares | ERC-6909 vault shares |
| BallastStandby | Sponsor fund and accrual |
| BallastDepth | Depth maths |
| BallastLens | Read-only depth views |
| SupplyCapAdvisor | Reference supply-cap view |

**Three flows:** deposit (vaults → PoolManager → hook gate) · swap (PoolManager → hook oracle and stress check) · read (lender → lens)

Deployed on Unichain Sepolia: hook 0x7ce8…ba80, fee 0.30%, tick spacing 60

[visual: one architecture diagram, three flows in three colours]

---

# Market Opportunity
## Every lending market that sizes caps from DEX depth has this problem

- **Who has the problem:** lending protocols and risk teams that size caps from on-chain DEX depth
- **Who would pay:** collateral issuers and risk DAOs that already fund liquidity programs
- **Context, not our market size:** DeFi lending is tens of billions of dollars in TVL; Aave alone is in the range of $15–20 billion depending on the tracker [update with a dated DefiLlama figure]
- **Demand signal:** Chaos Labs reports describe insufficient liquidity at liquidation time

**We do not claim** a market-size figure for Ballast, or that any lending protocol will adopt it.

---

# Economic Model & Economics
## Sponsors pay for depth that stays. Depositors are paid to carry the tail risk.

| Party | Gives | Gets |
|---|---|---|
| Sponsor | Standby fee | Verifiable committed depth |
| Curator | Range management | Capped fee on rewards, public record |
| Depositor | Capital, accepts notice and lock | Trading fees + standby share |
| Protocol | Nothing | Nothing: no owner, treasury or protocol fee |

- Fee accrues only on depth that meets the vault's commitment, sampled conservatively. It stops on a coverage breach.
- Committed depth is short a put: the standby fee is the premium for that risk.
- Not yet priced. The pricing model is a framework, with no measured numbers.

[visual: money-flow diagram, plus a simple put-payoff curve]

---

# Impact, Scalability & Ecosystem Value
## A cap sized from committed depth is a number a risk team can defend

- **Risk teams:** a depth figure with an enforced floor and a stated horizon
- **Issuers:** pay for depth that stays
- **Liquidators:** swaps are never blocked by the hook
- **LPs:** a yield product with explicit, bounded tail-risk terms
- **Uniswap v4 ecosystem:** open-source example of hook-only liquidity and a depth oracle (MIT)

**Limits:** unaudited · testnet only · mock tokens · a shallow pool can be pushed into a lock by a well-funded attacker, bounded by the maximum lock

---

# Roadmap & Next Steps
## Built and tested. Next: prove it against a control pool.

**Done:** seven contracts · 568 tests · fork tests · invariants · verified Unichain Sepolia deployment · full documentation

**Next:** run the pre-registered crash comparison against an ordinary v4 pool and publish the result unchanged · scripts for seeding and replaying the crash

**Later:** standby-fee pricing study · independent audit · faster stress trigger to narrow the exit race · conversations with lending risk teams

---

# Closing
## Depth that can't leave when the liquidation arrives.

- The problem: caps are sized from liquidity that can leave
- The fix: commit it, enforce it, publish it
- The proof: 568 passing tests, 13 fork tests, live on Unichain Sepolia
- The honest limit: unaudited, testnet, crash comparison not yet run

github.com/Maxwell316/Ballast 
