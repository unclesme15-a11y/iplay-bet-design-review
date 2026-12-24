# iPlay Bet — Competitive Edge Plan
## How we beat GameScript / Dan AI and the other "AI picks" services

**Companion to:** [DESIGN-REVIEW.md](DESIGN-REVIEW.md)
**Status:** Strategy draft. Review it alongside the design review before the build starts.

---

## 1. What the competition actually is

**Dan AI / GameScript** is a social media picks brand that uses "AI" as its marketing word. It is not a technology product.

- It posts free picks on X (321K+), Instagram and TikTok, and gives each pick an "AI Edge Score" out of 10.
- It makes money from sportsbook affiliate links and the GameScript upsell ($1 trial, then about $50/month).
- It publishes **no** methodology, model details, data sources or third-party verified record.
- It posts wins and rarely shows losing days. The 73% NFL hit rate it claims can't be checked.
- It runs "bank builder" challenges: roll the whole bankroll into the next bet. Pro bettors call that reckless.
- Its follower count moves thin prop lines within minutes, so most followers get a worse number than the one posted.

**The lesson:** Dan won on **distribution and personality**, not on better predictions. We won't out-post him on X on day one. We beat him by being the product people **trust** and **talk to every day**.

Other players to watch: Rithmm (custom models, ~$30/mo), Leans.AI (publishes its tracked ROI), and OddsJam / Outlier (+EV and odds tools for sharp bettors).

---

## 2. The gaps nobody is filling

| Gap | Dan AI | Others | iPlay Bet |
|---|---|---|---|
| Shows every pick, losses included | No | Some | **Yes, public ledger** |
| Explains *why* in plain English | Barely | Some | **Yes, out loud on the call** |
| Knows *you* (your sports, risk, history) | No | No | **Yes, Hermes memory** |
| Checks how parlay legs relate to each other | No | Rarely | **Yes** |
| Uses line movement / market signals | Unknown | OddsJam-type tools | **Yes** |
| Gets better from its own results | Unknown | Mostly static | **Yes, weekly loop** |
| Responsible bet sizing | Pushes all-in | Rare | **Yes, built in** |

---

## 3. The seven edges

### Edge 1 — A team of specialists, not one brain

Don't have one model guess everything. Split it up:

- **NFL spreads/totals**
- **NBA spreads/totals**
- **Player props** (where the v1 "last-5 beats line by 15% + opponent injury" rule lives)
- **Market check**: does our number beat the line the books are offering?

Each one scores its own picks. Hermes pulls them together into the morning brief and remembers which specialist has been hot or cold lately.

> **Plain-English example:** It's like having a QB coach, a D-coordinator and a scout instead of one guy yelling plays. The head coach (Hermes) listens to all three.

**Important build note (correction):** The *numbers* — win probabilities and projections — should come from a plain stats model: start with simple averages and rules, and later move to something like gradient boosting on historical data. Language models (Terra/Sol, or a fine-tuned Llama) are great at **explaining** and **talking**. They are bad at being a calculator. So the stats model decides the number, and the LLM explains it to the user on the call.

### Edge 2 — Read the market, not just the box score

Stats are half the picture. The other half is what the betting market is doing:

- **Line movement:** opened Celtics -5.5, now -7.
- **Public % vs money %:** 75% of tickets on the Lakers but most of the *money* is on the Celtics. That gap usually means bigger, sharper bettors.
- **Reverse line movement:** the line moves *against* the side the public is betting. That's a strong signal.
- **Closing line value (CLV):** did our pick beat the final line before tip-off? Over time, beating the close is the best single sign of a real edge.

Sources: TheRundown / The Odds API (already in the stack) for lines; Action Network / Covers for public splits.

This plugs straight into the **midday SMS hook** that's already designed: "Chiefs just went -3 → -3.5, and the money is on Buffalo."

### Edge 3 — Parlay correlation intelligence

Most services throw random legs together. We check how the legs **relate** to each other.

**Correction to the earlier version:** Positively correlated legs (Chiefs ML + Mahomes over 2.5 TDs) don't *lower* your chances. They *raise* the real odds that both hit, because if one happens the other becomes more likely. The books know this. They either block those combos or price same-game parlays with the correlation (plus extra juice) built in. So the real rules are:

- **Same-game parlays:** the edge is finding where the book's SGP price **under-counts** the correlation. Skip combos where the book is clearly overcharging for it.
- **Contradicting legs** (game Under 220 + LeBron 35+ points): they fight each other. Flag them and warn the user.
- **Cross-game parlays** (an NFL spread + an unrelated NBA total): the legs are independent, but the book's cut **stacks up with every leg**. A 5-leg parlay of coin flips is a lottery ticket. Tell users that plainly.

> **On the call:** "You've got Mahomes over and Chiefs ML together. Those usually hit together, so FanDuel already priced that in. I'd swap the ML for the Lakers total instead. That leg doesn't depend on the Chiefs at all."

