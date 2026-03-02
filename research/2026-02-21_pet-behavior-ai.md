# ペットの行動・感情認識 × AI Domain Research

> 調査日: 2026-02-21
> 調査者: Naoki + Claude
> ステータス: Draft

## Executive Summary

ペットの行動・感情認識AIは、コンピュータビジョン・ウェアラブルセンサー・音声分析の3モダリティで急速に進展している。姿勢推定（DeepLabCut/SLEAP）や基本的な活動分類は技術的に成熟しているが、感情認識・疾患早期発見・マルチモーダル融合はいずれも未解決。市場側では、GPSトラッカー（Tractive: ARR 1億EUR超 [30]）と基本活動量計が主流で、臨床グレードの健康モニタリング（PetPace）やAI疼痛評価（Sylvester.ai）は黎明期。予防医療・長寿科学が新カテゴリとして台頭中（Loyal $250M+ [37]、Snout $110M [38]）。最大の起業機会は「行動データ→疾患早期検出→獣医連携」のバリューチェーン統合にある。マネタイズは保険会社へのデータ販売よりも、飼い主への直接課金（B2C）が最有力。ペットテック投資は2025年に$346M（前年比+103%）と急拡大中 [18]。

---

## 0. Field Literacy（分野の常識）

### 0.1 主要文献・学会

**トップ会議**
| 会議 | 特徴 |
|------|------|
| ACI (Animal-Computer Interaction) | 動物×HCIの専門会議。ACM主催、年次開催 |
| CV4Animals Workshop @ CVPR | CVPRの動物行動トラッキング専門ワークショップ。2021年〜毎年開催 |
| DCASE (Detection and Classification of Acoustic Scenes and Events) | 生体音響含む音イベント検出。BioDCASEサテライトイベントあり |
| IBAC (International Bioacoustics Congress) | 隔年の生体音響学会議 |

**主要ジャーナル**
| ジャーナル | 分野 |
|-----------|------|
| Nature Methods | DeepLabCut, SLEAPなど基盤ツールの発表先 |
| Nature Neuroscience | DeepLabCut原著論文の掲載先 |
| Applied Animal Behaviour Science | 応用動物行動学のフラッグシップ（1974年〜、ISAE公式） |
| Scientific Reports | 犬の感情認識、DogFACS、顔ランドマーク検出の論文多数 |
| Sensors / Animals (MDPI) | ウェアラブルセンサー研究、動物福祉研究のオープンアクセス |
| Frontiers in Veterinary Science | 動物の疼痛認識技術レビューなど |
| Computers and Electronics in Agriculture | マルチアニマルトラッキング、家畜モニタリング |

**Landmark Papers**

1. **DeepLabCut** -- Mathis et al., Nature Neuroscience (2018)
   - マーカーレス姿勢推定の基盤。50-200フレームのラベルで転移学習。計算動物行動学で最も引用される論文の一つ
2. **SLEAP** -- Pereira et al., Nature Methods (2022)
   - マルチアニマル姿勢追跡。DeepLabCutと同等精度（mAP 0.927 vs 0.928）で推論速度5倍（2,194 vs 458 FPS）
3. **"Toward a Science of Computational Ethology"** -- Anderson & Perona, Neuron (2014)
   - 計算動物行動学の分野を定義したビジョン論文
4. **Animal Kingdom** -- CVPR 2022
   - 850種・140行動クラス・50時間の動画による大規模動物行動認識ベンチマーク
5. **AP-10K** -- NeurIPS 2021
   - 54種・10,015画像の動物姿勢推定ベンチマーク
6. **PetFace** -- ECCV 2024 (Oral)
   - 13種・257,484個体・1,012,934画像の動物個体識別データセット

### 0.2 解けている問題 / 未解決問題

**Solved（概ね解決済み）**
- 管理環境下での単一動物姿勢推定（mAP 0.927-0.928、ラベル50-200枚で達成）[1][2]
- ウェアラブル加速度計による粗い活動分類（歩行/走行/臥位/座位: 精度70-98%、手法・センサー位置・クラス数に大きく依存）[15]
- 画像からの犬種分類（Stanford Dogsなどで解決済みベンチマーク）
- 個体識別/再同定（PetFaceで13種・25万個体）[8]
- 基本的な鳴き声の種類分類（吠え/鳴き/ゴロゴロ/唸り: BEiTで96.95%）[29]
- 猫の顔面疼痛スケール自動化（Feline Grimace Scale: 精度95.5%、感度90.7%、特異度86.6%、AUC 0.94。VetPainアプリとして実用化済み）[5][21]

**Open（未解決）**
- 自然環境（家庭内）での細粒度行動・感情認識（遮蔽、照明変化、雑然とした背景）
- ペットの感情に関する標準化された分類体系と大規模データセット（人間のAffectNetに相当するものが存在しない）
- 動物の鳴き声の「意味」の解読（bark decodingは初期段階）
- マルチモーダル融合（映像 + 音声 + ウェアラブル + 生体信号）
- 品種・個体・環境を跨いだ汎化
- エッジデバイスへのリアルタイムデプロイ
- 行動変化のAI検出から疾患診断への臨床的接続の検証

**議論が分かれる境界領域**
- 犬の感情認識精度: 60-89%で研究間のばらつき大 [4]。「そもそも犬が体験する感情とは何か」という科学的不確実性が残る
- 猫の鳴き声分類: BEiT（ViT系モデル）で96.95%を達成した報告があるが、これは音の種類分類（meow/purr/hiss等）であり感情分類ではない。実環境での汎化も未検証 [29]
- 人間の音声モデルからの転移学習の有効性: arXiv 2024で示唆されているが議論中

### 0.3 標準手法・ベンチマーク・評価指標

