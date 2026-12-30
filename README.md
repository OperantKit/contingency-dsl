# contingency-dsl

:jp: [日本語版 README](README.ja.md)

**A language for writing a schedule of reinforcement in one line.** The abbreviations you already write in a Method section become a program that runs.

<p align="center"><img src="docs/assets/anatomy.en.svg" width="880" alt="How to read Conc(VI 30-s, VI 60-s, COD=2-s). Two levers at once. Food is set up after 30 s on average on lever 1 and 60 s on lever 2, and the next press delivers it. After a switch, there is no food for 2 s"></p>

- **You can already read it.** `FR 5`, `VI 60-s`, `DRL 10-s`. If you read the papers, there is little new to learn.
- **It builds like blocks.** Concurrent, chained, multiple: put one expression inside another.
- **It notices what you left out.** A concurrent schedule with no changeover delay gets a warning before it runs.
- **Operant and respondent, in the same words.** Pairing a tone with food is one line too.
- **It connects to papers.** Write a Method section from an expression, or get an expression from a Method section.

[Learn the notation →](docs/en/syntax-guide.md)

## An experiment that grows line by line

```haskell
VI 60-s                                               -- food is set up after 60 s on average
VI 60-s LH 5-s                                        -- and can be taken for only 5 s
Conc(VI 60-s LH 5-s, VR 20, COD=2-s)                  -- one more lever
Chain(FI 10-s, Conc(VI 60-s LH 5-s, VR 20, COD=2-s))  -- one more link in front
```

Write that last line by hand, and you have four timers and a counter. You also have to decide which lever holds its food, and what starts over after a switch. In an expression, you add a piece where you want it.

## See the gap before you run it

A Method section that says only "concurrent VI 30-s VI 60-s" leaves the changeover delay for the next lab to guess. Write it as an expression, and the parser points out what is missing.

```python
from contingency_dsl import ParseError, analyze, parse

for warning in analyze(parse("Conc(VI 30-s, VI 60-s)")).warnings:
    print(warning)
# MISSING_COD: Conc without COD specification — consider adding COD for procedural completeness (Herrnstein, 1961)

try:
    parse("Conc(VI 30-s, VI 60-s")
except ParseError as error:
    print(error)
# line 1, col 22: expected RPAREN (Conc closing paren), got EOF ''
```

With Python 3.11 or newer, install the parser and try it.

```bash
pip install operantkit-contingency-dsl-py
```

## Where one line can go

| Take the expression and… | |
|---|---|
| **Run it** | From the command line with [operantkit-cli →](https://github.com/OperantKit/operantkit-cli), or in your own program with [contingency-py →](https://github.com/OperantKit/contingency-py) or [contingency-rs →](https://github.com/OperantKit/contingency-rs) |
| **Put it in a paper** | As a Method section in English or Japanese, with [contingency-dsl2procedure →](https://github.com/OperantKit/contingency-dsl2procedure) |
| **Take it from a paper** | Out of a published Method section, with [contingency-procedure2dsl →](https://github.com/OperantKit/contingency-procedure2dsl) |
| **See it** | The times when reinforcers are set up, on a time axis, with [schedule-visualizer →](https://github.com/OperantKit/schedule-visualizer) |

## Examples of procedures

| Procedure | Expression |
|---|---|
| 20 responses or 60 s, whichever comes first | `Alt(FR 20, FI 60-s)` |
| Multiple | `Mult(FR 5, EXT)` |
| Concurrent chains | `Conc(Chain(VI 60-s, FI 10-s), Chain(VI 60-s, FI 20-s), COD=2-s)` |
| Sidman avoidance | `Sidman(SSI=20-s, RSI=5-s)` |
| Matching-to-sample | `MTS(comparisons=3, consequence=CRF, ITI=5-s)` |
| Delay conditioning | `Pair.ForwardDelay(tone, food, isi=10-s, cs_duration=10-s)` |

Subjects and apparatus go next to the expression as annotations. [Annotations →](docs/en/annotations.md) Procedures built from several stages, such as blocking and renewal, are added by [contingency-respondent-dsl →](https://github.com/OperantKit/contingency-respondent-dsl)

- [More expressions](docs/en/syntax-examples.md)
- [What each construct is for](docs/en/use-cases.md)
- [Published procedures as expressions](docs/en/paper-examples.md)

## The same meaning in every language

This repository is the specification of the language. It holds the grammar, the JSON Schema of a parsed expression, and test cases that pair an expression with its correct result. Write a parser in any language, and you can check that the same expression means the same thing.

- Existing parsers: [Python](https://github.com/OperantKit/contingency-dsl-py), [Rust](https://github.com/OperantKit/contingency-dsl-rs)
- Specification: [architecture](spec/en/architecture.md), [design philosophy](spec/en/design-philosophy.md), [operant grammar](spec/en/operant/grammar.md), [respondent grammar](spec/en/respondent/grammar.md), [foundations grammar](spec/en/foundations/grammar.md)
- [Format of the test cases](conformance/README.md), [checking and developing](docs/en/development.md), [Tree-sitter and Langium grammars](docs/en/tooling.md)
- [Notes for AI coding agents](AGENTS.md)

## Citation and license

To cite this repository, use [CITATION.cff](CITATION.cff). MIT License. See [LICENSE](LICENSE).
