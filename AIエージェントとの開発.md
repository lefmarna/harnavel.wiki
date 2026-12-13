**日本語** | [[English|Working-with-AI-Agents]]

このページでは、Harnavel の**ソフトウェアファクトリー**を支える AI エージェント向け**ハーネス（Harness）**の全体像、**内ループ（Inner Loop）**で機能する自動検証フック・MCP・低ノイズ出力・スキル群・仕様駆動開発、およびハーネス自体を定量評価する仕組みを説明します。

## ハーネスとしての全体像

AI エージェントに開発を任せるとき、ルールを毎回プロンプトで言い直す運用は崩れやすく、品質のばらつきを生みます。Harnavel では、次の 4 つの柱をリポジトリ自体に組み込むことで、人間とエージェントの双方が低ノイズかつ決定論的に高品質な変更を生産できる基盤（**Harness Engineering**）を構築しています。

1. **最小限で高密度なコンテキスト設計**: `AGENTS.md`、`GLOSSARY.md`、`docs/`、Template ADR（TADR）には、コードやテストから読み取れない設計判断・用語・制約だけを置きます。Laravel Boost の生成ガイドライン（`docs/generated/boost.md`）も `config/boost.php` で Docker / XServer 前提と矛盾・重複する項目や Boost `rules` を除外し、ノイズによる誤判断を防ぎます。
2. **実行時情報の参照と手順のスキル化**: 派生アプリ初期化・テンプレート取り込み・実装ベストプラクティス・仕様駆動開発をスキルとして共有し、インストール済みバージョンに合った公式ドキュメントや DB スキーマ・ログは Laravel Boost MCP 経由で参照させます。
3. **内ループの自動検証フックと低ノイズ出力**: 応答終了フック（`scripts/hooks/stop-verify.mjs`）が変更ファイルに応じた自動整形・静的解析・単体テスト・影響範囲 Pest（`--tia`）を実行し、失敗があれば最大 3 回まで差し戻します。さらに `laravel/pao` と `Pint --format=agent` が検査出力をエージェント向けに要約し、コンテキスト消費を抑えます。worktree 分離により、複数エージェントを並行稼働させても互いに干渉しません。
4. **ハーネス自体の定量評価と継続改善**: 「文章のルールを足せば効く」とはみなさず、`scripts/eval-skill.ts` で独立 worktree を使った A/B 評価を行い、効果の薄いスキルは外し、繰り返し失敗する課題には文章ではなく決定論的な検査を追加します。

こうしたルール・スキル・フック・検査の改善はテンプレート側へ集約し、[[テンプレート更新の取り込み]] を通じてすべての派生アプリへ継続的に還元できます。

## 対応エージェント

| エージェント | リポジトリ内の設定 |
| --- | --- |
| Claude Code | `.claude/settings.json`（フック・MCP 有効化）、`.claude/skills/`、`.mcp.json` |
| Codex | `.codex/config.toml`（フック・MCP）、`.codex/agents/`（`explorer`・`spec-reviewer` サブエージェント）、`.agents/skills/` |
| Antigravity / Gemini | `.gemini/settings.json`、`.agents/mcp_config.json`、`.agents/hooks.json`、`.agents/skills/` |

