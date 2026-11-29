# GoToBots — Product Decisions & Future Game Journey
**Recorded:** 2026-11-29
**Status:** PRODUCT NOTES ONLY — NOT APPROVED FOR UI/ENGINE IMPLEMENTATION
**Scope:** GOLD Bot MVP; gameplay progression, Credits business model, future Bybit Copy Trading endgame.

## 1. Product direction and implementation boundary

- Preserve existing **one GOLD Bot** with Demo (virtual funds, always free, never burns Credits) and simulated Live in the Playable Demo. There are **no multiple bot products/instances in MVP**.
- The user explicitly asked to **record** the newly proposed gamification and future features **without implementing them now**. Do not change prototype UI, mock economy, backend or GitHub Pages as a consequence of this note.
- Third-party gameplay mechanisms found through future research must be **presented for approval before adding them to the platform**.
- Distinguish **agreed direction**, **provisional parameters**, **future concepts**, and **unresolved questions**.

## 2. Credits — replace monthly subscriptions with usage-based purchases

**Direction approved conceptually:** Remove monthly subscriptions as the future commercial model; replace them with **one-time purchases of internal Bot Credits**. No recurring $39/month plan in the target product. Existing UI still displays legacy subscription references until implementation is specifically approved and scheduled.

- Credits are an internal **service-usage unit**. They do not represent deposited trading capital, redeemable money or guaranteed investment returns.
- **Working nominal reference:** USD 1 = **10 Credits**.
- **Working cycle price:** one **newly started, accepted GOLD trading cycle = 10 Credits**. This translates to $1 per cycle at the proposed conversion.
- A **cycle** is a full trading grid run from initiation through its algorithm-defined execution and settlement, not an individual buy/sell fill.
- Charge once per qualified cycle initiation, not per order, per profit, or per elapsed day. Use an atomic reserve/commit/refund model: do not charge for a failed-to-start cycle; prevent duplicate charging.
- If Credits run out, no new cycles may start, but the already-running cycle must continue to its allowed protective/settlement state. Safety/risk controls remain active independently of Credits. This does not imply a cycle will always complete quickly or profitably.
- Demo cycles are always free.
- **No additional bot products or strategy selection features are approved for MVP.** Potential future bots/strategies should be treated as future-only possibilities.
- **Pricing conflict to resolve:** previous MVP said `$39 = 300 Credits` (30 cycles), while the new `$1 = 10 Credits` implies **$39 = 390 Credits** (39 cycles), absent bundle discounts. Keep both as historical proposals, do NOT silently reconcile, implement pricing, or advertise a final package until user approval.
- Credits earned by referral/tasks remain separate from XP and trading balances.
- The user's illustrative 1–5% daily bot profitability is **TBD, unverified, not a promised return**. Number of cycles per day is market/strategy-dependent; the credit model must never encourage changing algorithm rules just to accelerate consumption.
- Whether credits expire after inactivity, how a daily claim works, package discounts, minimum order quantities and wallet balance UX remain TBD.

## 3. Game experience and user/player journey — design exploration, not approved implementation

**Intended principle:** make the education/onboarding sequence engaging, with meaningful progress, gifts and achievements, so that the player gradually understands the platform and prepares their own Bybit account for Live GOLD.

Proposed experience layers to **explore / seek approval**:
1. **Journey map and challenges** as an understandable progression through Demo GOLD, how grids and cycles work, market risk, API permissions, Bybit account preparation and Live readiness.
2. **Experience Points (XP)** earned for verified tasks and educational steps; XP is permanent progression, never spent as Credits.
3. **Status tiers** such as Bronze / Silver / Gold, potentially represented with themed **gold bars/ingots**, metal badges, collecting and visible personal status. Exact naming, thresholds, visual art, and benefits TBD.
4. **Achievements, collectible rewards, chests/discoveries and gifts** that encourage useful activities. Avoid assuming an achievement is worth real money.
5. **Daily card / daily gift / claim/check-in**, and optional daily education missions, allowing users to come back for non-trading reasons. Reward cadence, XP/Credit amounts, expiration and anti-abuse TBD. Do not implement loss-aversion penalties or recurring Credit expiry without approval.
6. **Referral/friends leagues and leaderboard**, rewarding verified educational and referral progress, not profit, deposited capital, leverage, trade volume or frequency.
7. **Unlockable final challenge** that recognizes account readiness after the learning journey; what should be mandatory vs optional is not decided.

