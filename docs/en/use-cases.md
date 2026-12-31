# Use Cases

> Practical scenarios showing what contingency-dsl enables and why each construct exists.
> For syntax details, see [syntax-guide.md](syntax-guide.md). For formal theory, see [operant/theory.md](../../spec/en/operant/theory.md).

---

## 1. Basic Operant Experiment

**Scenario:** A standard FR5 schedule for a pigeon key-peck experiment.

```
FR5
```

**What this does:** Every 5th key-peck produces food.

**Why it exists:** FR is the simplest ratio schedule. It generates high, steady response rates with characteristic post-reinforcement pauses (Ferster & Skinner, 1957, Ch. 3). This is the foundation of all reinforcement schedule research.

---

## 2. Concurrent Schedule with Changeover Delay

**Scenario:** Measuring preference between two VI schedules (the standard matching law procedure).

```
Conc(VI 30-s, VI 60-s, COD=2-s)
```

**What this does:** Two response keys are simultaneously available. The left key operates on VI 30-s, the right on VI 60-s. After switching keys, a 2-second changeover delay must elapse before reinforcement becomes available on the new key.

**Why COD matters:** Without COD, rapid key-switching inflates the obtained reinforcement rate on both alternatives, disrupting the orderly relationship between reinforcement rate and response allocation that the matching law describes (Herrnstein, 1961). Omitting COD in a concurrent VI-VI arrangement is a procedural concern. The DSL emits a linter WARNING (`MISSING_COD`) recommending explicit `COD` specification — `COD=0-s` is accepted for control conditions and silences the warning. Omitting COD defaults to `COD=0-s` at runtime.

**Reference:**
- Herrnstein, R. J. (1961). Relative and absolute strength of response as a function of frequency of reinforcement. *JEAB*, *4*, 267-272. https://doi.org/10.1901/jeab.1961.4-267
- Baum, W. M. (1974). On two types of deviation from the matching law. *JEAB*, *22*, 231-242. https://doi.org/10.1901/jeab.1974.22-231

**Note: COD on concurrent ratio schedules.** The effect of COD on matching sensitivity is schedule-type dependent. On conc VI VI, increasing COD tends to improve matching (reduce undermatching; Shull & Pliskoff, 1967). On concurrent ratio schedules (VR/FR), increasing COD *decreases* sensitivity (Bellow & Lattal, 2023). The DSL permits COD on any `Conc` expression — this is procedurally correct — but users should be aware that typical conc VI heuristics do not transfer to conc ratio arrangements.

- Shull, R. L., & Pliskoff, S. S. (1967). Changeover delay and concurrent schedules: Some effects on relative performance measures. *JEAB*, *10*(6), 517–527. https://doi.org/10.1901/jeab.1967.10-517
- Bellow, D. T., & Lattal, K. A. (2023). Choice dynamics in concurrent ratio schedules of reinforcement. *JEAB*, *119*(2), 337–355. https://doi.org/10.1002/jeab.828

---

## 2b. Concurrent Schedule with Fixed-Ratio Changeover

**Scenario:** Measuring preference between two VI schedules using a response-based changeover requirement instead of a time-based delay.

```
Conc(VI 30-s, VI 60-s, FRCO=2)
```

**What this does:** Two response keys are simultaneously available. To switch from one key to the other, the subject must emit 2 responses on the target key before reinforcement becomes available.

**When to use FRCO instead of COD:** FRCO imposes a *response-based* cost on switching, whereas COD imposes a *time-based* cost. In published within-subject comparisons (Hunter & Davison, 1985), FRCO tends to produce overmatching (response allocation more biased toward the richer alternative) while COD tends to produce undermatching (response allocation less biased). Use FRCO when studying the effects of response-based changeover costs or when replicating FRCO-based experiments.

**Reference:**
- Hunter, I., & Davison, M. (1985). Determination of a behavioral transfer function: White-noise analysis of session-to-session response-ratio dynamics on concurrent VI VI schedules. *Journal of the Experimental Analysis of Behavior*, *43*(1), 43–59. https://doi.org/10.1901/jeab.1985.43-43
- Pliskoff, S. S., & Fetterman, J. G. (1981). Undermatching and overmatching: The fixed-ratio changeover requirement. *JEAB*, *36*(1), 21–27. https://doi.org/10.1901/jeab.1981.36-21

---

## 3. Chained Schedule for Conditioned Reinforcement Research

**Scenario:** Testing whether stimulus change (transition between discriminative stimuli marking schedule component shifts) at component transitions functions as a conditioned reinforcer.

```
Chain(FR 5, FI 30-s)
```

**What this does:** The pigeon first completes FR 5 (initial link) in the presence of S^D-1 (e.g., red key light). Completion produces S^D-2 (e.g., green key light) and transitions to FI 30-s (terminal link). Completing FI 30-s produces food.

**Why it exists:** The stimulus change at the FR 5→FI 30-s transition serves as a conditioned reinforcer — it signals proximity to food. Kelleher & Fry (1962) showed that the consistency of the stimulus-food distance relationship determines conditioned reinforcement strength. Without chaining, you cannot study how organisms learn to work through multi-step contingencies.

**Contrast with Tand:**
```
Tand(FR 5, FI 30-s)   -- Same contingency, but NO stimulus change
```
Jwaideh (1973) showed that removing the stimulus change (Tand) shortens post-reinforcement pauses and weakens evidence of conditioned reinforcement — directly proving that the stimulus change is the active ingredient.

