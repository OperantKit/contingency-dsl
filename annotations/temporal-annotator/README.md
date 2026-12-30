# temporal-annotator — Temporal & Algorithmic Setup

## Purpose

Declares the **temporal frame** and **algorithmic parameter generation**
for a session: time-unit conventions, warm-up exclusions, and the
algorithm used to materialise stochastic schedule values (VI/VR/RI/RR/VT).

Corresponds to the portion of a JEAB Procedure section that describes
session timing and the method used to derive interval/ratio series. The
declarations are *intent only* — the runtime resolves the declared clock
against hardware, and the declared algorithm against a generator
implementation.

Boundary: this annotator does **not** describe session-runtime IO (that
is the responsibility of `experiment-io`), and it does **not** describe
dependent measures or session-end rules (that is the responsibility of
`measurement-annotator`).

This annotator is part of the **core recommended vocabulary** maintained
by the DSL project. Per
[design-philosophy.md §4.2](../../spec/en/design-philosophy.md), third-party
programs retain the freedom to reinterpret or replace these categories, but
the DSL project supplies and maintains the reference implementation in
[`contingency-dsl-py`](../../../contingency-dsl-py/).

---

## Status

`Design`

---

## Category

- [x] **Setup** — procedure-foundations: clock, warm-up, parameter generator

---

## Keywords

| Keyword | Purpose | Example |
|---|---|---|
| `@clock(unit)` | Declares the session time unit. Required at program level when not implicit in literals. | `@clock(unit="s")` |
| `@warmup(duration)` | Initial period excluded from response/reinforcement records. | `@warmup(duration=300)` |
| `@algorithm(name, n?, seed?)` | Selects the parameter-generation algorithm for stochastic schedules. | `@algorithm("fleshler-hoffman", n=12, seed=42)` |
| `@post_blackout(duration)` | Blackout after each reinforcer. The schedule is not in effect during it. | `@post_blackout(duration=5-min)` |
| `@random_timer` | How a random interval is made: every so many seconds, a reinforcer is set up with probability p | `@random_timer(every=1-s, p=0.0333)` |
| `@components(duration?, order?, max_in_a_row?, per_session?, at_end?, unobtained?)` | How `Mult` or `Mix` presents its components. What is left out stays with the program that runs the schedule. | `@components(duration=60-s, order="random", max_in_a_row=2, per_session=12)` |
| `@iti(distribution?, mean, jitter?)` | Intertrial interval. Defined in [respondent-annotator](../../spec/en/annotations/extensions/respondent-annotator.md) §4.3. | `@iti(distribution="fixed", mean=3-s)` |

## Scope and attachment

`@clock`, `@warmup` and `@algorithm` are **program-level** annotations
placed in the preamble. They modify the surrounding program rather than any single
schedule node, and surface in the AST under `program_annotations`. `@post_blackout`, `@iti`, `@random_timer`
and `@components` can also be attached to a schedule or a phase.

## Validation rules

- `@clock` `unit` must be one of the enum values `s`, `ms`, `min`.
- `@warmup` `duration` must be a non-negative number expressed in the
  declared clock unit.
- `@algorithm` positional `name` must be a known generator
  (`fleshler-hoffman`, `arithmetic`); optional `n` is a positive integer
  series length; optional `seed` is an integer for reproducibility.
- `@algorithm` is meaningful only for stochastic schedules
  (`V`/`R`-distribution); attaching it to a program that contains only
  fixed schedules is a warning, not an error.

- `@post_blackout` `duration` must be a time > 0.
- `@random_timer` `every` must be a time > 0, and `p` a number in (0, 1].
- `@components` needs at least one parameter, and applies to `Mult` and `Mix`.
  `duration` must be a time > 0; `max_in_a_row` and `per_session` integers >= 1;
  `order` `fixed` or `random`; `at_end` `finish` or `cut`; `unobtained` `keep` or
  `cancel`. `max_in_a_row` requires `order="random"`.
- `@iti` `mean` must be a time > 0; `jitter`, when given, a time >= 0;
  `distribution`, when given, `fixed`, `uniform` or `exponential`.
- A number without a unit is in the unit of `@clock` (seconds by default).

## Cross-references

- The **clock** declaration is consumed by `experiment-io`, which binds
  the declared unit to a concrete hardware clock at session start.
- The **algorithm** declaration is consumed by `contingency-py`, which
  selects a parameter generator (e.g. Fleshler–Hoffman series) when
  materialising a stochastic schedule.
- The **warmup** declaration is consumed jointly by `experiment-io`
  (to gate session start) and `measurement-annotator` (to align with
  `@warmup_exclude`-style measurement filters).

This annotator declares the *intent*; the runtime layers resolve it.

## References

- Fleshler, M., & Hoffman, H. S. (1962). A progression for generating variable-interval schedules. *Journal of the Experimental Analysis of Behavior*, 5(4), 529–530. https://doi.org/10.1901/jeab.1962.5-529
- Hantula, D. A. (1991). A simple BASIC program to generate values for variable-interval schedules of reinforcement. *Journal of Applied Behavior Analysis*, 24(4), 799–801. https://doi.org/10.1901/jaba.1991.24-799

## Reference implementation

[`contingency_dsl.annotations.temporal`](../../../contingency-dsl-py/src/contingency_dsl/annotations/temporal/).