**デファクト手法**
| タスク | 手法 | 備考 |
|--------|------|------|
| 姿勢推定 | DeepLabCut, SLEAP | 研究用途のデファクト。少数ラベルで適応可能 |
| 行動分類（映像） | CNN, ViT, 時系列モデル | Animal Kingdomベンチマーク上で評価 |
| 行動分類（センサー） | 1D-CNN, Random Forest, LSTM | 加速度・ジャイロデータに適用 |
| 顔面表情分析 | DogFACS + CNN/ViT | Action Unit単位でのコーディング |
| 音声分類 | STFT/MFCC + CNN, ViTベース | スペクトログラム→画像分類として扱う手法が主流 |
| 疼痛評価 | Feline Grimace Scale + DL | 猫のみ自動化済み。犬は発展途上 |

**標準ベンチマーク**
| データセット | 内容 | 規模 |
|-------------|------|------|
| AP-10K | 動物姿勢推定（54種） | 10,015画像 |
| Animal Kingdom | 動物行動認識（850種・140クラス） | 50時間動画 |
| PetFace | 動物個体識別（13種） | 1,012,934画像 |
| StanfordExtra | 犬の姿勢推定（20キーポイント+セグメンテーション） | 12,538画像 |
| DogFLW | 犬の顔ランドマーク（46点） | 3,732画像 |
| BEANS | 動物音ベンチマーク（12データセット） | 鳥/哺乳類/両生類/昆虫 |
| CatMeows | 猫の鳴き声（ヨーロピアンショートヘア/メインクーン） | Zenodoで公開 |

**評価指標**
- 姿勢推定: mAP (mean Average Precision), PCK (Percentage of Correct Keypoints)
- 行動分類: Accuracy, F1-score, Confusion Matrix
- 個体識別: mAP, Rank-1 Accuracy
- 疼痛評価: Sensitivity, Specificity, AUC
- 活動分類（センサー）: Accuracy, F1-score（クラス不均衡への対処が重要）

### 0.4 用語・概念マップ

**コア概念**
- **Computational Ethology（計算動物行動学）**: 機械学習を用いて動物の行動を定量的に記述・分類する分野。Anderson & Perona (2014) が命名
- **DogFACS (Dog Facial Action Coding System)**: 犬の表情をAction Unit単位で記述するシステム。人間のFACS（Ekman）を犬に適用したもの
- **Feline Grimace Scale (FGS)**: 猫の顔面表情から疼痛を0-10で評価するスケール。獣医臨床で使用
- **Markerless Pose Estimation**: マーカーを使わずに映像から関節位置を推定する技術

**隣接分野との用語対応**
| この分野 | 隣接分野 | 意味 |
|---------|---------|------|
| Animal Activity Recognition | Human Activity Recognition (HAR) | 同じ手法論だが対象が異なる |
| Computational Ethology | Computer Vision / Neuroscience | CV側は「animal pose estimation」、神経科学側は「behavioral phenotyping」と呼ぶ |
| Affective Computing (animals) | Affective Computing (humans) | 感情の ground truth の取り方が根本的に異なる（動物は自己報告不可） |
| Precision Livestock Farming | Precision Pet Care | 家畜向けの精密農業技術をコンパニオンアニマルに転用 |

**階層構造**
```
Animal Behavior AI
├── Sensing（何を取るか）
│   ├── Vision（映像）: 姿勢推定, 行動認識, 表情分析
│   ├── Audio（音声）: 鳴き声分類, コンテキスト推定
│   ├── Wearable（装着型）: 加速度, ジャイロ, HR/HRV, 体温
│   └── Ambient（環境型）: レーダー, 圧力マット, 環境センサー
├── Understanding（何が分かるか）
│   ├── Activity（何をしているか）: 歩行, 走行, 睡眠, 食事...
│   ├── Affect（どう感じているか）: 感情, 疼痛, ストレス
│   └── Health（健康状態は）: 疾患兆候, バイタルサイン異常
└── Application（何に使うか）
    ├── Pet Owner（飼い主向け）: 見守り, エンタメ
    ├── Veterinary（獣医向け）: 診断支援, 遠隔モニタリング
    └── Insurance（保険向け）: リスク評価, 早期介入
```

### 0.5 Key People & Groups

**Computational Ethology / Pose Estimation**
| 人物 | 所属 | 貢献 |
|------|------|------|
| Mackenzie W. Mathis | EPFL (Bertarelli Foundation Chair) | DeepLabCut創始者。DLC2action, AmadeusGPT等も開発 |
| Alexander Mathis | EPFL | DeepLabCut共同開発者 |
| Talmo Pereira | Salk Institute (元Princeton) | SLEAP創始者 |
| Pietro Perona | Caltech | 計算動物行動学のビジョン論文共著者 |

**Animal-Computer Interaction**
| 人物 | 所属 | 貢献 |
|------|------|------|
| Clara Mancini | The Open University, UK | ACI分野の創設者。"ACI: a manifesto"著者 |
| Ilyena Hirskyj-Douglas | University of Glasgow | Glasgow ACI Lab主宰 |
| David Roberts & Alper Bozkurt | NC State (CIIGAR Lab) | 探索救助犬向けスマートハーネス開発 |

**Dog Cognition（犬認知科学）**
| 人物/グループ | 所属 | 貢献 |
|--------------|------|------|
| Csaba Molnár ら | Eötvös Loránd University, Budapest | 犬の吠え声のML分類の先駆者（2008）。ハンガリーは犬認知研究のハブ |
| Annika Bremhorst ら | -- | DogFACS × ViTによる犬感情認識（Scientific Reports 2022） |