**References:**
- Kelleher, R. T., & Fry, W. T. (1962). Stimulus functions in chained fixed-interval schedules. *JEAB*, *5*, 167-173. https://doi.org/10.1901/JEAB.1962.5-167
- Jwaideh, A. R. (1973). Responding under chained and tandem fixed-ratio schedules. *JEAB*, *19*(2), 259. https://doi.org/10.1901/jeab.1973.19-259

---

## 4. Second-Order Schedule for Behavioral Pharmacology

**Scenario:** Maintaining stable cocaine self-administration behavior across a 2-hour session with infrequent drug delivery.

```
FI 600-s(FR 10)
```

**What this does:** The rat repeatedly completes FR 10 units (10 lever presses per unit). After each unit, a brief stimulus (a short-duration stimulus presentation, typically functioning as a conditioned reinforcer — e.g., 2-second light previously paired with drug infusion) is presented. Once the FI 600-s (10-minute) interval has elapsed and the next FR 10 unit is completed, the rat receives a cocaine infusion.

**Why it exists:** In drug self-administration research, you need:

1. **Infrequent drug delivery** — too-frequent dosing saturates the pharmacological effect and prevents behavioral analysis
2. **Stable responding throughout** — without conditioned reinforcers, behavior collapses during long inter-reinforcement intervals
3. **Structured behavioral patterns** — the unit-level scalloping reveals motivating-operation dynamics that a simple FR or FI cannot show

Second-order schedules solve all three problems. The brief stimulus acts as a conditioned reinforcer, bridging the gap between infrequent primary reinforcement episodes. Kelleher (1966) demonstrated that even with reinforcement as rare as once per 60 minutes (30 × FI 2-min), the brief stimulus alone maintained orderly, scalloped responding in each FI component.

**Why not Tand?**
```
Tand(FI 600-s, FR 10)   -- NOT equivalent
```
Tand(FI 600-s, FR 10) means: wait 600 seconds, then complete one FR 10. The organism does nothing during the 600-second wait. In contrast, `FI 600-s(FR 10)` has the organism actively completing FR 10 units throughout the interval, producing data about the temporal pattern of behavior.

**References:**
- Kelleher, R. T. (1966). Conditioned reinforcement in second-order schedules. *JEAB*, *9*, 475. https://doi.org/10.1901/jeab.1966.9-475
- Goldberg, S. R. (1973). Comparable behavior maintained under fixed-ratio and second-order schedules of food presentation, cocaine injection or d-amphetamine injection in the squirrel monkey. *Journal of Pharmacology and Experimental Therapeutics*, *186*(1), 18-30.

---

## 5. Multiple Schedule for Behavioral Contrast

**Scenario:** Demonstrating that changing reinforcement in one context affects behavior in another.

```
Mult(VI 60-s, VI 60-s)     -- Phase 1: equal schedules in both components
Mult(VI 60-s, EXT)         -- Phase 2: extinction in component 2
```

**What this does:** Two components alternate (signaled by different key colors). In Phase 1, both have VI 60-s. In Phase 2, component 2 switches to EXT. The prediction: response rate in component 1 *increases* despite its schedule being unchanged — this is behavioral contrast (Reynolds, 1961).

**Why it exists:** Multiple schedules isolate discriminative control from reinforcement effects. The discriminative stimuli (different key colors) tell the organism which schedule is in effect. Without discrimination (Mix), contrast effects are weaker or absent — proving that the stimulus-schedule correlation is necessary.

**Reference:**
- Reynolds, G. S. (1961). Behavioral contrast. *JEAB*, *4*(1), 57-71. https://doi.org/10.1901/jeab.1961.4-57

---

## 6. DRL for Timing Research

**Scenario:** Studying temporal discrimination — can the organism wait at least 20 seconds between responses?

```
DRL 20-s
```

**What this does:** Reinforcement is delivered only when the inter-response time (IRT) is ≥ 20 seconds. Responding too early resets the timer.

**Why it exists:** DRL produces a peaked IRT distribution centered near the required value, demonstrating that organisms can discriminate temporal intervals. The peak's precision reveals the organism's timing accuracy (Richards et al., 1993).

**With Limited Hold:**
```
DRL 20-s LH 5-s
```
Now the response must come between 20-s and 25-s after the previous response. Too early or too late — no reinforcement. This sharpens the temporal window and reveals finer-grained timing abilities (Kramer & Rilling, 1970).

**References:**
- Richards, R. W., Sabol, T. J., & Seiden, L. S. (1993). DRL interresponse-time distributions. *JEAB*, *60*, 361. https://doi.org/10.1901/jeab.1993.60-361
- Kramer, T. J., & Rilling, M. (1970). Differential reinforcement of low rates: A selective critique. *Psychological Bulletin*, *74*(4), 225-254. https://doi.org/10.1037/h0029813

---

## 7. Progressive Ratio for Reinforcer Efficacy Assessment

**Scenario:** Measuring how "hard" an organism will work for a reinforcer (breakpoint analysis).

```
PR(hodos)
```

**What this does:** The ratio requirement increases after each reinforcement: 1, 2, 4, 6, 9, 12, 15, 20, 25, ... (Hodos, 1961). The session continues until the organism stops responding for a criterion period (breakpoint).