いずれのエージェントも、まず [`AGENTS.md`](https://github.com/lefmarna/harnavel/blob/main/AGENTS.md) を起点に読み込みます。PHP はコンテナで実行する、振る舞いの変更は失敗するテストから始める、変更した `mutates()` 対象クラスは局所的にミューテーションテストを回す、といった中核ルールが 10 行強に凝縮されています。

## 内ループを支える組み込み機構

### Laravel Boost（MCP と生成ガイドライン）

エージェントは Laravel Boost の MCP サーバーを通じて、インストール済みバージョンに合った公式ドキュメントの検索（`search-docs`）、DB スキーマの確認（`database-schema`）、読み取り専用クエリ（`database-query`）、ブラウザログの確認を行えます。MCP サーバーは `app` コンテナ内で動くため、**コンテナを起動した状態で**エージェントを使用してください。

生成ガイドラインは `docs/generated/boost.md` に集約され、`config/boost.php` で本リポジトリの運用と食い違う既定項目（`deployments`、`inertia-laravel/core`、`pest/core`、`php`、`pint/core`）や `infer-conventions` を除外しています。

### 応答終了時の自動検証フック（`stop-verify.mjs`）

エージェントが応答を終えようとすると、Claude Code・Codex・Antigravity のいずれでも `scripts/hooks/stop-verify.mjs` が自動実行されます。

1. **変更ファイルの自動整形・修正**: PHP は `vendor/bin/pint --format=agent`、JS / TS は Oxlint の安全な自動修正、設定・CSS・Markdown 等は Oxfmt を実行します。
2. **並列検証**: 変更されたファイル種別に応じ、Oxlint（`lint:check` / `vp lint`）、Oxfmt 確認、TypeScript（`types:check`）、フロントエンド・スクリプト単体テスト（`test:unit`）、ドキュメントリンク検査（`lint:docs`）、Larastan（`composer analyse`）、および **影響範囲の Pest テスト（`vendor/bin/pest --tia --compact`）** を並列実行します。
   - Pest は `scripts/run-pest-locked.sh` で排他ロックされ、同一 worktree 内で別の Pest が実行中（終了コード 75）ならロック競合を避けて影響テストのみスキップします。
   - PHP に変更があるのに `app` コンテナが停止している場合は、初回のみ起動を促すメッセージを返します。
3. **上限付きの自動差し戻し**: 失敗があれば先頭 40 行に要約した原因を添えてエージェントへ差し戻します。直せない失敗で無限ループに陥らないよう、**連続する検証失敗に対する差し戻し上限は 3 回**に設定されており、4 回目でカウンターを削除して停止を許可します（Claude Code・Codex では残った失敗内容を `systemMessage` で通知し、表示欄のない Antigravity では空の JSON `{}` を返します。停止許可・検証成功・変更解消のいずれでも回数はリセットされるため、同じセッションの次の停止要求では再び 1 回目から数えます）。

### 低ノイズ出力（`laravel/pao` と `--format=agent`）

冗長な成功ログはエージェントのコンテキストウィンドウを圧迫し、推論精度とコストの両面で不利になります。Harnavel では `mise.toml` がエージェント環境変数（`AI_AGENT`・`CLAUDECODE`・`CODEX_THREAD_ID`・`ANTIGRAVITY_AGENT`・`GEMINI_CLI`）を `app` コンテナへ引き継ぎ、`laravel/pao` によって Pest と Larastan の出力を自動で要約します。Pint も `--format=agent` で実行し、エージェントが修正すべき箇所だけを即座に把握できるようにしています。

### スキル評価ハーネス（`scripts/eval-skill.ts`）

スキルやプロンプトを増やし続けるとコンテキストが肥大化し、かえって品質が落ちます。テンプレートには `claude` CLI（Claude Code）を使って、開始時の `HEAD` から作成した独立した使い捨て worktree で「スキルあり／なし」の同じ課題を比較する評価スクリプト `scripts/eval-skill.ts` を同梱しています（対象課題: `static-page`、`slow-mail`、`schedule`、`list-page`。既定はスキルあり・なし各 3 回、1 試行あたりの予算上限は `--max-budget-usd=10`。評価対象の変更は事前にコミットしておきます）。

- 課題の合否、標準検査の合否、スキル読み込み回数、フック差し戻し回数、ターン数、出力トークン、費用、所要時間を計測して比較します。
- **「スキルなしでも結果が変わらないなら外す」「どちらも失敗する課題には、文章を足さずに決定論的な検査を足す」** という Harness Engineering の原則を定量的に回すための道具です。

### スキル

スキルは定型作業の手順書です。テンプレート固有の共通手順は `.agents/skills/` に集約し、Claude Code 向けには `.claude/skills/` 側の薄いラッパーから共通手順を参照する構成にすることで、エージェント間で手順が乖離しないようにしています（両ディレクトリはフロントマターやラッパー構造などが正当に異なるため相互には突き合わせず、派生アプリでは各パスをテンプレートの対応パスとバイト単位で一致させます）。

**テンプレート運用（明示的に依頼したときに使用）**

| スキル | 用途 |
| --- | --- |
| `project-docs-init` | 派生アプリの初期設定（[はじめに](https://github.com/lefmarna/harnavel/wiki/はじめに)） |
| `merge-template` | テンプレート更新の取り込みと UI 連動 E2E・削除ファイルの整合（[テンプレート更新の取り込み](https://github.com/lefmarna/harnavel/wiki/テンプレート更新の取り込み)） |
| `absorb-from-apps` | `inventory.mjs` で複数派生アプリの差分を棚卸しし、最良の汎用改善をテンプレートへ還元 |
| `update-laravel-packages` | テンプレート自体の Laravel・ツール・依存関係を最新参照アプリから 2 段階で更新（テンプレート専用） |
| `runtime-investigate` | デプロイ済み XServer 環境の読み取り専用調査（[デプロイと運用](https://github.com/lefmarna/harnavel/wiki/デプロイと運用)） |
| `adr-compact` | ADR を現在有効な判断だけに整理（派生アプリでは App ADR のみ対象） |
| `prune-noise` | `AGENTS.md`・`docs/testing-as-spec.md` に照らし、冗長・陳腐化したコメント・文書・ADR・テストを監査して整理 |

**実装ガイド（関連する作業で自動的に参照）**

`laravel-best-practices`、`testing-best-practices`、`fortify-development`、`socialite-development`、`inertia-react-development`、`wayfinder-development`、`tailwindcss-development`、`frontend-design`

**仕様駆動開発（`kiro-*`）**

大きめの機能について、要件 → 設計 → タスク → 実装の各段階で人が確認しながら進めるスキル群です。ステアリング用の重複ドキュメントは作らず、`AGENTS.md`・`GLOSSARY.md`・`docs/adr/` などの正本コンテキストを直接参照します（[TADR-0008](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0008-kiro-without-steering.md)）。仕様は `.kiro/specs/` に保存され、小さな変更にまで使う必要はありません。

```text
# 下調べと進め方の判断（複数仕様なら brief.md・roadmap.md を作成）
/kiro-discovery "作りたいもの"

# 経路 A: 段階ごとに人が承認しながら仕様を作る（標準）
/kiro-spec-init "機能の説明"
/kiro-spec-requirements <feature>       # 要件定義
/kiro-spec-design <feature>             # 設計（任意で /kiro-validate-gap・/kiro-validate-design）
/kiro-spec-tasks <feature>              # タスク分解

# 経路 B: 単一仕様を一括生成する（初期化〜要件・設計・タスク生成と整合確認まで実行）
/kiro-spec-quick <feature> [--auto]     # 既定は各段階で継続確認、--auto で自動実行

# 経路 C: roadmap.md から複数仕様を一括生成する（-y の自動承認と仕様間レビューを実行）
/kiro-spec-batch

# 実装・進捗確認
/kiro-impl <feature>                    # 実装（既定でタスクごとに独立レビューを実施）
/kiro-spec-status <feature>             # 進捗確認
```

- `/kiro-impl` はタスク番号を省略すると自律モードで 1 サブタスクずつ新しいサブエージェントを起動し、タスク番号を指定した手動モード（またはマルチエージェント非対応環境でのフォールバック時）はメインコンテキストで実装します。タスク単位のレビューは設定別に動作し、**既定の `--review required` では対応環境なら手動モードでも独立した `kiro-review`（敵対的レビュー）サブエージェントを使用**（非対応時はメインコンテキストでレビュー）、`--review inline` は親／メインコンテキストでレビュー、`--review off` はタスク単位レビューを省略します。
- 差し戻しが続く場合やブロック時は `kiro-debug` サブエージェントが根本原因を調査し（上限 2 ラウンド）、完了主張の前には `kiro-verify-completion` が最新証跡を確認します。全タスク完了後の `/kiro-validate-impl` は自律モードでは最終 GO/NO-GO ゲートとして自動実行され、手動モードでは実行が提案されます（ただし `--review off` の場合は手動モードでも機能全体の完了報告前に `/kiro-validate-impl` の実行が必須です）。
- 詳細なフローと補助スキルは [docs/generated/specs.md](https://github.com/lefmarna/harnavel/blob/main/docs/generated/specs.md) を参照してください。

## ローカルに導入しておく汎用スキル（`mattpocock/skills`）

リポジトリ内の `.agents/skills/`・`.claude/skills/` にはテンプレート運用・Laravel / React 実装ガイド・仕様駆動開発（`kiro-*`）のみを同梱し、プロジェクトに依存しない汎用的なエンジニアリングスキルは [mattpocock/skills](https://github.com/mattpocock/skills) を各開発者のローカルエージェント環境へ入れて使う前提で設計しています。

- **`GLOSSARY.md` と `docs/adr/` を育てる設計前提**: Harnavel の `GLOSSARY.md`（実装詳細を含めず現在状態のドメイン用語のみを書く形式や、複数境界になったときの `GLOSSARY-MAP.md` 分割ルール）と `docs/adr/`（覆しにくく文脈なしでは意外なトレードオフ判断だけを残す運用）は、対話的に要件を詰めながら用語集と ADR をその場で更新する [`grill-with-docs`](https://github.com/mattpocock/skills/tree/main/skills/engineering/grill-with-docs)（内部で `grilling` と `domain-modeling` を呼び出す複合スキル）および `domain-modeling` と組み合わせて育てていく前提になっています。
- **日常開発を補完するその他のスキル**: `tdd`・`codebase-design`・`diagnosing-bugs`・`writing-for-agents` などのモデル呼び出しスキルも、`AGENTS.md` の規律（失敗するテストから始める、深いモジュール境界、再現ループに基づくバグ診断、最小限の高密度ドキュメント）を補完します。

### 導入手順

プラグイン方式は自動更新され、ファイル配置方式（`gemini skills` / `skills.sh`）は手動更新です。**同じエージェントに両方を入れるとスキルが二重登録されるため、エージェントごとにどちらか一方だけ選んでください。**

また、Harnavel リポジトリ内の `.agents/skills/`・`.claude/skills/` はテンプレート同期（`merge-template`）の対象になるため、`skills.sh` を使う場合もリポジトリ内ではなく **`-g`（ユーザー単位のグローバル導入）** を推奨します。

**Claude Code（プラグイン・既定で自動更新）**

```bash
claude plugin install mattpocock-skills@claude-plugins-official
```

**Codex（プラグイン・起動時に自動更新）**

```bash
codex plugin marketplace add mattpocock/skills
codex plugin add mattpocock-skills@mattpocock
```

**Gemini CLI（手動更新・再実行で更新）**

```bash
gemini skills install https://github.com/mattpocock/skills.git --path skills/engineering
gemini skills install https://github.com/mattpocock/skills.git --path skills/productivity
```

**Antigravity やその他のエージェント、または編集可能なファイルとしてローカル配置する場合（[skills.sh](https://skills.sh/mattpocock/skills)・手動更新）**

```bash
# 対話形式で対象エージェントとスキルを選んでユーザー単位（グローバル）に導入（Node.js 22.20 以上が必要）
npx skills@latest add mattpocock/skills -g

# 導入済みスキルの更新（新しく追加されたスキルを取り込む場合は上の add を再実行）
npx skills@latest update -g
```

- 個別にスキルを選ぶ場合、`grill-with-docs` は内部で `grilling` と `domain-modeling` を呼び出すため、あわせて選択してください（GitHub Copilot など他エージェント向けの手順は [mattpocock/skills のインストール手順](https://github.com/mattpocock/skills#installation-30-second-setup) を参照）。

### Harnavel での `/setup-matt-pocock-skills` の扱い

- `mattpocock/skills` の公式手順ではリポジトリごとに `/setup-matt-pocock-skills` の実行が案内されていますが、Harnavel にはあらかじめ単一コンテキスト構成の `GLOSSARY.md`・`docs/adr/` と `AGENTS.md` からの参照が用意されています。
- `grill-with-docs`・`domain-modeling`・`tdd`・`codebase-design`・`diagnosing-bugs` を `GLOSSARY.md` や `docs/adr/` と組み合わせて使うだけであれば、`/setup-matt-pocock-skills` を実行しなくてもそのまま利用できます。
- `triage`・`to-spec`・`to-tickets` などの Issue トラッカー連携スキルも使う場合のみ、派生アプリ側で `/setup-matt-pocock-skills` を実行してください（`docs/agents/*.md` の作成と `AGENTS.md` への `## Agent skills` 追記が行われるため、テンプレート更新時はアプリ固有設定として保持します）。

## 運用上のポイント

- **タスクごとに worktree を分ける**: DB とポートが分離されるため、複数のエージェントを並行して動かしても干渉しません（追加 worktree は同時に 9 個まで。[[開発環境とコマンド]]）。
- **振る舞いの変更は失敗するテストから始め、永続的な仕様だけ残す**: `AGENTS.md` と [docs/testing-as-spec.md](https://github.com/lefmarna/harnavel/blob/main/docs/testing-as-spec.md) の方針に従い、重複テストや使い捨ての検証は残しません。変更した `mutates()` 対象クラスは `mise run mutate --min=100 --class='App\Foo,App\Bar'` で内ループのうちに検証します（[[テストと品質チェック]]）。
- **`app` コンテナを起動した状態で作業する**: Laravel Boost MCP に加え、`stop-verify.mjs` や Git コミット前フック（ホスト側で起動）の PHP 関連処理（Pint・Larastan・Wayfinder 等）は起動中の `app` コンテナを使います。
- **Playwright は worktree 内で直列に実行する**: 同一 worktree 内の E2E 実行は専用 DB を共有します。
- **用語と設計判断を継続的に記録する**: ドメイン固有の用語は `GLOSSARY.md`、覆しにくい設計判断は `docs/adr/` に残します。設計や仕様の壁打ち時に [`/grill-with-docs`](https://github.com/mattpocock/skills/tree/main/skills/engineering/grill-with-docs)（`mattpocock/skills`）を使うと、会話の中でこれらをその場で更新しながら進められ、以後の計画でもエージェントが正本として参照します。
- **ドキュメントとコメントは「書かないと誤るもの」だけに絞る**: コード・テスト・一般知識から分かることを重複記載せず、コンテキストの鮮度と密度を維持します。

## コンテキスト資料の役割分担

| 資料 | 役割 | 所有 |
| --- | --- | --- |
| `AGENTS.md` | エージェント向けの規律と検証コマンド | 共通ルールはテンプレート、アプリ要約はアプリ |
| `GLOSSARY.md` | ドメイン用語の定義（`/grill-with-docs` / `domain-modeling` 等で継続更新） | アプリ |
| `docs/adr/template/` | テンプレートの設計判断（TADR） | テンプレート（派生アプリでは編集しない） |
| `docs/adr/NNNN-*.md` | アプリ固有の設計判断（ADR。`/grill-with-docs` / `domain-modeling` 等で継続更新） | アプリ |
| `docs/generated/` | Laravel Boost・Kiro の生成手引き（`config/boost.php` で不要項目を除外） | 生成物（手編集しない。Kiro 例外は [TADR-0008](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0008-kiro-without-steering.md)） |

---

← [[同梱機能とカスタマイズ]] · [[テストと品質チェック]] →