**Veterinary AI / Pain Assessment**
| 人物/グループ | 所属 | 貢献 |
|--------------|------|------|
| São Paulo State University (UNESP) チーム | Brazil | VetPainアプリ開発。Feline Grimace Scale自動化 |
| Earth Species Project | 非営利 | BEANSベンチマーク。動物コミュニケーション理解のML |

---

## 1. Problem Structure（問題の構造）

ペットの行動・感情認識AIで起業するために解くべき問題を4軸に分解する。

### P01: Sensing Gap（何が取れるか vs 何が本当に必要か）

- **本質**: 現在の消費者向けデバイス（GPSトラッカー、加速度計）は粗い活動量しか取れない。臨床的に有用な生体信号（HRV、呼吸数、体温）を非侵襲・常時・低コストで取得する技術が不足
- **なぜ未解決か**: (1) ペットの被毛がセンサー接触を妨げる (2) 小型化・省電力・防水の三立が困難 (3) 犬猫の体格差が大きく（チワワ〜グレートデーン）一つのフォームファクタで対応しにくい
- **対応するRQ**: Q1（現時点の技術でどういうデータが取れるのか）

### P02: Interpretation Gap（データから臨床的に意味のある洞察への変換）

- **本質**: 行動データを「この犬は関節炎の初期兆候がある」レベルの洞察に変換するアルゴリズムと臨床エビデンスが不足。行動変化と疾患の因果関係を示す大規模縦断研究がほとんどない
- **なぜ未解決か**: (1) ペットの感情のground truthが取れない（自己報告不可） (2) 疾患と行動の関係は品種・個体・年齢で大きく異なる (3) 獣医学データとAI研究のサイロ化
- **対応するRQ**: Q2（どういった行動・生体指標がどういう疾患と関連しているのか）

### P03: Clinical Validation Gap（研究精度 vs 実用信頼性）

- **本質**: 学術論文で報告される精度（犬感情認識60-89% [4]、猫活動分類95% [15]等）は管理環境下の数値。実環境（多頭飼い、照明変化、ペットの非協力）での検証が圧倒的に不足
- **なぜ未解決か**: (1) 実環境データの収集コストが高い (2) 獣医による確定診断とのペアリングが必要 (3) 規制枠組み（ペット向けAI診断の承認パス）が未整備
- **対応するRQ**: Q2, Q3 に横断

### P04: Value Chain Integration（データ→判断→行動の断絶）

- **本質**: デバイス企業はデータ収集まで、獣医は診察室での診断、保険会社はクレーム処理、とバリューチェーンが分断。データを取っても「だから何をすべきか」まで繋がらない
- **なぜ未解決か**: (1) 各プレイヤーのインセンティブ不整合 (2) 獣医の診療フローにAIを統合するUX/ワークフロー設計の困難さ (3) ペット保険の普及率が低い（米国約3.9%、日本約14% [27][28]）
- **対応するRQ**: Q3（どういうデバイス・製品が存在するのか）

---

## 2. Technical Landscape（技術・手法の比較）

### 2.1 アプローチ比較表

**センシング手法の比較**

| 手法 | 取得可能データ | 精度 | コスト | 成熟度 | 限界 |
|------|-------------|------|-------|--------|------|
| **加速度計+ジャイロ（首輪型）** | 活動量、姿勢、歩容 | 活動分類70-98% [15] | $30-100/デバイス | 商用化済 | 粗い活動のみ。精度はセンサー位置・クラス数・手法に大きく依存。感情・疾患への変換に限界 |
| **光電脈波(PPG)/BCG** | 心拍数、HRV | HR誤差±3BPM程度 | $50-200/デバイス | PoC〜初期商用 | 被毛による信号劣化。動き中のノイズ |
| **カメラ+CV** | 姿勢、表情、行動 | 姿勢推定mAP 0.927-0.928 [1][2] | $50-200/カメラ | 研究成熟/商用初期 | 遮蔽、照明、設置位置依存。プライバシー懸念 |
| **音声分析** | 鳴き声の種類・コンテキスト | 吠え声分類80-97% | $0（マイク既存） | 研究段階 | 環境雑音に弱い。多頭飼いで識別困難 |
| **赤外線サーモグラフィ** | 体表温度 | ±0.5°F | $200-1000 | 研究段階 | コスト高。常時モニタリング不向き |
| **UWBレーダー** | 呼吸数、心拍数（非接触） | 呼吸数±1-2bpm | $100-300 | PoC | 距離制限。複数動物の分離が困難 |
| **圧力マット/スマート寝床** | 体重変化、睡眠パターン | 体重±数% | $50-200 | PoC〜初期商用 | 設置場所限定。猫は使わない可能性 |

**AI手法の比較**

| 手法 | 対象タスク | 精度水準 | 限界 |
|------|-----------|---------|------|
| CNN (ResNet, EfficientNet) | 画像分類、行動認識 | 中〜高 | 時系列情報の欠落 |
| Vision Transformer (ViT) | 表情認識、音声スペクトログラム分類 | 高（猫音声種類分類でBEiT 96.95% [29]） | データ量への依存大 |
| 1D-CNN / LSTM | ウェアラブルセンサー時系列 | 高（活動分類95%） | リアルタイム処理の計算コスト |
| 自己教師あり学習 + fine-tune | 少数ラベルでの適応 | 中 | 事前学習データへの依存 |
| LLM/VLM (GPT-4o, Gemini) | ゼロショット感情認識 | 低〜中（探索段階） | コスト高、レイテンシ、hallucination |

### 2.2 トレンド

