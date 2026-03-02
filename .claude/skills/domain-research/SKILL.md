# Domain Research Skill

## Purpose
任意のドメインについて「そこで起業するとしたら何が重要か」を研究者レベルの解像度で調査し、構造化されたレポートを生成する。

## Trigger
ユーザーが特定のドメインについて起業調査・市場調査・技術調査を依頼したとき。

## Survey Mode

ユーザーが指定するモードによって、各フェーズの深さを切り替える。**指定がない場合は `full` モード**。

| モード | 指定方法 | Phase 0 | Phase 3 | Phase 3B |
|--------|----------|---------|---------|----------|
| `research` | 「research モードで」 | 深く（全5節） | 軽め（概要のみ） | スキップ |
| `business` | 「business モードで」 | 軽め（0.1〜0.2のみ） | 標準 | **実施する** |
| `full` | 指定なし / 「full モードで」 | 深く（全5節） | 標準 | **実施する** |

## Research Framework（概要）

調査は以下のフェーズで実施する。**各フェーズに着手する前に**、対応する `references/` ファイルを読み、詳細手順を確認すること。

| Phase | 名前 | 目的 | 詳細 |
|-------|------|------|------|
| 0 | Field Literacy | 分野の常識把握（学術・用語・キーパーソン） | `references/phase0-field-literacy.md` |
| 1 | Problem Structuring | 本質的課題を3-5軸に分解 | `references/phase1-problem-structuring.md` |
| 2 | Technical Landscape | 技術アプローチの比較・トレンド | `references/phase2-technical-landscape.md` |
| 3 | Player Map | 事業プレイヤーの動向（存在・資金） | `references/phase3-player-map.md` |
| 3B | Business Deep | 事業構造の深掘り（顧客・経済・競争など） | `references/phase3b-business-deep.md` ※モード依存 |
| 4 | Gap Analysis | 技術・市場・ビジネスモデルのギャップ特定 | `references/phase4-gap-analysis.md` |
| 5 | Hypothesis Formation | 起業仮説3-5個の提示と優先順位付け | `references/phase5-hypothesis.md` |

## その他の参照ファイル
- **出力フォーマット**: `references/output-template.md`（調査結果のmarkdown構造）
- **情報収集・品質基準**: `references/research-method.md`

## セッション管理

### 開始時：既存ファイルの確認
調査を開始する前に、`research/` ディレクトリを確認する。
- 同じトピックのファイルが存在する場合 → そのファイルを読み込み、最後に完了したPhaseを確認してから**続きのPhaseから再開**する
- ファイルが存在しない場合 → Phase 0から開始する

### 中断・再開への備え：フェーズごとに保存
各Phaseの調査が完了したら、**次のPhaseに進む前に**その時点の内容を `research/YYYY-MM-DD_topic-name.md` に書き出す。
「全Phase分のデータを集めてからまとめて書く」は禁止。必ず「1 Phase調査 → 即ファイル書き出し → 次のPhase」の順で進む。
途中でコンテキストが切れても、次のセッションで上記の「開始時確認」によって続きから再開できる。

## Model Selection

| 用途 | モデル |
|------|--------|
| 週次の通常調査 | Sonnet（速い・安い・十分な品質） |
| 重要ドメインの初回調査 / 仮説を深く掘りたい時 | Opus |

Opusを使う場合、Phase 0〜3をSonnetで走らせて途中保存し、Phase 4〜5だけOpusで新しい会話として再開するのが効率的。

## Usage

### ① 情報収集フェーズ（Sonnet 推奨 / Phase 0〜3で止める）
```
今週のテーマは「[ドメイン名]」。[research / business / full] モードで、
Phase 3（または3B）まで調査してストップして。Phase 4以降はやらない。
- Q1: ...
- Q2: ...
```

### ② 分析・仮説フェーズ（Opus 推奨 / Phase 4〜5のみ）
```
research/YYYY-MM-DD_xxx.md の続きを実施して。
Phase 4（Gap Analysis）とPhase 5（Hypothesis Formation）だけやる。
```
→ セッション管理の「開始時確認」により既存ファイルを読み込んで再開する。

### ③ 引用監査のみ
```
research/YYYY-MM-DD_xxx.md の引用監査をして
```
→ `references/research-method.md` の「引用監査」手順を実行。調査はしない。不整合があればファイルを修正して保存する。

スキルは上記フレームワークに沿って調査を実施し、結果を `research/YYYY-MM-DD_topic-name.md` に保存する。