Almost nobody explains this to regular bettors. It's a real teaching edge.

### Edge 4 — Explain every pick (out loud)

The phone call *is* the explanation. Every pick in the brief carries:

```
PICK: Celtics -6.5
CONFIDENCE: Medium
WHY:
• Celtics 18-3 at home
• Lakers on a back-to-back, LeBron questionable
• Opened -5.5, moved to -6.5, money on Boston
RISKS:
• LeBron plays well in Boston
• Public heavy on Boston too, so some of the value is gone
SIMILAR SPOTS: home fav -6 to -7 vs B2B team covered 61% (sample: 140 games)
```

Always show the **sample size**. "61% over 140 games" means something. "80% over 5 games" means nothing.

### Edge 5 — It learns from its own results every week

Every Sunday night, Hermes:

1. Pulls every pick from the past week from the ledger.
2. Grades each one from public results and records CLV.
3. Updates each specialist's recent hit rate, so cold models get less weight.
4. Re-tunes the stats model's settings on the latest data.
5. Writes down repeated patterns as Hermes skills (e.g. "this user ignores long-shot props, so stop pitching them").

You **don't** need to re-train the LLM every week. The learning lives in the stats model and Hermes memory. That's cheaper and works better.

### Edge 6 — Responsible bet sizing built in

Dan's "bank builder" is all-in-and-pray. Ours goes the opposite way and gives every pick a **unit** suggestion:

- 1 unit = 1% of the bankroll the user says they're playing with (default)
- Low confidence = 0.5u, Medium = 1u, High = 1.5–2u, **hard cap 3u**
- No "roll it all into the next bet" campaigns, ever

**Correction to the earlier version:** The earlier Kelly example was wrong. At 65% to win on -110 odds, full Kelly says bet about **26%** of your bankroll, not 3.2%. That huge number is the warning: a model claiming 65% on a spread is almost certainly overconfident. Real edges on spreads are a few points above the 52.4% break-even. So use **quarter Kelly or less**, capped by the unit limits above.

This also matters for compliance and trust (see DESIGN-REVIEW compliance section). Responsible-gambling messaging and 1-800-GAMBLER go in the app, the Discord and the call wrap-up.

### Edge 7 — Radical transparency

Every pick gets logged to a **public ledger** with a timestamp **before** the game starts. No edits, no deletes.

- Live record: W-L, units, ROI, CLV
- Broken out by sport, bet type and confidence level
- Monthly report: best wins, worst losses, and **what we learned**
- Posted in the Discord morning channel and on a public page
- Optional third-party tracking (e.g. Pikkit) for outside proof

> **Why it works:** Dan only shows wins. We show everything. Once people notice, our losing days build *more* trust than his winning screenshots.

The Chi Chi 8-for-9 FanDuel slate goes in the ledger as **one** data point, not as the headline. Track the next 200 picks before making any claims.

---

## 4. The pitch (draft)

> **iPlay Bet** — the AI that calls you every day, knows how you bet, tells you *why*, and shows every pick it's ever made, wins and losses.
> No black box. No all-in challenges. No hiding losing days.

---

## 5. Realistic targets (don't oversell)

- **Break-even** on -110 bets is **52.4%**.
- A sustained **54–56%** on spreads/totals is excellent. Anyone claiming 70%+ long-term is selling something.
- Year-one goals: beat 52.4% over a **large** sample (300+ picks), show **positive CLV**, and keep the ledger 100% public.
- Never promise profit. Variance is real, and a bad week will happen.

---

## 6. Build order

| Phase | What | Why first |
|---|---|---|
| **1** | Public ledger (Edge 7) + explanation format (Edge 4) | Easiest to build, and it sets us apart on day one |
| **2** | Market signals (Edge 2) + unit sizing (Edge 6) | Uses APIs already in the stack, and the SMS hook is already designed |
| **3** | Specialist models (Edge 1) + weekly learning loop (Edge 5) | Needs a few weeks of ledger data first |
| **4** | Parlay correlation engine (Edge 3) | Most complex, and the biggest long-term moat |

**Launch rule:** don't market win rates until there are **50+ ledger-tracked picks** and a written methodology page.

---

## 7. Questions for reviewers (Claude / Codex / GPT / HIM)

1. What's the cheapest way to timestamp ledger entries so nobody can say we edited them after the fact?
2. Which free source gives the most reliable public-vs-money betting splits?
3. Minimum historical data needed for the props specialist (seasons × games)?
4. How should Hermes weight specialists that are cold vs hot without overreacting to small samples?
5. What should the call say when the model has **no** good picks today? (Honest "sit this one out" is an edge too.)

---

*Added 2026-12-24 from the Claude planning conversation (Oct 2025) and the Dan AI / GameScript research. Corrected parlay-correlation and Kelly math from the original chat version.*