**Why it exists:** The breakpoint is a quantitative measure of reinforcer efficacy. Higher-value reinforcers produce higher breakpoints. In behavioral pharmacology, PR breakpoints compare the reinforcing strength of different drug doses.

**References:**
- Hodos, W. (1961). Progressive ratio as a measure of reward strength. *Science*, *134*(3483), 943-944. https://doi.org/10.1126/science.134.3483.943
- Richardson, N. R., & Roberts, D. C. S. (1996). Progressive ratio schedules in drug self-administration studies in rats. *Journal of Neuroscience Methods*, *66*(1), 1-11. https://doi.org/10.1016/0165-0270(95)00153-0

---

## 8. Sidman Free-Operant Avoidance

**Scenario:** Measuring avoidance behavior maintained by negative reinforcement, where responses postpone an otherwise scheduled shock.

```
Sidman(SSI=20-s, RSI=5-s)
  @punisher("shock", intensity="0.5mA")
  @operandum("lever")
```

**What this does:** In the absence of responses, shocks are delivered every 20 seconds (SSI = Shock-Shock Interval). Each lever press postpones the next shock by 5 seconds (RSI = Response-Shock Interval). Formally, `next_shock = max(last_shock + SSI, last_response + RSI)`. Well-trained rats maintain responding indefinitely, keeping the interval between responses slightly shorter than RSI.

**Why it exists:** Sidman (1953) demonstrated that avoidance behavior can be maintained without any explicit warning stimulus — the temporal contingency alone suffices. This became a foundational procedure for studying aversive control, anxiety models, and negative reinforcement in behavioral pharmacology. Sidman avoidance cannot be expressed in the F/V/R × R/I/T reinforcement schedule matrix because it has **two independent temporal parameters** with distinct semantics and a response-contingent rescheduling rule.

**Alias equivalence.** `@punisher` is used here to make the experimenter's intent explicit, but `@reinforcer` is an equivalent alias:

```
Sidman(SSI=20-s, RSI=5-s) @reinforcer("shock", intensity="0.5mA")  -- equivalent
```

Both forms produce the same AST node.

**Composition with other schedules.** Sidman can appear inside any compound combinator, e.g., as a link in a chained schedule (de Waard, Galizio, & Baron, 1979):

```
Chain(FR 10 @reinforcer("food"),
      Sidman(SSI=20-s, RSI=5-s) @punisher("shock"))
```

**References:**
- Sidman, M. (1953). Two temporal parameters of the maintenance of avoidance behavior by the white rat. *Journal of Comparative and Physiological Psychology*, *46*(4), 253-261. https://doi.org/10.1037/h0060730
- Hineline, P. N. (1977). Negative reinforcement and avoidance. In W. K. Honig & J. E. R. Staddon (Eds.), *Handbook of operant behavior* (pp. 364-414). Prentice-Hall.
- de Waard, R. J., Galizio, M., & Baron, A. (1979). Chained schedules of avoidance. *JEAB*, *32*(3), 399-407. https://doi.org/10.1901/jeab.1979.32-399

---

## 9. Operant Variability with Lag Schedule

