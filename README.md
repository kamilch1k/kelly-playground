# Kelly Playground

**Live: https://kamilch1k.github.io/kelly-playground/**

An interactive, zero-dependency page for *feeling* the Kelly criterion instead
of reading about it. Drag four sliders — market price, your true win
probability, Kelly multiplier, bets per month — and watch three things update:

1. **The hump** — log-growth per bet g(f) = p·ln(1+bf) + (1−p)·ln(1−f) as a
   function of stake, with full Kelly f\* = (pb−q)/b marked, your chosen stake,
   and the spot where growth crosses zero (≈2× Kelly: over-betting a *positive*
   edge until it loses money).
2. **One month, 4 000 simulations** — the actual distribution of month-end
   bankrolls at your sizing: median, p10/p90, P(green month), P(losing half).
3. **Twelve months, percentile fan** — lognormal bands from the per-bet
   moments, on a log scale.

Plus a `d_eff` slider for correlated bets (seven legs on one football match is
one bet at 7× size, not seven edges) — the quiet killer of real bankrolls.

Everything runs client-side in one HTML file: no build, no libraries, no
telemetry. A `self-test ✓` badge in the header re-derives the closed-form
Kelly fraction numerically and checks the Monte-Carlo against the analytic
median on every load — if the math breaks, the badge turns red.

Built as a companion to
[polymarket-copybot](https://github.com/kamilch1k/polymarket-copybot), whose
README derives the same formulas from a live trading run (the "copybot week-1"
preset uses its measured numbers).

**This is an educational toy, not financial advice.** The point it teaches is
mostly *restraint*: half-Kelly keeps ~75% of the growth at half the variance,
and no stake size can fix an edge that isn't there.

MIT.
