# plr-wam-samples

**plrDart の推論エンジン（`plr_wam`）の例題**です。オントロジー（クラスと属性の定義）と、
それを使う知識グラフ・ホーン節プログラムが入っています。

`wam_test` の GUI はここから最新のものを読みます（読めなければ同梱のものを使います）。

## フォルダと EXE の版

配布する Windows の EXE（`wam_test_gui.exe`）は、版ごとに読むフォルダが違います。古い EXE が
動かなくならないよう、例題を同期するのは、その版のフォルダだけです。

| フォルダ | 読む EXE（作ったコミット） |
|---|---|
| `sample/`（main の直下） | 2026-10-02 版（plrDart のタグ `harness-legacy-2026-10-02`） |
| `2026-10-21/sample/` | 2026-10-21 版（plrDart の master `4e925d76`） |
| `2026-11-08/sample/` | 2026-11-08 版（新しい核。plrDart の `wam/records-with-segments` `f4d7c9862` の例題。EXE は plrDart の `wam/exe-2026-11-08` `15765af1f` で作った） |
| `2026-11-25/sample/` | 2026-11-25 版（新しい核が既定。避難所の例題を含む。EXE は plrDart の `wam/exe-2026-11-25` `0f5c9fa68` で作った） |
| `2026-12-06/sample/` | 2026-12-06 版（出張の例題。EXE は plrDart の `kgwf2b/exe-2026-12-06` `9dd795d8d` で作った） |
| `2026-12-05/sample/` | 2026-12-05 版（出張の例題に、親を付けずに作れないときの手がかり・一覧の業務フローの名前・行をいくつも足す `add_new_nodes` を入れた版。2026-12-06 版の後に作った。EXE は plrDart の `kgwf2b/exe-2026-12-05` `37b5a8f65` で作った） |

```
sample/quote_graph_*      見積書（空から作る）
sample/quote_shared_*     見積書（共有データ版）
sample/quote_pattern_*    見積書（パターンで集計）
sample/ontology.jsonld    調達申請ワークフロー
sample/golden_*           調達申請（golden シナリオ）
sample/shipment_*         分納・返品を繰り返す出荷
sample/master*            購買検討（マスターDB）
sample/pricing_*          価格決定（CLI の例題）
```

**中身はすべて架空です。** えんぴつ・消しゴム・ノート・印刷用紙といった品目と、
「購買担当」「承認者」のような役割名だけで、実在の個人・組織のデータは含みません。

正典は private リポジトリ `assemblogue/plrDart` の
`plr_console/tool/wam_test/sample/` で、ここはその公開の写しです。

## prompts/

AI 用のプロンプトです。

```
prompts/GDdef.md     グラフ文書の定義（ノードと関係の種類）
prompts/GDconv.md    文章をグラフ文書に変換する手順
prompts/GDgen.md     目的（問い・課題・相談など）に沿ってグラフ文書を作る手順
prompts/GDmod.txt    グラフ文書に新しいノードとリンクを足して問いに答える指示
prompts/TEXTgen.txt  グラフ文書と検索結果をもとに問いに文章で答える指示
```