**Scenario:** Reinforcing response variability directly — training a subject to
emit response patterns that differ from recent responses. Used in applied
settings (ASD language therapy, creativity research) and basic research
(operant variability, Neuringer's program).

```
Lag(5, length=8)
  @reinforcer("grain")
  @operandum("left_key") @operandum("right_key")
```

**What this does:** The subject emits 8-peck sequences on two keys (LLLLLLLL,
LLLLLLLR, ..., RRRRRRRR = 256 possible sequences). A sequence is reinforced
only if it differs from each of the previous 5 sequences (Page & Neuringer,
1985). Well-trained pigeons produce near-random sequence distributions under
Lag 50 (Experiment 3), demonstrating that variability itself is a reinforceable
operant dimension.

**Why it exists:** Page & Neuringer (1985) showed that reinforcement
contingencies can directly control response variability, overturning Schwartz's
(1980) conclusion that variability cannot be operantly reinforced. This became
the foundational procedure for operant variability research and has been used in
ASD stereotypy reduction (Miller & Neuringer, 2000), autism mand training (Lee,
McComas, & Jawor, 2002), and creativity studies.

**Simple form for applied research.** For individual-response variability
(e.g., mand training), omit `length` — it defaults to 1:

```
Lag 5
  @reinforcer("praise+token")
  @target("varied mand across requests")
```

This treats each individual response (mand, tact, or lever press) as the unit,
reinforcing only responses that differ from the previous 5.

**Lag 0 as a control condition.** `Lag 0` is legal and is semantically
equivalent to CRF — useful as an explicit control in experiments comparing
"variability-required" vs "variability-allowed" conditions (Page & Neuringer's
Experiment 5 yoked control):

```
Mult(Lag(5, length=8), Lag 0)    -- variability vs no-variability baseline
```

**Composition with Mult.** A common pattern in Neuringer's program is to
alternate variability training with a CRF baseline or fixed-pattern schedule:

```
Mult(Lag(5, length=8), CRF, BO=5-s)
  @sd("red_light", component=1)
  @sd("green_light", component=2)
  @reinforcer("grain")
```

**References:**
- Page, S., & Neuringer, A. (1985). Variability is an operant. *Journal of Experimental Psychology: Animal Behavior Processes*, *11*(3), 429-452. https://doi.org/10.1037/0097-7403.11.3.429
- Neuringer, A. (2002). Operant variability: Evidence, functions, and theory. *Psychonomic Bulletin & Review*, *9*(4), 672-705. https://doi.org/10.3758/BF03196324
- Miller, N., & Neuringer, A. (2000). Reinforcing variability in adolescents with autism. *JABA*, *33*(2), 151-165. https://doi.org/10.1901/jaba.2000.33-151
- Lee, R., McComas, J. J., & Jawor, J. (2002). The effects of differential and lag reinforcement schedules on varied verbal responding by individuals with autism. *JABA*, *35*(4), 391-402. https://doi.org/10.1901/jaba.2002.35-391

---

## 10. Discriminated Avoidance

**Scenario:** A trial-based avoidance procedure where a warning signal (CS)
precedes an aversive stimulus (US). The subject can avoid the US by responding
during the CS-US interval. Used in fear conditioning, anxiety research, and
aversive control studies.

> **Keyword:** `DiscriminatedAvoidance` (short alias: `DiscrimAv`)

```
DiscriminatedAvoidance(CSUSInterval=10-s, ITI=3-min, mode=response_terminated, MaxShock=110-s)
  @punisher("shock", intensity="1.0mA")
  @sd("light", modality="visual")
  @species("dog")
```

**What this does:** A light CS is presented. If the dog jumps the barrier within
10 seconds, shock is avoided (avoidance trial). If the dog fails to respond
within 10s, shock begins and continues until the dog jumps (escape trial), for
110 seconds at most: the trial ends 2 minutes after CS onset. The next CS appears 3 minutes after the current CS
onset regardless of trial outcome.

**Why it exists:** Solomon & Wynne (1953) demonstrated that discriminated
avoidance produces extremely persistent behavior — dogs continued to avoid after
hundreds of extinction trials. This paradigm is fundamental to understanding
anxiety, phobias, and the persistence of avoidance behavior in clinical
populations.

**Fixed-duration variant.** Some procedures use a brief, non-escapable US
(e.g., a 0.5s shock pulse):

```
DiscriminatedAvoidance(CSUSInterval=10-s, ITI=3-min, mode=fixed, ShockDuration=0.5-s)
  @punisher("shock", intensity="0.5mA")
```

**Composition with Chain.** A chained schedule where completing a food-
reinforced ratio transitions into a discriminated avoidance component:

```
Chain(FR 10 @reinforcer("food"),
      DiscrimAv(CSUSInterval=10-s, ITI=3-min, mode=response_terminated))
```

**References:**
- Solomon, R. L., & Wynne, L. C. (1953). Traumatic avoidance learning: Acquisition in normal dogs. *Psychological Monographs: General and Applied*, 67(4), 1-19. https://doi.org/10.1037/h0093649

---

## 11. Punishment Overlay

**Scenario:** Studying the effect of response-contingent punishment on operant
behavior maintained by a reinforcement schedule. The baseline reinforcement
continues while punishment is added on top.

```
Overlay(VI 60-s, FR 1)
  @reinforcer("food")
  @punisher("shock", intensity="0.5mA")
```

**What this does:** Food reinforcement is delivered on a VI 60-s schedule.
Simultaneously, every response (FR 1) produces a brief shock. Both
contingencies operate on the same response stream. This allows the
experimenter to observe how punishment suppresses responding relative to the
unpunished baseline rate.

**Why it exists:** Azrin & Holz (1966) established the standard paradigm for
studying punishment: maintain responding with a reinforcement schedule, then
superimpose punishment of varying intensity or schedule. This reveals the
functional relationship between punishment parameters and response suppression,
while the baseline schedule ensures there is behavior to suppress.

**Intermittent punishment.** Not every response needs to be punished:

```
Overlay(VI 60-s, VI 30-s)
  @reinforcer("food")
  @punisher("shock", intensity="0.5mA")
```

**Concurrent baseline with punishment.** Punishment overlaid on a matching-law
preparation:

```
Overlay(Conc(VI 60-s, VI 180-s, COD=2-s), FR 1)
  @reinforcer("food")
  @punisher("shock", intensity="0.5mA")
```

**Changeover-only punishment (Todorov, 1971).** Punishing only the switching
response on a concurrent VI VI baseline:

```
Overlay(Conc(VI 30-s, VI 60-s, COD=2-s), FR 1, target=changeover)
  @reinforcer("food")
  @punisher("shock", intensity="0.5mA")
```

This suppresses changeover responses without punishing the operant responses
themselves, isolating the aversive effect on switching behavior.

**Asymmetric directional punishment (PUNISH directive).** When the experimenter
wants different punishers in each changeover direction — e.g., stronger
punishment switching away from the richer schedule:

```
Conc(VI 30-s, VI 60-s, COD=2-s,
     PUNISH(1->2)=FR 1, PUNISH(2->1)=FR 1)
  @reinforcer("food")
  @punisher("shock", intensity="0.5mA")
```

With intensity annotations on each punisher schedule, asymmetric punishment
intensities (Todorov, 1971, Exp. 1) become representable directly.

**Component-specific punishment (de Villiers, 1980).** Punishing all responses
on a particular component while leaving the other unpunished:

```
Conc(VI 30-s, VI 60-s, COD=2-s, PUNISH(1)=VI 30-s)
  @reinforcer("food")
  @punisher("shock", intensity="0.5mA")
```

de Villiers (1980) used this paradigm to test the subtractive model of
punishment against competing suppression models in conc VI VI.

**References:**
- Azrin, N. H., & Holz, W. C. (1966). Punishment. In W. K. Honig (Ed.), *Operant behavior: Areas of research and application* (pp. 380-447). Appleton-Century-Crofts.
- Critchfield, T. S., Paletz, E. M., MacAleese, K. R., & Newland, M. C. (2003). Punishment in human choice: Direct or competitive suppression? *JEAB*, 80(1), 1-27. https://doi.org/10.1901/jeab.2003.80-1
- de Villiers, P. A. (1980). Toward a quantitative theory of punishment. *JEAB*, 33(1), 15-25. https://doi.org/10.1901/jeab.1980.33-15
- Farley, J. (1980). Reinforcement and punishment effects in concurrent schedules: A test of two models. *JEAB*, 33(3), 311-326. https://doi.org/10.1901/jeab.1980.33-311
- Todorov, J. C. (1971). Concurrent performances: Effect of punishment contingent on the switching response. *JEAB*, 16(1), 51-62. https://doi.org/10.1901/jeab.1971.16-51

---

## 12. Shaping with Percentile Schedule (Operant.Stateful)

**Scenario:** Shaping lever-press IRT using a percentile schedule — the quantitative basis for automated shaping (Galbicka, 1994).

```
@species("Rattus norvegicus") @n(4)
@deprivation(hours=23, target="food")
Pctl(IRT, 50, window=20) @reinforcer("food pellets")
```

**What this does:** Reinforces lever presses whose IRT falls at or below the median of the last 20 IRTs. As the rat's IRTs shorten, the threshold automatically adapts — creating continuous shaping pressure without manual experimenter intervention.

**Why Pctl rather than DRL?**

| Schedule | Criterion | Adapts? | Use case |
|---|---|---|---|
| `DRL 5-s` | Fixed at 5 seconds | No | Maintain existing temporal discrimination |
| `Pctl(IRT, 50)` | Median of recent IRTs | Yes | Shape IRT toward shorter/longer values |

**Compound examples:**

```
-- Multiple schedule: shaping phase vs extinction control
Mult(Pctl(IRT, 50), EXT, BO=5-s)

-- Concurrent: shape different dimensions on different operanda
Conc(Pctl(IRT, 30), Pctl(force, 75, dir=above), COD=2-s)

-- Named binding for readability (note: `shaping` is a reserved keyword; pick another name)
let pctl_sched = Pctl(IRT, 50, window=20)
Mult(pctl_sched, EXT)
```

**Clinical application (ABA):**

```
-- Shape vocalization duration in ASD intervention
Pctl(duration, 50, window=15) @target("vocalization") @function("access")
```

**Key insight:** A single `Pctl(IRT, 50)` already performs shaping — the adaptive threshold ensures the distribution shifts continuously. Staged rank changes (50→40→30) control shaping speed and are handled by contingency-core phase transitions.

**References:**
- Platt, J. R. (1973). Percentile reinforcement. In G. H. Bower (Ed.), *The psychology of learning and motivation* (Vol. 7, pp. 271–296). Academic Press.
- Galbicka, G. (1994). Shaping in the 21st century. *JABA*, *27*(4), 739–760. https://doi.org/10.1901/jaba.1994.27-739
- Athens, E. S., Vollmer, T. R., & Pipkin, C. C. (2007). Shaping academic task engagement with percentile schedules. *JABA*, *40*(3), 475–488.

---

## 13. Parametric Dose-Response with Interleaved Recovery (Experiment Layer)

**Scenario:** A drug-self-administration dose-response study where each test dose is followed by a return-to-baseline period — the canonical structure of behavioral-pharmacology JEAB papers (e.g., John & Nader, 2016). Six unit doses are tested in sequence; between each pair, the animal returns to a fixed reference dose for 3+ stable sessions.

```
@species("rhesus monkey") @n(4)
@apparatus(chamber="primate-test", operandum="lever")

phase Recovery:
  sessions >= 3
  stable(visual)
  FI 600-s(FR 30)
  @reinforcer("cocaine", dose="0.1mg/kg")

progressive DoseResponse:
  steps dose = [0.003, 0.01, 0.03, 0.1, 0.3, 0.56]
  interleave Recovery
  sessions >= 5
  stable(visual)
  FI 600-s(FR 30)
  @reinforcer("cocaine", dose="{dose}mg/kg")
```

**What this does:**
- `phase Recovery` is declared **before** the progressive_decl (no forward references — constraint 74)
- Because `Recovery` is referenced by `interleave`, it becomes a **template** (constraint 76) and does not appear standalone in the timeline
- The `interleave Recovery` clause uses default **intercalate** semantics: a clone of `Recovery` is inserted after every dose condition, including the last one
- The expansion produces 12 phases — 6 doses + 6 recoveries — matching the paper's Method "*each dose was followed by a return to baseline*" exactly
- Cloned recoveries carry `Recovery`'s verbatim `@reinforcer("cocaine", dose="0.1mg/kg")` annotation (annotation locality, theory.md Definition 16, Property 4); the progressive_decl's `{dose}` placeholder does not leak into clones

**Resolved phase sequence:**

```
DoseResponse_1, Recovery_after_DoseResponse_1,
DoseResponse_2, Recovery_after_DoseResponse_2,
DoseResponse_3, Recovery_after_DoseResponse_3,
DoseResponse_4, Recovery_after_DoseResponse_4,
DoseResponse_5, Recovery_after_DoseResponse_5,
DoseResponse_6, Recovery_after_DoseResponse_6
```

**Why this matters:** Without `interleave`, the user would hand-write 12 `phase` declarations whose schedule and most annotations are identical — losing the 1:1 correspondence between paper Method and DSL. The `interleave` clause keeps the DSL terse while preserving the structural fidelity of the experimental design.

**Variants:**
- `interleave Recovery no_trailing` — switch to **intersperse** semantics (no recovery after the final dose). Produces 11 phases.
- `interleave Recovery` followed by `interleave Probe` — gap block contains both phases in declaration order. Useful for designs where each test condition is followed by a recovery + a probe trial.

**References:**
- John, W. S., & Nader, M. A. (2016). Dose-response procedures for cocaine self-administration in rhesus monkeys. *Journal of the Experimental Analysis of Behavior* (style reference).
- Sidman, M. (1960). *Tactics of scientific research*. Basic Books. (Foundational treatment of within-subject parametric designs.)

---

## 14. Complex Real-World Experiment

**Scenario:** A two-component multiple schedule where one component uses a concurrent arrangement and the other uses a chained procedure, with program-level defaults.

```
COD = 2-s
LH = 10-s

let choice_component = Conc(VI 30-s, VI 60-s)
let chain_component = Chain(FR 10, FI 30-s)
Mult(choice_component, chain_component)
```

**What this does:**
- Component 1 (S^D-1): Concurrent VI 30-s VI 60-s with 2-s COD — the organism can allocate responses between two alternatives
- Component 2 (S^D-2): Chained FR 10→FI 30-s — the organism first completes 10 responses, then waits ~30-s for food
- Components alternate with discriminative stimulus changes
- All schedules have a 10-s limited hold
- The `let` bindings make the multi-line program readable

**Why this matters:** Real experiments combine multiple schedule types. The DSL's composability means you can express any arrangement that the behavioral literature describes — and the named bindings keep complex designs readable.

---

## 15. Respondent-Only Procedure (Standalone Pavlovian Conditioning)

**Scenario:** A purely Pavlovian procedure with no operant response — a rare but representative case in EAB (e.g., fear-conditioning preparations, salivary-conditioning studies, taste-aversion baselines).

```
Phase(
  name = "pavlovian_acquisition",
  respondent = Pair.ForwardDelay(tone, shock, isi=10-s, cs_duration=10-s),
  criterion = FixedSessions(n=8)
)
  @species("rat") @n(8)
  @cs(label="tone", duration=10-s, modality="auditory")
  @us(label="shock", intensity="0.5mA", delivery="unsignaled")
  @iti(distribution="exponential", mean=120-s)
```

**What this does:** Eight sessions of forward-delay Pavlovian conditioning. Conditioned responding (e.g., freezing) is measured via apparatus-specific video-analysis pipelines; the DSL records the contingency and the CS/US/ITI metadata.

**Why it exists:** Respondent-only procedures are the simplest expression of two-term CS-US contingencies. They establish the baseline associations that composed programs (CER, PIT) subsequently exploit; autoshaping is itself a respondent-only procedure. Even when EAB papers use operant baselines as measurement platforms, respondent conditioning principles inform the interpretation.

**Alternative respondent primitives for specific research questions:**

```
TrulyRandom(tone, shock, p=0.2)              -- Rescorla (1967) control
ExplicitlyUnpaired(tone, shock, min_separation=30-s)
                                              -- Ayres et al. (1975) refined control
Contingency(p_us_given_cs=0.6, p_us_given_no_cs=0.4)
                                              -- arbitrary point in contingency space
Differential(tone_plus, tone_minus, shock)   -- A+/B− discrimination
```

**References:**
- Pavlov, I. P. (1927). *Conditioned reflexes* (G. V. Anrep, Trans.). Oxford University Press.
- Rescorla, R. A. (1967). Pavlovian conditioning and its proper control procedures. *Psychological Review*, *74*(1), 71-80. https://doi.org/10.1037/h0024109

---

## 16. Composed Procedure: CER with Operant Baseline

**Scenario:** Conditioned suppression (CER) — the canonical composed procedure combining an appetitive operant baseline with a Pavlovian aversive overlay. Suppression of operant responding during CS relative to the pre-CS baseline quantifies the Pavlovian association.

```
PhaseSequence(
  Phase(
    name = "baseline",
    operant = VI 60-s,
    criterion = Stability(window=5, tolerance=0.10)
  ),
  Phase(
    name = "cer_training",
    operant = VI 60-s,
    respondent = Pair.ForwardDelay(tone, shock, isi=60-s, cs_duration=60-s),
    criterion = FixedSessions(n=10)
  )
)
  @cs(label="tone", duration=60-s, modality="auditory")
  @us(label="shock", intensity="0.5mA", delivery="unsignaled")
```

**What this does:** A VI 60-s baseline is brought to stability; a Pavlovian overlay is then superimposed. The operant schedule continues during CS — what changes is the aversive CS-shock contingency.

**Why composed rather than punishment?** The US is delivered **independently of the operant response** (Pavlovian, two-term) rather than **contingent on the response** (operant punishment, three-term). The structural distinction determines classification: CER lives in `composed/`; punishment lives in `operant/` (see `Overlay` and `PUNISH`).

**PIT variant** — Pavlovian and instrumental training are independent, with a transfer test:

```
PhaseSequence(
  Phase(name="pavlovian_training",
        respondent=Pair.ForwardDelay(tone, food, isi=10-s, cs_duration=10-s)),
  Phase(name="instrumental_training",
        operant=VI 60-s),
  Phase(name="transfer_test",
        operant=EXT,
        respondent=CSOnly(tone, trials=8))
)
  @cs(label="tone", duration=10-s, modality="auditory")
  @us(label="food", intensity="45mg_pellet", delivery="signaled")
```

**References:**
- Estes, W. K., & Skinner, B. F. (1941). Some quantitative properties of anxiety. *Journal of Experimental Psychology*, *29*(5), 390-400. https://doi.org/10.1037/h0062283
- Annau, Z., & Kamin, L. J. (1961). The conditioned emotional response as a function of intensity of the US. *Journal of Comparative and Physiological Psychology*, *54*(4), 428-432. https://doi.org/10.1037/h0042199
- Estes, W. K. (1948). Discriminative conditioning. II. Effects of a Pavlovian conditioned stimulus upon a subsequently established operant response. *Journal of Experimental Psychology*, *38*(2), 173-177. https://doi.org/10.1037/h0057525

---

## 17. Augmenting a Schedule Expression with `@cs` / `@us` Annotations

**Scenario:** Use the respondent-annotator to attach CS/US metadata to an existing operant schedule that shares a stimulus with a Pavlovian procedure elsewhere in the session. The annotations make implicit information — the CS label, its modality, the US intensity — explicit for reproducibility and apparatus verification without changing the operant schedule's grammar.

```
Mult(VI 30-s, EXT, BO=5-s)
  @sd("tone", component=1)
  @cs(label="tone", duration=60-s, modality="auditory")
  @us(label="food", intensity="45mg_pellet", delivery="signaled")
  @iti(distribution="fixed", mean=30-s, jitter=0)
```

**What this does:** A multiple schedule where a tone signals the VI 30-s component is augmented with `@cs` / `@us` / `@iti` metadata. The `@sd` and `@cs` annotations describe the **same physical stimulus** from two different perspectives — the operant annotation labels it as a discriminative stimulus; the respondent annotation labels it as a CS with modality and duration.

**Why both annotations?** A single tone stimulus can function as an S^D for operant responding **and** as a CS for Pavlovian associations; the DSL does not privilege one interpretation. Making both labels explicit in source supports (a) apparatus-verification pipelines that need the stimulus's physical parameters, and (b) compilation to Methods sections that describe the same stimulus from the operant and respondent perspectives.

**When to use:**
- The schedule has stimulus labeling that is also relevant to a Pavlovian interpretation
- Apparatus verification pipelines need CS duration / modality / US intensity
- Publication pipelines need a reader-friendly CS/US window specification

**When not to use:**
- Pure operant procedures with no respondent interpretation — use only `@sd`
- Pure respondent procedures — use only `@cs` / `@us`; `@sd` is not needed

**References:**
- Rescorla, R. A., & Solomon, R. L. (1967). Two-process learning theory: Relationships between Pavlovian conditioning and instrumental learning. *Psychological Review*, *74*(3), 151-182. https://doi.org/10.1037/h0024475

---

## 18. Respondent Extension Point — Adding Tier B Primitives Without Modifying the Core

**Scenario:** A research program needs to express blocking (Kamin, 1969), latent inhibition (Lubow & Moore, 1959), renewal (Bouton & Bolles, 1979), or another Tier B respondent procedure that the Core DSL does not provide. The respondent extension point allows the companion package `contingency-respondent-dsl` — or any third-party registry — to add these primitives **without modifying the contingency-dsl grammar**.

**How the extension point works.** `respondent/grammar.md` declares:

```ebnf
RespondentExpr ::=
      CoreRespondentPrimitive        -- Tier A (Pair.*, Extinction, CSOnly, etc.)
    | ExtensionRespondentPrimitive    -- third-party, program-scoped

ExtensionRespondentPrimitive ::=
      Identifier "(" ArgList? ")"     -- resolved via respondent registry
```

A program loads a registry that maps identifiers to extension primitives; the parser accepts those identifiers as respondent expressions; unregistered identifiers produce a parse error within that program's scope.

**Example — loading Tier B primitives from `contingency-respondent-dsl`:**

```
-- Program declares that it loads the contingency-respondent-dsl registry
-- (this declaration lives in a program-configuration file or CLI flag,
--  not in the DSL source)

PhaseSequence(
  Phase(name="phase_1",
        respondent = Pair.ForwardDelay(noise, shock, isi=10-s, cs_duration=10-s)),
  Phase(name="phase_2_blocking",
        respondent = Blocking(added_cs=tone,
                              established_cs=noise,
                              us=shock))
)
```

Here `Blocking(...)` is an **extension primitive** provided by `contingency-respondent-dsl`; it is not part of the Tier A respondent grammar. The Core grammar does not need to change; the program's registry resolves `Blocking` to its structural semantics.

**Similarly for latent inhibition, renewal, and other Tier B procedures:**

```
LatentInhibition(cs=tone, pre_exposure_trials=40)
Renewal(training_context=A, extinction_context=B, test_context=A)
Reinstatement(cs=tone, us=shock)
SpontaneousRecovery(cs=tone, recovery_interval=24h)
```

**Why the extension point matters.**
- **Core grammar remains immutable.** Adding Tier B procedures does not require editing the contingency-dsl grammar, schema, or conformance fixtures.
- **Program-scoped closure.** Different laboratories can provide different extension registries without conflicts; a program loading only Tier A is still fully parseable.
- **Static verification boundary.** Tier A primitives are fully statically verifiable by the Core; extension primitives supply their own verification rules.

**When to use the Respondent layer vs. the extension point:**

| Situation | Use |
|---|---|
| Forward/trace/simultaneous/backward pairing, contingency space, differential conditioning | **Tier A primitives** (Core) |
| ITI structure, extinction, CS-only or US-only presentations | **Tier A primitives** (Core) |
| Blocking, overshadowing, latent inhibition, conditioned inhibition | **Respondent extension** (via `contingency-respondent-dsl`) |
| Renewal, reinstatement, spontaneous recovery, counterconditioning | **Respondent extension** (via `contingency-respondent-dsl`) |
| New structural CS-US relationships not yet in either tier | **Respondent extension** (custom registry) |

**Distinction from respondent-annotator.** The respondent-annotator (`@cs`, `@us`, `@iti`, `@cs_interval`) adds **metadata** to existing primitives. The respondent extension point adds **new primitives** with their own grammar. These are orthogonal mechanisms: annotations do not change the parse tree; extensions do.

**References:**
- Kamin, L. J. (1969). Predictability, surprise, attention, and conditioning. In B. A. Campbell & R. M. Church (Eds.), *Punishment and aversive behavior* (pp. 279-296). Appleton-Century-Crofts.
- Lubow, R. E., & Moore, A. U. (1959). Latent inhibition: The effect of nonreinforced pre-exposure to the conditional stimulus. *Journal of Comparative and Physiological Psychology*, *52*(4), 415-419. https://doi.org/10.1037/h0046700
- Bouton, M. E., & Bolles, R. C. (1979). Contextual control of the extinction of conditioned fear. *Learning and Motivation*, *10*(4), 445-466. https://doi.org/10.1016/0023-9690(79)90057-2

---

## Summary: What Each Construct Enables

| Construct | Enables | Without It |
|-----------|---------|-----------|
| `Conc` | Preference measurement, matching law | Cannot study choice allocation |
| `Chain` / `Tand` | Multi-step contingencies, conditioned reinforcement | Limited to single-step schedules |
| `Mult` / `Mix` | Stimulus control, behavioral contrast | Cannot separate discrimination from reinforcement |
| `XX(YY)` second-order | Lean-schedule maintenance, drug self-admin | Behavior collapses under low reinforcement rates |
| `DRL` / `DRH` / `DRO` | IRT control, timing, omission training | Cannot reinforce temporal properties |
| `LH` | Temporal availability windows | Unlimited response opportunity distorts data |
| `PR` | Reinforcer efficacy measurement | No quantitative breakpoint metric |
| `COD` / `FRCO` | Clean concurrent data | Inflated reinforcement from rapid switching |
| `Sidman` | Free-operant avoidance, aversive control | Cannot express unsignaled avoidance procedures |
| `DiscrimAv` | Discriminated avoidance, fear conditioning, anxiety research | Cannot express trial-based CS-predicted avoidance |
| `Overlay` | Punishment overlay, suppression studies | Cannot express punishment on maintained behavior |
| `Lag` | Operant variability, ASD stereotypy reduction, creativity research | Cannot reinforce response variability directly |
| `Pctl` | Automated shaping, adaptive differentiation, clinical shaping | Manual shaping only; no quantitative criterion |
| `let` | Readable complex programs | Unreadable nested expressions |
| `phase` / `progressive` / `shaping` | Multi-phase experimental designs (A-B-A reversal, parametric studies, Skinner response shaping) | Cannot express across-session structure declaratively |
| `interleave` | Dose-response, reinforcer-magnitude, intervening-baseline designs (1:1 with paper Method) | Hand-write 2N phases with mostly identical bodies |
| `Pair.ForwardDelay` / `Pair.Backward` / ... | Pavlovian (two-term) procedures, fear / appetitive conditioning | Cannot express respondent contingencies |
| `Contingency(p, q)` / `TrulyRandom` / `ExplicitlyUnpaired` | Rescorla (1967) contingency-space controls | Cannot express the contingency-space formalism |
| `Differential(cs+, cs−, us)` | A+/B− Pavlovian discrimination | Cannot express contrastive CS training |
| Composed programs (operant and respondent primitives inside `phase` blocks) | CER / PIT | Cannot express operant × respondent composites |
| `@omission` / `@avoidance` on respondent primitives | Omission / avoidance in the respondent vocabulary | Cannot express response→US cancellation on a Pavlovian pair |
| `@cs` / `@us` / `@iti` / `@cs_interval` | CS/US metadata on any primitive; cross-cuts Procedure/Apparatus/Measurement | Cannot record reader-friendly CS/US windows |
| Respondent extension point | Tier B procedures (blocking, overshadowing, renewal, ...) via `contingency-respondent-dsl` | Tier B procedures require Core grammar changes |

---

## References (Additional)

- Catania, A. C. (2013). *Learning* (5th ed.). Sloan Publishing.
- Cooper, J. O., Heron, T. E., & Heward, W. L. (2020). *Applied behavior analysis* (3rd ed.). Pearson.
- Ferster, C. B., & Skinner, B. F. (1957). *Schedules of reinforcement*. Appleton-Century-Crofts.
