# contingency-dsl

:gb: [English README](README.md)

**強化スケジュールを 1 行で書く言語です。** 論文の Method 節に書いてきた略記が、そのまま動くプログラムになります。

<p align="center"><img src="docs/assets/anatomy.ja.svg" width="880" alt="Conc(VI 30-s, VI 60-s, COD=2-s) の読み方。2 本のレバーを同時に使う。レバー 1 は平均 30 秒、レバー 2 は平均 60 秒で餌が用意され、次の 1 押しで出る。切り替えて 2 秒は餌が出ない"></p>

- **もう読めます。** `FR 5`、`VI 60-s`、`DRL 10-s`。論文を読む人なら、新しく覚えることはほとんどありません。
- **部品のように組めます。** 並立も連鎖も多元も、式の中に式を入れるだけです。
- **書き忘れに気づけます。** 切替遅延のない並立スケジュールには、走らせる前に警告が出ます。
- **オペラントもレスポンデントも、同じ言葉で。** 音と餌の対提示も 1 行です。
- **論文とつながります。** 式から Method 節を書き、Method 節から式を取り出せます。

[書き方を学ぶ →](docs/ja/syntax-guide.md)

## 1 行ずつ、実験が育つ

```haskell
VI 60-s                                               -- 平均 60 秒で餌が用意される
VI 60-s LH 5-s                                        -- 取れるのは 5 秒以内だけ
Conc(VI 60-s LH 5-s, VR 20, COD=2-s)                  -- レバーをもう 1 本
Chain(FI 10-s, Conc(VI 60-s LH 5-s, VR 20, COD=2-s))  -- その前に 1 段
```

最後の 1 行を手で書けば、タイマーが 4 つにカウンタが 1 つ。どのレバーの餌を取り置くか、切り替えたら何を数え直すかも決めなければなりません。式なら、足したい所に足すだけです。

## 走らせる前に、抜けが見える

「並立 VI 30 秒 VI 60 秒」とだけ書いた Method 節では、追試する人が切替遅延を決められません。式なら、書いていないことをパーサが指摘します。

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

Python 3.11 以上なら、パーサを入れてすぐ試せます。

```bash
pip install operantkit-contingency-dsl-py
```

## 書いた 1 行の行き先

| 式を… | |
|---|---|
| **走らせる** | コマンドで [operantkit-cli →](https://github.com/OperantKit/operantkit-cli)、自分のプログラムで [contingency-py →](https://github.com/OperantKit/contingency-py)・[contingency-rs →](https://github.com/OperantKit/contingency-rs) |
| **論文にする** | 英語か日本語の Method 節へ [contingency-dsl2procedure →](https://github.com/OperantKit/contingency-dsl2procedure) |
| **論文から取り出す** | 公刊された Method 節から [contingency-procedure2dsl →](https://github.com/OperantKit/contingency-procedure2dsl) |
| **図で見る** | 強化子が用意される時刻を時間軸に [schedule-visualizer →](https://github.com/OperantKit/schedule-visualizer) |

## 書ける手続きの例

| 手続き | 式 |
|---|---|
| 20 反応か 60 秒、早い方 | `Alt(FR 20, FI 60-s)` |
| 多元 | `Mult(FR 5, EXT)` |
| 並立連鎖 | `Conc(Chain(VI 60-s, FI 10-s), Chain(VI 60-s, FI 20-s), COD=2-s)` |
| シドマン型回避 | `Sidman(SSI=20-s, RSI=5-s)` |
| 見本合わせ | `MTS(comparisons=3, consequence=CRF, ITI=5-s)` |
| 延滞条件づけ | `Pair.ForwardDelay(tone, food, isi=10-s, cs_duration=10-s)` |

被験体や装置も、注釈として式に添えられます。[注釈 →](docs/ja/annotations.md) 阻止や復元のような、複数の段階からなる手続きは [contingency-respondent-dsl →](https://github.com/OperantKit/contingency-respondent-dsl) が広げます。

- [ほかの式](docs/ja/syntax-examples.md)
- [それぞれの書き方が何のためにあるか](docs/ja/use-cases.md)
- [公刊された手続きを式で書いたもの](docs/ja/paper-examples.md)

## どの言語でも、同じ意味に

このリポジトリは言語の仕様書です。文法、構文解析の結果の JSON Schema、そして式と正解を組にしたテストケースが入っています。どの言語でパーサを書いても、同じ式が同じ意味になることを確かめられます。

- 今あるパーサ: [Python](https://github.com/OperantKit/contingency-dsl-py)、[Rust](https://github.com/OperantKit/contingency-dsl-rs)
- 仕様: [アーキテクチャ](spec/ja/architecture.md)、[設計思想](spec/ja/design-philosophy.md)、[オペラント文法](spec/ja/operant/grammar.md)、[レスポンデント文法](spec/ja/respondent/grammar.md)、[基盤文法](spec/ja/foundations/grammar.md)
- [テストケースの形式](conformance/README.md)、[検査と開発](docs/ja/development.md)、[Tree-sitter と Langium の文法](docs/ja/tooling.md)
- [AI のコーディングエージェント向けの案内](AGENTS.md)

## 引用とライセンス

引用には [CITATION.cff](CITATION.cff) を使ってください。MIT ライセンスです。[LICENSE](LICENSE) を参照してください。