**過去3-5年の変遷**
1. **2020-2022**: DeepLabCut/SLEAPの普及で姿勢推定が民主化。研究者は数百フレームのラベルで独自モデル構築可能に
2. **2022-2024**: ViT/Transformerの動物行動分析への適用開始。犬の表情認識、猫の鳴き声分類でCNN超え
3. **2024-2025**: LLM/VLMの動物行動分析への適用（GPT-4oによるゼロショット犬感情認識）。人間音声モデルからの転移学習の有効性が示唆
4. **2025-2026**: マルチモーダル融合（映像+音声+センサー）への注目。ペットテック投資の急拡大（2025年$346M、前年比+103%）[18]

**今後2-3年の予測**
- 基盤モデル（foundation model）の動物行動分野への本格適用
- エッジAI（首輪/カメラ上でのリアルタイム推論）の実用化
- 行動データと獣医EMR（電子カルテ）の統合
- ペット保険×AI予測モデルの普及

### 2.3 データ・センサーの現状

**取得が容易なデータ**
- 3軸加速度・ジャイロ（首輪型デバイスで常時取得可能。FitBark, Fi等で実績あり）
- GPS位置情報（屋外。消費者向けに普及済み）
- 映像（据え置きカメラ。Furbo, Petcubeで普及済み）
- 体重（スマート給餌器やスマート寝床で取得可能）

**取得が難しいデータ**
- HRV（被毛越しのPPG信号品質。PetPace, INUPATHYが先行するが課題多い）
- 連続体温（表面温度と深部体温の乖離。±0.5°F程度の精度）
- 血圧（非侵襲連続測定は未実現）
- 飲水量・排泄パターン（IoTリッター/給水器で一部取得可能だが精度課題）
- 呼吸数（非接触：UWBレーダーでPoC段階。接触型：胸部バンド。いずれも常用は困難）

**データの現実的制約**
- 品種間の体格差（チワワ2kg〜グレートデーン70kg）により、センサー設計の標準化が困難
- 猫は首輪を嫌がる個体が多く、ウェアラブルの装着率が犬より低い
- 感情のground truth取得が本質的に困難（自己報告不可、専門家間の一致率も高くない）
- 疾患と行動変化の紐付けには獣医の確定診断が必要で、データ収集コストが高い

---

## 3. Player Map（プレイヤーの動向）

### 3.1 スタートアップ・製品

**ウェアラブルデバイス**

| 企業 | 製品 | センサー | 主要機能 | 資金調達 | ターゲット |
|------|------|---------|---------|---------|-----------|
| **Tractive** (Austria) | GPSトラッカー | GPS, 加速度計 | 位置追跡, 活動量 | ARR 1億EUR超, 130万サブスクライバー [30] | 飼い主 |
| **Fi** (US) | Series 3 | GPS, 加速度計, BLE | 位置追跡, 活動量, 睡眠 | $40M [31] | 飼い主 |
| **PetPace** (Israel/US) | V3.0 スマートカラー | 加速度計, PPG, 温度, 音 | HR/HRV, 呼吸数, 体温, AI疼痛スコア, テレヘルス連携 | $12.2M [32] | 飼い主+獣医 |
| **Invoxia** (France) | Minitailz | GPS, PPG, 加速度計, 温度 | HR/HRV, 呼吸数, **世界初の犬AFib検出** | 不明 | 飼い主 |
| **Maven Pet** (Portugal) | Smart Collar | HR, 加速度計, 温度 | 健康モニタリング | $4.42M | 飼い主 |
| **FitBark** (US) | FitBark 2 | 加速度計 | 活動量, 睡眠, カロリー | $250K | 飼い主 |
| **INUPATHY** (Japan) | ハーネス型 | PPG (HRV) | 感情の可視化（5色LED） | 不明 | 飼い主 |
| **Petpuls Lab** (Korea) | スマートカラー | マイク | 吠え声感情分析（5感情、SNU検証で~90%） [33] | 不明 | 飼い主 |

**カメラ・映像ベース**

| 企業 | 製品 | 主要機能 | 資金調達 | ターゲット |
|------|------|---------|---------|-----------|
| **Furbo** (Tomofun, Taiwan) | ドッグカメラ | AI Nanny（行動異常検出）、おやつ発射 | 不明 | 飼い主 |
| **Petcube** (Ukraine/US) | Bites/Play | カメラ+獣医チャット統合 | ~$14M | 飼い主 |
| **Sylvester.ai** (Canada) | 疼痛評価AI | Feline Grimace Scale自動化、精度86-89%（企業発表値） [34] | 不明 | 獣医 |
| **TTcare / AI for Pet** (Korea) | AI診断 | 眼/皮膚/歯/歩容の画像診断、精度95%（企業発表値） | 政府認証取得 | 獣医 |

**音声ベース**

| 企業 | 製品 | データ規模 | ターゲット |
|------|------|----------|-----------|
| **MeowTalk** | 猫鳴き声翻訳アプリ | 1,700-2,000万DL、2.5-2.8億鳴き声の学習データ（企業発表値、時期により変動） [35] | 飼い主（エンタメ） |
| **Petpuls Lab** | 犬吠え声感情分析 | ソウル大学検証済み | 飼い主 |

**猫特化**

| 企業 | 製品 | 主要機能 | 資金調達 | ターゲット |
|------|------|---------|---------|-----------|
| **RABO / Catlog** (Japan) | 首輪型+IoTトイレ | 世界最大の猫行動データセット（46K頭・100億データポイント、企業発表値）。2025年にストレススコア機能追加 | ~$20M（企業発表値） | 飼い主 |

**獣医向けプロフェッショナル**

