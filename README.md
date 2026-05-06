# Basketball Scoring Probabilities — Stephen Curry 2022–23

Probabilistic analysis of Stephen Curry's 2022–23 shot log (1,434 shots).
Demonstrates the binomial distribution, conditional probability, and
Bayes' Rule on a real dataset.

## Files

* `stephen_curry_shots_2023.csv` — 1,434-row shot log (date, qtr,
  time_remaining, result, shot_type, distance_ft, lead, scores,
  opponent, ...).
* `basketball_probabilities.pptx` — the deliverable presentation
  (6 slides: title, agenda, overall stats, binomial probabilities,
  conditional probabilities (future), conditional probabilities (Bayes')).
* `basketball_probabilities.pdf` — PDF export.

## Headline numbers

* **Overall FG%:** 49.0% (703 / 1,434)
* **2-pt FG%:** 57.7% (374 / 648)
* **3-pt FG%:** 41.9% (329 / 786) — used as `p` for the binomial analysis
* **Shot mix:** 54.8% three-pointers, 45.2% two-pointers

### Binomial — 10 three-point attempts at p = 0.4186

| k | P(X = k) |
| - | -------- |
| 0 | 0.0044 |
| 5 | 0.2151 |
| 6 | 0.1291 |
| 10 | 0.0002 |

`P(X ≥ 5) = 0.4141`, `P(X ≥ 1) = 0.9956`, `E[X] = 4.19`, `Var[X] = 2.43`.

### Conditional — future shots

* `P(make 3 | short 3, ≤ 23.75 ft)` = 0.510 (n=49)
* `P(make 3 | standard 3, 23.75–27 ft)` = 0.432 (n=488)
* `P(make 3 | deep 3, > 27 ft)` = 0.373 (n=249)

Empirical "hot-hand" check: `P(make next | last made) = 0.471` vs.
`P(make next | last missed) = 0.508` — both close to the marginal 0.490,
so the independence assumption of the binomial model holds approximately.

### Bayes' Rule — given a made shot, was it a 3?

`P(3pt | made) = P(made | 3pt) · P(3pt) / P(made) = 0.4186 · 0.5481 / 0.4902 = 0.4680`

Even though Curry takes more 3-pointers than 2-pointers (54.8% of attempts),
of the shots he *makes*, only 46.8% are 3-pointers — the higher 2-point
conversion rate flips the conditional probability.

## Binomial assumptions check

* `n` fixed (10) ✓
* Two outcomes (make / miss) ✓
* `p` constant ✓
* Trials independent — empirically supported (see hot-hand check above) ✓
