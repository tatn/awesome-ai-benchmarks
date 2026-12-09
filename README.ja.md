# AIベンチマーク&リーダーボード集

<p align="center">
  <a href="README.md">English</a> |
  <a href="README.ja.md">日本語</a>
</p>


## 総合比較・ランキング

| 名称 | 説明 |
| --- | --- |
| [Artificial Analysis](https://artificialanalysis.ai/) | AIモデルとAPIプロバイダーを品質・価格・出力速度・レイテンシーなどの指標で独自に比較分析するサイト。独自のインテリジェンス指数や幻覚率評価も提供。 |
| [LLM Stats](https://llm-stats.com/) | 289以上のAIモデルを対象に、ベンチマーク性能・価格・処理速度を独立した再現可能な手法で一元比較するプラットフォーム。言語モデルだけでなく画像・動画・音声生成にも対応。 |
| [Scale Labs Leaderboard](https://labs.scale.com/leaderboard) | Scale社が運営するAIモデル評価プラットフォーム。エージェント能力・先端推論・安全性など複数カテゴリの専門的ベンチマーク（SWE-Bench Pro、Humanity's Last Exam等）を集約。 |
| [Vellum LLM Leaderboard](https://www.vellum.ai/llm-leaderboard) | 主要LLMをGPQA Diamond・AIME・SWE-Bench Verified・ARC-AGIなどの公開ベンチマークに加え、処理速度やコスト効率も含めて一覧比較できるリーダーボード。 |
| [Nejumi Leaderboard 4](https://nejumi.ai/) | Weights & Biases運営の日本語LLM評価リーダーボード。日本語の生成精度に加え、実用的なアプリケーション開発能力と安全性を総合的に評価し、国内向けLLM選定を支援。 |

## ユーザー評価型ランキング

| 名称 | 説明 |
| --- | --- |
| [LM Arena](https://lmarena.ai/ja/leaderboard) | ユーザーがAIモデルの出力を匿名で比較投票し、Eloレーティング方式でランキングを形成するコミュニティ主導プラットフォーム。テキスト・画像・動画生成など幅広いカテゴリに対応。 |
| [Design Arena](https://www.designarena.ai/leaderboard) | AIが生成するデザインを対象としたクラウドソーシング型ベンチマーク。同一プロンプトから生成された出力をユーザーがモデル名を伏せた状態で比較し、そのペアワイズ投票をBradley-Terryモデルによるレーティングに集約する。モダリティごとに別ベンチマークとして分けるのではなく、統合リーダーボード内に[コード](https://www.designarena.ai/leaderboard)・[スライド](https://www.designarena.ai/leaderboard?tab=slides)・[画像](https://www.designarena.ai/leaderboard?tab=image)・[動画](https://www.designarena.ai/leaderboard?tab=video)・[音声](https://www.designarena.ai/leaderboard?tab=audio)・[ビルダー](https://www.designarena.ai/leaderboard?tab=builders)の専用表示を設け、Web／アプリ開発、ゲーム開発、画像・動画編集、音声合成などをさらに細分化して評価する。 |

## コーディング・ソフトウェア開発

| 名称 | 説明 |
| --- | --- |
| [DeepSWE](https://deepswe.datacurve.ai/) | 最先端のコーディングエージェントを、独創的で長期的なエンジニアリングタスクで評価する。 |
| [SWE-rebench](https://swe-rebench.com/) | 定期的に新しい課題を更新し、時間ウィンドウ分析でデータ汚染を検出・排除する仕組みを備えたソフトウェアエンジニアリングベンチマーク。SWE-benchの汚染問題を解決するために設計。 |
| [SWE Atlas - Codebase QnA](https://labs.scale.com/leaderboard/sweatlas-qna) | Scale社による、実際のソフトウェア11リポジトリ・4言語にまたがる124タスクのベンチマーク。コーディングエージェントがソフトウェアを実行・調査し、複数ファイルを横断してコードベースに関する技術的な質問に答える能力を、タスク別の評価基準で測定する。 |
| [FrontierCode](https://cognition.com/frontiercode) | Cognition社のリーダーボード。オープンソースのメンテナーが作成した実務的な課題を用い、AIによる変更が実際にマージ可能かを評価する。正しさ、テスト、変更範囲、スタイル、リポジトリの規約をテストや評価基準などで採点。 |
| [CursorBench](https://cursor.com/ja/cursorbench) | Cursorの実際の利用セッションから得た、指示が曖昧で複数ファイルにまたがる開発タスクでコーディングエージェントを評価するリーダーボード。タスクのスコアに加え、コスト・トークン数・ステップ数を比較できる。 |
| [Convex LLM Leaderboard](https://www.convex.dev/llm-leaderboard/with-guidelines) | Convexプラットフォーム向けのコード生成品質を評価するリーダーボード。ガイドライン提供の有無による性能差を比較でき、実務でのプロンプト設計の効果を測定可能。 |

## AIエージェント

| 名称 | 説明 |
| --- | --- |
| [Terminal-Bench](https://www.tbench.ai/) | ソフトウェア開発・ML・セキュリティ・データサイエンスなど多領域のタスクで、AIエージェントのターミナル操作能力を成功率で評価するベンチマーク。 |
| [ClawBench](https://github.com/TIGER-AI-Lab/ClawBench) | 実在するWebサイト上のV1 153件・V2 130件のタスクでブラウザエージェントを評価するオープンソースベンチマーク。Dockerで実行を分離し、複数のエージェントハーネスに対応するとともに、動画・スクリーンショット・HTTP通信・ブラウザ操作・エージェントメッセージの5層トレースを記録する。 |

## 数学・推論

| 名称 | 説明 |
| --- | --- |
| [FrontierMath](https://epoch.ai/frontiermath/tiers-1-4?view=graph&tab=leaderboard&tier=Core+%28Tiers+1-3%29) | Epoch AIが開発した、学部レベルから未解決の研究課題まで段階的に難易度が上がる数学問題でAIの高度な数学推論能力を測定するベンチマーク。 |

## System One・意思決定モデル

入力の状態と指定された判断基準に基づき、Noul（はい／いいえ）、Choice（候補選択）、Score（数値・順序尺度による採点）という型付きの判断と確率を返すモデルを対象としたベンチマーク。

| 名称 | 説明 |
| --- | --- |
| [S1MB Leaderboard](https://huggingface.co/spaces/hotchpotch/S1MB-leaderboard) | System One Mosaic Benchmarkのリーダーボード。公開NLPデータセット由来の課題と合成課題を用い、英語のNoul・Choice・Scoreタスクで意思決定モデルを比較する。個別ベンチマークの結果、Borda方式の順位集計、ベースライン補正済みのタスクスコアを提供。多様な指示や文脈への適応を確認する専用表示もあるが、あらゆる未知タスクへの汎化を保証する評価ではない。 |
| [DecisionBench Leaderboard](https://huggingface.co/spaces/Hanno-Labs/decision-bench-leaderboard) | Hanno Labsによる、実用分野の型付き意思決定を対象としたオープンベンチマーク。Boolean／Noul、実行時に候補を指定するChoice、順序尺度のScoreを、正解率・応答カバレッジ・期待較正誤差（ECE）・負の対数尤度（NLL）で評価する。タスク・課題群・分野・判断型別の内訳、再現可能な結果記録、独立した推論トラックを提供。 |
| [JevBench — Benchmark Heaven](https://www.benchmarkheaven.com/jev-models) | Benchmark Heavenが運営するJevクラスの意思決定モデル向けベンチマーク。判断能力・確率の較正・推論コスト・レイテンシーを比較する。主リーダーボードでは自前の環境で実行した重み公開モデルを順位付けし、Jevを順位対象外の参照モデルとして表示。ホスト型APIは別の一覧で比較し、Jevクラスへの該当はJevに対するコストとレイテンシーの上限で判定する。 |
| [JevBench — 確率の整合性テスト](https://jevbench.github.io/) | クイーンズ大学ベルファストによる、関連する確率的判断が確率論・選択理論の法則に従うかを検証するベンチマーク。表現変更、バッチ内の他の質問からの独立性、確率の加法性、論理的な順序関係、選択肢集合による条件付けを評価する。整合性テストに正解ラベルは不要で、リーダーボードには正解率も併記し、整合性と正しさを区別して確認できる。 |
| [jev-bench — 人手ラベル付きデータセット](https://huggingface.co/datasets/Praveenrajus/jev-bench) | 人手ラベル付きの既存データセットを、System Oneの状態・質問の組に変換したChoice・Score・Noul向け評価データ集。評価コードとモデル比較結果も公開し、正解率・確率の較正・利用可能な人間のラベル分布との一致度・関連質問間の整合性を測定する。意図に基づく振り分け、感情の採点、自然言語推論、コンテンツ安全性などのタスクを収録。 |

## 創作・ロールプレイ

| 名称 | 説明 |
| --- | --- |
| [Hemingway-bench](https://surgehq.ai/benchmarks/hemingway-bench) | クリエイティブ・ビジネス・日常の文章作成タスクを、プロの作家が評価するベンチマーク兼リーダーボード。凝った比喩など一見した表面的な印象ではなく、本当に優れた文章を評価することを目指し、センス・独創性・一貫性・感情知性を重視する。 |
| [LLM Creative Story-Writing Benchmark](https://github.com/lechmazur/writing) | 同じ制約付きの創作課題に対する短編を比較するベンチマーク。各作品には、人物・物・概念・属性・行動・方法・舞台・時代設定・動機・トーンという10個の必須要素を意味のある形で盛り込むことが求められる。条件を揃えた作品ペアを評価モデルが比較し、その勝敗を相対比較スコアに集約する方式で、プロンプト・生成作品・不確実性区間・語数遵守などの診断情報も公開している。 |
| [EQ-Bench Longform Creative Writing](https://eqbench.com/creative_writing_longform.html) | 最小限のプロンプトから物語を企画し、計画を振り返って修正したうえで、約1,000語の章を8回にわたって長編として書く能力を評価する、LLM判定型のベンチマーク。多面的な人物描写・感情への訴求・筋・一貫性・トーン・人物設定の維持・計画とプロンプトへの忠実さに加え、弱い会話、説明過多、陳腐さ、未熟な文章、華美な文体、不自然な比喩などを採点し、反復・LLM特有の表現（Slop）・章を重ねた際の品質劣化も可視化する。 |
| [EQ-Bench Creative Writing](https://eqbench.com/creative_writing.html) | 32種類のプロンプトに対する創作文を、LLMによるルーブリック採点とペアワイズ比較に基づく修正版Glickoレーティングの両方で評価するリーダーボード。独創性・人物描写・一貫性・指示追従などに加え、反復表現やLLM特有の常套句（Slop）の使用傾向も可視化。 |
| [Arena Creative Writing Leaderboard](https://arena.ai/leaderboard/text/creative-writing) | オープンエンドな創作文タスクを対象とするText Arenaのコミュニティ評価型ランキング。匿名のユーザー投票による比較結果をElo方式のスコアに反映し、モデルごとの投票数や不確実性も表示する。多数のモデルを継続的に横断比較できる一方、固定ルーブリックや単一の再現可能なテストセットではなく、ユーザーの選好を反映するランキングである点に注意が必要。 |

## サイバーセキュリティ

| 名称 | 説明 |
| --- | --- |
| [DeepSecBench](https://vercel.com/ai-gateway/leaderboards/deepsecbench) | DeepSecのサイバーハーネスを用いて、AIモデルがアプリケーションコード内のセキュリティ脆弱性を発見する能力を測定するリーダーボード。再現率と適合率を統合したスコアに加え、誤検知数・コスト・実行時間も比較。 |

## 埋め込みモデル

| 名称 | 説明 |
| --- | --- |
| [MTEB Leaderboard](https://huggingface.co/spaces/mteb/leaderboard) | Massive Text Embedding Benchmarkの略。テキスト埋め込みモデルの性能を複数のタスク・言語にわたって標準化された手法で評価・比較するHugging Face上のリーダーボード。 |
| [MMEB Leaderboard](https://huggingface.co/spaces/TIGER-Lab/MMEB-Leaderboard) | TIGER-Lab運営のMultimodal Embedding Benchmarkリーダーボード。テキストと画像を統一的な埋め込み空間で表現するマルチモーダル埋め込みモデルの性能を比較・評価。 |

## 音声認識

| 名称 | 説明 |
| --- | --- |
| [Open ASR Leaderboard](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard) | Hugging Faceが運営する自動音声認識（ASR）モデルのリーダーボード。複数のデータセットを用いて音声認識の精度を横断的に比較・評価。 |
