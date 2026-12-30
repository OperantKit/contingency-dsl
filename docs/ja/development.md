# 検査と開発

:gb: [English](../en/development.md)

パーサや構文解析の結果をこのリポジトリに照らして確かめる方法と、生成する文法の作り直し方です。

## 構文解析の結果を確かめる

```bash
git clone https://github.com/OperantKit/contingency-dsl
cd contingency-dsl
pip install operantkit-contingency-dsl-py jsonschema
```

clone したリポジトリの最上位で実行します。構文解析の結果を JSON Schema で検査し、テストケースを 1 件再生します。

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

ast["schedule"]["components"][0]["dist"] = "X"  # スケジュールの分布として不正な値
print(validator.is_valid(ast))  # False

cases = json.loads(Path("conformance/operant/errors.json").read_text(encoding="utf-8"))
case = next(c for c in cases if c["id"] == "error_compound_one_component")
print(case["input"], case["error"])  # Conc(FR5) {'type': 'ParseError', 'code': 'INSUFFICIENT_COMPONENTS'}
try:
    parse(case["input"])
except ParseError as error:
    print(error)  # line 1, col 1: Conc requires at least 2 components
```

## パーサを確かめる

`conformance/` には JSON ファイルにテストケースがあり、その一部はエラーを期待するケースです。各ケースは入力と、期待される構文解析の結果またはエラーの組なので、どの言語のパーサも同じ入力で確かめられます。形式とディレクトリ構成は [conformance/README.md](../../conformance/README.md) に書かれています。

Python パーサのテストは、隣に置いた `contingency-dsl` の clone からケースを読みます。

```bash
git clone https://github.com/OperantKit/contingency-dsl
git clone https://github.com/OperantKit/contingency-dsl-py
cd contingency-dsl-py
pip install -e '.[test]'
pytest tests/test_conformance.py
```

Python と Rust のパーサは、どちらも `conformance/` のケースを読み、それに合格することで同じ言語とみなします。Rust のパーサは、`equivalence/` のケースと `resolved` の木をまだ読んでいません。ほかのケースの読み方はその README に書かれています。

`conformance/foundations/` にはケースがありません。既存の字句のテストはオペラントのスケジュールのキーワードを含むため、`conformance/operant/` に置かれています ([理由](../../conformance/foundations/README.md))。

## エディタ用の文法を作り直す

`dist/` (生成した Langium と Tree-sitter の文法) は git で管理していません。`schema/**/grammar.ebnf` から作り直します。

```bash
./scripts/gen-langium.sh      # dist/langium/contingency-dsl.langium
./scripts/gen-treesitter.sh   # dist/tree-sitter/grammar.js
```

`scripts/grammar_diff.py` は EBNF から 2 つ目のパーサ (Lark、Earley) を作り、参照パーサと受理が食い違う入力を並べます。`lark` と `contingency-dsl-py` が要ります: `python -m venv .venv && .venv/bin/python -m pip install lark operantkit-contingency-dsl-py` のあと `.venv/bin/python scripts/grammar_diff.py`。