All these are **ideas for future playable mockups**, not live tasks, not completed features and not agreed numerical rules. Rewards should be informative and educational rather than encouraging unnecessary trades or deposits.

## 4. Education as the reason to complete tasks

Proposed learning path (outline; task specifications TBD):

- Understand virtual Demo GOLD and complete the first simulated full cycle.
- Understand the difference between an executed order, an open position and a completed grid cycle; know that negative returns and prolonged cycles are possible.
- Understand how to use the exchange/Bybit terminal; how to register, the role of referrals and account verification.
- Learn secure API connectivity (trade-only permissions, no withdrawals), server verification and account permissions.
- Learn funding/transfer methods and what is actually required for market exposure; emphasize funding decisions are the user's and avoid rewards for increasing deposits.
- Verify Live readiness before activating the real bot.
- Collect badges/XP based on actual task completion, not repeated clicks, speculative returns or unsafe risk-taking.

Current frontend is local mock-only: no real credentials, payments, bybit account or trades.

## 5. FUTURE ENDGAME — Bybit Copy Trading Master Trader

**Label:** FUTURE / OUT OF MVP SCOPE / NOT IMPLEMENTED.

The business operates with a public Bybit Master Trader / Copy Trading account. In a possible later stage, users who have completed appropriate education, onboarding and readiness challenges could optionally:

1. Register an account through a **disclosed relevant referral link** (the master trader's or another eligible user's, depending on actual Bybit program rules).
2. Learn how to follow the public master trader from their own Bybit account.
3. Elect to copy the trader according to Bybit Copy Trading rules, settings and fee/profit-sharing terms.
4. See a clearly optional unlocked destination/challenge in GoToBots, once approved and the underlying program is verified.

Do **not** represent copy trading as a guaranteed-profit reward or automatic next step that starts trading without clear, separate consent. Copy trading may not replicate fills, orders, risk sizing or returns exactly. Verify current Bybit referral, master trader, follower eligibility, fees, jurisdictions and API/UX constraints before specification.

**Sequence being considered:** start with GOLD Demo and user education → own GOLD bot experience and optional credit purchases → readiness milestones → eventual **optional Copy Trading unlock** as an advanced feature. Whether all tasks must be passed before access, and whether account registration is an eligible task, remain **open decisions**.

## 6. Research and approval gate

Potential references: **Notcoin**, Telegram Mini Apps and other successful gamified ecosystems (collectibles, ranks, quests, check-ins, social loops), plus already researched trading-bot products such as **AstraBit Credits**. These are **inspiration only**, not proof that such mechanics improve GoToBots conversion or financial outcomes.

**Workflow for future external research:**
1. Research actual mechanics with dated sources, screenshots, relevant claims, success/failure evidence, applicability and maintenance cost.
2. Propose concise options: why they help, where shown in GoToBots, UX and economics, anti-fraud and possible user harms.
3. **Ask user to approve the selected mechanics before creating code, tasks, screens or changes to the running platform**.

## 7. Open decisions / implementation checklist (do not execute automatically)

- Confirm exact Credit/USD prices and discount policy; reconcile `$39=300` versus `$1=10 Credits`.
- Confirm when 10 Credits is committed to a trading cycle; atomic charge, refund and reconciliation.
- Confirm whether the existing $39/month UI should be replaced immediately or alongside a coordinated release. Target state is no monthly subscription.
- Decide tier level cutoffs, status names, ingot rewards and whether perks are purely cosmetic.
- Decide daily-card/check-in rules, reward caps, frequency, expiry, and anti-fraud.
- Decide exact education missions and whether progress is gated.
- Decide referral/reward interactions and Credit economics.
- Independently assess Bybit Copy Trading eligibility, affiliate links, profit sharing, risk disclosures, trade replication and unlocking conditions.
- Make all proposed changes only after explicit user sign-off; when authorized, update implementation, automated tests, UX copy and demo data together.

## 8. Explicit non-goals today

**Do not change the GoToBots UI, published Playable Demo, existing GitHub Pages, existing credit engine, bot mechanics or copy-trading integrations as part of this recording step.**
