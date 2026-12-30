# Checking and developing

:jp: [日本語版](../ja/development.md)

How to check a parser or a parsed expression against this repository, and how to rebuild the generated grammars.

## Checking a parsed expression

```bash
git clone https://github.com/OperantKit/contingency-dsl
cd contingency-dsl
pip install operantkit-contingency-dsl-py jsonschema
```

Run this from the root of the clone. It checks the parsed form against the JSON Schema, then replays one test case.

```python
import json
from pathlib import Path

from contingency_dsl import ParseError, parse, to_dict
from jsonschema import Draft202012Validator

schema = json.loads(Path("schema/operant/ast.schema.json").read_text(encoding="utf-8"))
validator = Draft202012Validator(schema)

ast = to_dict(parse("Conc(VI 30-s, VI 60-s, COD=2-s)"))
print(ast["schedule"]["params"])  # {'COD': {'value': 2.0, 'time_unit': 's'}}
print(validator.is_valid(ast))  # True

ast["schedule"]["components"][0]["dist"] = "X"  # not a schedule distribution
print(validator.is_valid(ast))  # False

cases = json.loads(Path("conformance/operant/errors.json").read_text(encoding="utf-8"))
case = next(c for c in cases if c["id"] == "error_compound_one_component")
print(case["input"], case["error"])  # Conc(FR5) {'type': 'ParseError', 'code': 'INSUFFICIENT_COMPONENTS'}
try:
    parse(case["input"])
except ParseError as error:
    print(error)  # line 1, col 1: Conc requires at least 2 components
```

## Checking a parser

`conformance/` holds the test cases as JSON files; some of them expect an error. Each case pairs an input with the expected parsed form or the expected error, so a parser in any language can be checked against the same inputs. The format and the directory layout are described in [conformance/README.md](../../conformance/README.md).

The Python parser's test suite reads the cases from a `contingency-dsl` clone next to it:

```bash
git clone https://github.com/OperantKit/contingency-dsl
git clone https://github.com/OperantKit/contingency-dsl-py
cd contingency-dsl-py
pip install -e '.[test]'
pytest tests/test_conformance.py
```

The Python and Rust parsers both read the cases in `conformance/`, and count as the same language by passing them. The Rust parser does not read the `equivalence/` cases and the `resolved` trees yet; its README says how it reads the rest.

`conformance/foundations/` has no cases: existing lexical tests use operant schedule keywords and are filed under `conformance/operant/` instead ([why](../../conformance/foundations/README.md)).

## Rebuilding the grammars for editors

`dist/` (the generated Langium and Tree-sitter grammars) is not tracked. Regenerate it from `schema/**/grammar.ebnf`:

```bash
./scripts/gen-langium.sh      # dist/langium/contingency-dsl.langium
./scripts/gen-treesitter.sh   # dist/tree-sitter/grammar.js
```

`scripts/grammar_diff.py` builds a second parser from the EBNF (Lark, Earley) and lists the inputs on which it and the reference parser disagree. It needs `lark` and `contingency-dsl-py`: `python -m venv .venv && .venv/bin/python -m pip install lark operantkit-contingency-dsl-py`, then `.venv/bin/python scripts/grammar_diff.py`.