| 企業 | 製品 | 主要機能 |
|------|------|---------|
| **Vetrax** (Hill's Pet Nutrition) | 処方箋ウェアラブル | 掻き/震え検出99%超。獣医処方専用 |
| **WaldoPet** | WalDarレーダー | 非接触バイタルモニタリング |
| **IDEXX** | DecisionIQ | AI臨床意思決定支援（検査データ統合） |
| **Zoetis** | Vetscan OptiCell / Imagyst AI | AI血液分析、病変検出 |

### 3.2 大企業の動き

| 企業 | 戦略 | 規模感 |
|------|------|--------|
| **Mars Petcare** | Kinship部門で3年間$1BをAI/テックに投資。$100Mファンド、200人体制。2025年にWhistleをTractiveに売却 | ペットケア最大手。Royal Canin, Banfield動物病院も傘下 |
| **Zoetis** | AI診断ツール群（Vetscan OptiCell, Imagyst AI Masses）を2024-2025に連続発売 | 動物ヘルスケア最大手。売上$9B超 |
| **IDEXX** | DecisionIQでAI臨床意思決定支援に参入 | 動物診断のグローバルリーダー |
| **Hill's Pet Nutrition** (Colgate子会社) | Vetraxで処方箋ウェアラブル市場を開拓 | ペットフード大手 |
| **Anicom Holdings** (Japan) | 予測分析をペット保険に統合 | 日本のペット保険最大手 |

**予防医療・長寿科学**

| 企業 | 製品/サービス | 主要機能 | 資金調達 | ターゲット |
|------|-------------|---------|---------|-----------|
| **Loyal** (US) | LOY-002（犬の長寿薬） | 加齢に伴う代謝機能低下を標的とした臨床段階の薬剤。FDA XCA承認パスウェイ。STAYスタディ: 1,300頭・70+獣医クリニックで全例登録済み [37] | $100M Series C（2026年2月）、累計$250M超。a16z Bio, The Longevity Fund | 獣医→飼い主 |
| **Snout** (US) | ペット予防医療ウェルネスプラン | 獣医クリニックと提携し、飼い主に予防医療のサブスクリプション（月額平均$65）を提供。与信審査不要・犬種/年齢差別なし・利子なし月払い [38] | $110M（$100Mデットファイナンス + $10M Series A）。Clear Haven Capital Management、Footwork | 獣医クリニック→飼い主 |

**AI Doctor（人間向け → ペット向けの波及可能性）**

| 企業 | 製品 | コンセプト |
|------|------|----------|
| **Superpower** (US) | AI Doctor | 検査結果・問診・生活データを継続的に蓄積し、パーソナライズされた健康分析を提供。$30M調達 [39]。ペット向けにも同様のコンセプトが成立する可能性 |

**注目M&A・大型調達**
- Tractive が Whistle を Mars Petcare から買収（2025年7月）: GPSトラッカー市場の統合
- Ollie が DIG Labs を買収（2024年10月）: AIペット健康診断の統合
- Loyal が $100M Series C調達（2026年2月）: 犬の長寿薬。累計$250M超 [37]
- Snout が $110M調達（2026年1月）: ペット予防医療ウェルネスプラン [38]

### 3.3 VC・投資トレンド

- **2025年のペットテック投資**: $346M / 37ラウンド（前年比+103%）[18]
- **注目VC/投資家**: Mars Petcareの Kinship ($100Mファンド)、a16z Bio (Loyal)
- **投資テーマのシフト**: 2020-2023はGPS/活動量計中心 → 2024-2026は健康モニタリング・AI診断・長寿科学・予防医療にシフト。Loyal（$250M+）とSnout（$110M）が予防医療/長寿領域の大型調達を牽引 [37][38]
- **ペット音声翻訳市場**: 2024年で$382.6M（Growth Market Reports推計。エンタメ中心だが成長中）[36]
- **日本**: RABOが国内ペットテック最大の調達（~$20M）。Anicomは保険×テックの統合を推進

---

## 4. Gap Analysis（ギャップ分析）

### 4.1 技術ギャップ

1. **マルチモーダル融合の欠如**: 映像・音声・ウェアラブル・環境センサーを統合した行動理解システムが存在しない。各モダリティは単独で研究されている
2. **行動変化→疾患予測のアルゴリズム**: 活動量低下が検出されても「関節炎の可能性があります」まで変換するモデルが、臨床検証を経ていない
3. **猫向けウェアラブルのフォームファクタ**: 犬向けは首輪型で成立するが、猫は首輪を嫌がる個体が多い。Catlogは軽量設計（9g）で先行するが、バイタルセンサー統合には至っていない
4. **エッジAI**: 首輪上やカメラ上でリアルタイム推論を行うための、低電力・高精度モデルが不足

### 4.2 市場ギャップ

1. **猫市場の過小サービス**: 犬向け製品が圧倒的に多い。猫飼育世帯は犬に次ぐ規模（米国: 猫4,900万世帯 vs 犬6,800万世帯、APPA 2024-2025 National Pet Owners Survey [26]）なのに、猫特化製品はCatlog（日本）くらい
2. **"So What" ギャップ**: 多くのデバイスが「今日の活動量は○歩」で終わっている。飼い主が本当に知りたいのは「うちの子は大丈夫か？何をすべきか？」
3. **獣医の診療フロー統合**: デバイスデータが獣医EMRに自動連携する仕組みがほぼ存在しない。飼い主がスクショを見せるレベル
4. **多頭飼い世帯**: 米国で犬/猫を飼う世帯の約35-40%が多頭飼い。デバイスの多頭対応・カメラでの個体識別が課題

### 4.3 ビジネスモデルギャップ

1. **B2Cの直接課金が最有力**: ペットオーナーはペットの健康・寿命延長に対して支出意欲が高く、一定のバジェットを持つ。Snoutの月額平均$65 [38]、Tractiveのサブスク成功（ARR €100M超 [30]）が示すように、飼い主への直接的な価値提供→課金モデルが最もシンプルで有望
2. **保険会社へのデータ販売は短期的に困難**: 保険会社のモチベーションは「クレーム削減（コスト減）」よりも「保険販売拡大（トップライン増）」にある。動物の行動データ購入インセンティブは短期的に低い。ただし保険加入率が4%→拡大中なので、「保険を売りやすくする」方向での価値提供は成立しうる
3. **獣医の追加Revenue支援**: 獣医は追加収益源を求めている。Snoutのように予防医療プランの販売を支援するモデル、あるいは保険の販売代理を容易にするソリューションは獣医にとって魅力的
4. **獣医SaaSの空白**: 獣医向けの臨床意思決定支援ツールは大企業（IDEXX, Zoetis）が参入しているが、ウェアラブル/カメラデータの統合は未着手
5. **AI Doctorのペット版**: Superpower [39] のように検査結果・行動データ・問診を継続的に蓄積し、パーソナライズされた健康分析を提供するコンセプトはペット向けにも成立する。既存のAIペットアプリ（TTcare等）より深い継続的ケアモデルに進化する余地がある

### 4.4 タイミング

**なぜ「今」か**

| ファクター | 状況 |
|-----------|------|
| 技術成熟 | DeepLabCut/SLEAP普及済み、ViT/LLMの動物適用が始まった、エッジAIチップの低価格化 |
| 市場需要 | 米国ペット支出$186.7B (2024) [20]。ペットの擬人化・家族化トレンド加速 |
| 規制環境 | ペット向けAI診断はFDA/USDA規制が明確でなく、参入障壁が低い（逆に信頼性の証明が差別化要因になる） |
| 投資環境 | 2025年にペットテック投資が前年比2倍 [18]。Mars Petcareが$1B投入 [19] |
| 保険普及 | 米国ペット保険加入率3.9%→YoY 20-30%の高成長中 [27]。ミレニアル世代のペット家族化 + 医療費高騰（直近5年で40%上昇）が背景。日本は約14%で先行 [28] |
| 予防医療の勃興 | Loyal（犬の長寿薬、$250M+調達 [37]）とSnout（予防医療プラン、$110M調達 [38]）が大型資金調達。予防医療・寿命延長が新たなカテゴリとして確立しつつある |
| データ蓄積 | Catlogの100億データポイント（企業発表値）、MeowTalkの2.5-2.8億鳴き声 [35] など、初めて大規模データセットが出現 |

---

## 5. Startup Hypotheses（起業仮説）

### H01: 獣医連携型マルチモーダル健康モニタリングプラットフォーム

- **What**: 首輪型ウェアラブル（加速度計+PPG）+ 据え置きカメラ + 環境センサー（スマート給水器等）のデータを統合し、行動変化パターンから疾患リスクを算出。獣医のEMRに自動レポート送信
- **Why now**: (1) マルチモーダル融合を実用化した競合がゼロ (2) PetPaceが臨床グレードの単体デバイスで道を開いたがEMR統合はない (3) 獣医のテレヘルス普及がCOVID以降加速
- **Moat**: 行動×バイタル×環境のマルチモーダルデータが蓄積するほどモデル精度が上がるデータネットワーク効果。獣医EMR統合によるスイッチングコスト
- **Risk**: (1) ハードウェア+ソフトウェアの両方を開発する初期コストの大きさ (2) 獣医の採用が遅い可能性 (3) 臨床検証に時間がかかる
- **Validation**:
  - 最大の不確実性: 獣医がウェアラブルデータを診療フローに統合する意思があるか
  - 検証方法: 10-15人の獣医にモックアップのダッシュボード（行動変化アラート+バイタル推移）を見せ、30分インタビュー。「月額いくらなら導入するか」をWTP調査
  - 期間: 3週間
  - コスト: $500（Figmaプロトタイプ + 獣医へのインセンティブ）
  - 成功基準: 10人中6人以上が「月額$50-100で導入したい」と回答

### H02: ペット保険×行動データの統合型早期介入サービス

- **What**: ~~ペット保険会社と提携し、加入者にウェアラブルデバイスを無料/割引提供。継続的行動データから疾患リスクを予測し、早期受診を促進。保険会社にとってはクレーム額削減のインセンティブ~~ **修正**: 保険会社の主なモチベーションはクレーム削減（コスト減）ではなく、保険販売の拡大（トップライン増）にある。したがって、行動データの売却よりも、**「健康モニタリングと組み合わせて保険を売りやすくする」**方向が有望。具体的には：(A) 飼い主向けの健康モニタリングサービスから保険への導線を作る（B2C→保険アフィリエイト）、(B) 獣医がペット保険を販売しやすくするツールを提供する（B2B→保険販売支援）。Snoutの月額$65ウェルネスプランモデル [38] も参考になる
- **Why now**: (1) 米国ペット保険は加入率3.9%だがYoY 20-30%で急成長中 [27]。ミレニアル世代のペット家族化 + 医療費高騰（直近5年で40%上昇）が背景 (2) 保険加入率が低い＝伸びしろが大きい (3) Snoutの$110M調達 [38] が示すように、予防医療×ファイナンシングの市場が立ち上がっている
- **Moat**: 行動データ×健康リスクの蓄積。保険導線の最適化ノウハウ。獣医ネットワーク
- **Risk**: (1) 保険業界の意思決定が遅い (2) 行動データ→疾患予測の精度がアクチュアリアルに足るレベルに達しない可能性 (3) 保険アフィリエイトの単価が低い可能性 (4) Snoutのように予防医療プラン自体が保険の代替になる可能性
- **Validation**:
  - 最大の不確実性: 飼い主が健康モニタリングサービス経由で保険加入する導線が機能するか。また獣医が保険販売支援ツールを使うか
  - 検証方法: (A) LP+広告で「ペットの健康スコア無料診断→保険比較」の導線CVRを測定 (B) 獣医5-10人に「保険の推薦・販売を支援するツールがあったら使うか」をインタビュー
  - 期間: 3週間
  - コスト: $1,000（LP制作 + 広告 + 獣医インタビュー）
  - 成功基準: (A) LP→保険比較ページCTR 10%超 (B) 獣医の過半数が関心を表明

### ~~H03: 猫特化型AI健康モニタリング（北米版Catlog）~~ **← 無効化**

> **無効化理由**: (1) Catlogは2023年9月に米国展開済み（Amazon.com + 英語版アプリ）、2025年7月にオーストラリアにも進出しており、「北米版Catlog」という前提が成立しない。(2) 差別化要素としたCKD早期検出（飲水量+排泄パターン+活動量）は、Catlogの既存プロダクトスイート（首輪センサー + IoTトイレ Catlog Board + IoT水飲み器 Catlog Water）がすべてのセンシングインフラを備えており、Catlogがソフトウェアアップデートだけで実現可能。データ蓄積量でも先行者優位が圧倒的。新規参入で差別化する余地がない。

- ~~**What**: Catlogの成功モデル（超軽量首輪センサー + IoTトイレ）を北米市場に展開。ただしCatlogにはないAI疾患予測（特にCKD早期検出：飲水量+排泄パターン+活動量の変化を検出）を差別化要素にする~~
- ~~**Why now**: (1) 猫飼育世帯は4,900万と犬（6,800万）に次ぐ規模なのに製品が少ない [26] (2) CKDは猫の死因上位で、行動変化（多飲多尿）が最初の兆候だが飼い主の2/3以上が見逃す [25]~~
- ~~**Moat**: 猫のCKD早期検出に特化した臨床データの蓄積~~
- ~~**Risk**: Catlogが既に米国展開済み。センシングインフラも完備。参入余地なし~~

### H04: 獣医向けAI行動分析SaaS（B2B特化）

- **What**: 飼い主が自宅で撮影した30秒の動画をアップロードするだけで、AIが歩容分析（跛行スコアリング）、疼痛評価（Grimace Scale自動化）、活動量トレンドを獣医ダッシュボードに表示。獣医はリモートで経過観察が可能に
- **Why now**: (1) Sylvester.aiが猫の疼痛でPoC済みだが犬は未対応 (2) テレヘルス需要が継続拡大 (3) DeepLabCut/SLEAPの姿勢推定技術が成熟し、歩容分析への応用が現実的
- **Moat**: 獣医の診療フローに組み込まれたワークフロー統合。臨床アウトカムデータの蓄積
- **Risk**: (1) 獣医のテックリテラシー格差 (2) 動画品質のばらつき（飼い主撮影） (3) 医療機器としての規制リスク
- **Validation**:
  - 最大の不確実性: 飼い主の撮影した動画（非管理環境）からAIが臨床的に有用な歩容/疼痛評価を出せるか
  - 検証方法: DeepLabCutベースの歩容分析プロトタイプを構築。YouTubeから犬の歩行動画50本を収集し、跛行スコアリングの出力を獣医整形外科専門医3人に評価してもらう
  - 期間: 3週間
  - コスト: $2,000（プロトタイプ開発工数 + 獣医へのコンサル費用$500×3）
  - 成功基準: AIスコアリングと獣医評価の相関係数r > 0.7

### 仮説の優先順位

| 仮説 | 技術的実現可能性 | 市場規模 | 参入タイミング | 推奨順位 |
|------|----------------|---------|-------------|---------|
| H04: 獣医向けAI行動分析SaaS | 高（既存技術の組み合わせ） | 中（獣医クリニック数×月額） | 最適（テレヘルス拡大中） | **1位** |
| H01: マルチモーダル健康モニタリング | 低（HW+SW両方の開発） | 大 | やや早い（EMR統合の標準化待ち） | **2位** |
| H02: ペット保険×行動データ | 中（パートナー依存） | 特大（保険市場） | 良好だが長期戦 | **3位** |
| ~~H03: 猫特化型AI健康モニタリング~~ | — | — | — | **無効** |

**推奨**: H04（獣医向けSaaS）から始める。ソフトウェアのみで立ち上がり、少資本で検証可能。獣医ネットワークと臨床データが蓄積された後に、H01（ハードウェア統合）やH02（保険連携）へ展開する道が開ける。H03（猫特化）はCatlogの先行者優位が強く、参入不可と判断。

---

## 6. Next Actions

- [ ] **H04の技術検証**: DeepLabCutで犬の歩容分析プロトタイプを構築（YouTube動画50本で検証、3週間）
- [ ] **獣医インタビュー**: 整形外科・内科の獣医5-10人にコンタクト。現在の診療フローでの課題、AIツールへの受容性を調査
- [ ] **Sylvester.ai深掘り**: 猫疼痛評価のアプローチ・精度・ビジネスモデルを詳細調査。犬への拡張可能性を検討
- [ ] **PetPaceのサービス体験**: 実際にPetPace V3.0を購入し、臨床グレードウェアラブルの現状品質を体験
- [x] **Catlog / RABOの分析**: ~~日本市場での成功要因、技術スタック、データ戦略を深掘り~~ → 調査済み。米国展開済み（2023年9月〜）、CKDセンシングインフラ完備。H03は無効化
- [ ] **ペット保険業界マッピング**: Trupanion, Lemonade Pet, Nationwide, Anicomのイノベーション担当リストアップ
- [ ] **読むべき論文**:
  - Bremhorst et al. (2022) - DogFACS × ViTによる犬感情認識
  - Feline Grimace Scale自動化論文 (Scientific Reports, 2023)
  - "Towards Dog Bark Decoding" (arXiv, 2024) - 人間音声モデルからの転移学習
  - "Beyond Observation" survey (Ecological Informatics, 2024) - 動物行動DLサーベイ

---

## References

### Landmark Papers
- [1] Mathis, A. et al. "DeepLabCut: markerless pose estimation of user-defined body parts with deep learning." Nature Neuroscience 21, 1281-1289 (2018)
- [2] Pereira, T.D. et al. "SLEAP: A deep learning system for multi-animal pose tracking." Nature Methods (2022)
- [3] Anderson, D.J. & Perona, P. "Toward a Science of Computational Ethology." Neuron (2014)
- [4] Bremhorst, A. et al. "Explainable automated recognition of emotional states from canine facial expressions." Scientific Reports 12 (2022)
- [5] Feline Grimace Scale automation. Scientific Reports (2023). 95.5% accuracy

### Datasets & Benchmarks
- [6] AP-10K: Animal Pose estimation benchmark. NeurIPS 2021
- [7] Animal Kingdom: 850 species, 140 action classes. CVPR 2022
- [8] PetFace: 13 species, 257K individuals. ECCV 2024 (Oral)
- [9] DogFLW: Dog Facial Landmarks in the Wild. arXiv:2405.11501 (2024)
- [10] BEANS: Benchmark of Animal Sounds. ICASSP 2023
- [11] CatMeows dataset. Zenodo (2021)

### Surveys
- [12] "Beyond Observation: Deep learning for animal behavior and ecological conservation." Ecological Informatics (2024)
- [13] "Animal Behavior Analysis Methods Using Deep Learning: A Survey." arXiv:2405.14002
- [14] "From facial expressions to algorithms: a narrative review of animal pain recognition technologies." Frontiers in Veterinary Science (2024)
- [15] "Deep learning-based animal activity recognition with wearable sensors." Computers and Electronics in Agriculture (2023)

### Industry / Market
- [16] Tractive acquires Whistle from Mars Petcare (July 2025)
- [17] Loyal raises $100M Series C (Feb 2026). Total $250M+
- [18] Pet tech equity funding 2025: $346M across 37 rounds (Tracxn)
- [19] Mars Petcare Kinship: $1B AI/tech investment over 3 years
- [20] US pet spending $186.7B (2024, APPA)
- [26] APPA 2024-2025 National Pet Owners Survey. Dog-owning households: 68.0M, Cat-owning households: 49.0M, 71% of US households own a pet

### Clinical Evidence
- [21] Feline Grimace Scale: Sensitivity 90.7%, Specificity 86.6%, AUC 0.94
- [22] Sleeping respiratory rate for CHF detection: clinically established guideline (>30-35 breaths/min)
- [23] Activity accelerometry for OA: multiple validated studies, R² = 0.56 vs gold standard
- [24] HRV changes in pre-clinical mitral valve disease: changes before cardiomegaly
- [25] CKD early behavioral signs (polydipsia/polyuria): >2/3 of renal mass lost by time of urine concentration detection

### Insurance / Demographics
- [27] NAPHIA State of the Industry Report 2025 (2024 data). US pet insurance penetration: 3.9% (dogs 5.5%, cats 2.0%). https://naphia.org/industry-data/
- [28] Mordor Intelligence, Asia Pacific Pet Insurance Market (2024). Japan penetration rate: ~14.3%. https://www.mordorintelligence.com/industry-reports/asia-pacific-pet-insurance-market

### Technical Papers (additional)
- [29] "Towards Understanding Cat Vocalizations: A Novel Cat Sound Classification Model Based on Vision Transformers." Applied Acoustics (2024). BEiT model, 96.95% accuracy on sound type classification (meow/purr/hiss等、感情分類ではない)

### Company / Product Sources
- [30] Tractive: ARR >€100M, 1.3M subscribers. GlobalPETS (2025). https://globalpetindustry.com/news/tractive-reveals-expansion-plans-after-surpassing-e100-million-in-revenue/
- [31] Fi: Total funding $40M ($3M Seed + $7M Series A + $30M Series B). Crunchbase / AlleyWatch
- [32] PetPace: Total funding $12.2M. Crunchbase
- [33] Petpuls Lab: Seoul National University validation, ~90% average accuracy for bark emotion recognition. Digital Trends (CES 2021 coverage)
- [34] Sylvester.ai: 86-89% accuracy for Feline Grimace Scale automation (企業発表値、350K+画像). https://www.sylvester.ai/
- [35] MeowTalk: 17-20M downloads, 250-280M cat vocalizations (企業サイト、時期により変動). https://www.meowtalk.app/
- [36] Growth Market Reports, "Pet AI Bark and Meow Translators Market Research Report 2033." Market size: $382.6M (2024)

### Preventive Care / Longevity
- [37] Loyal. LOY-002 (dog longevity drug). $100M Series C (Feb 2026), total $250M+. STAY study: 1,300 dogs, 70+ vet clinics. FDA Expanded Conditional Approval pathway. https://loyal.com/posts/loy-002-tas
- [38] Snout. $110M total capital ($100M debt + $10M Series A, Jan 2026). Preventive pet care wellness plans for vet clinics. Average $65/month. Led by Clear Haven Capital Management & Footwork. https://www.prnewswire.com/news-releases/snout-secures-over-110-million-in-capital-to-make-preventive-pet-care-accessible-for-every-pet-302672412.html
- [39] Superpower. AI Doctor for humans. $30M raised. Continuous health data aggregation + personalized AI analysis. https://superpower.com/ai-doctor
