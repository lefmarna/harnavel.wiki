**日本語** | [[English|Working-with-AI-Agents]]

このページでは、Harnavel に組み込まれた AI エージェント向け**ハーネス**の具体的な仕組み（対応エージェント、Boost MCP、応答終了時の自動検証フック、低ノイズ出力、スキル群、仕様駆動開発、スキル A/B 評価、デプロイ先 XServer の API・CLI・MCP 活用）と運用ポイントを説明します（設計思想や品質保証の限界については [[設計思想とアーキテクチャ]] を参照してください）。

## 対応エージェントと起点

| エージェント | リポジトリ内の設定 |
| --- | --- |
| Claude Code | `.claude/settings.json`（フック・MCP 有効化）、`.claude/skills/`、`.mcp.json` |
| Codex | `.codex/config.toml`（フック・MCP）、`.codex/agents/`（`explorer`・`spec-reviewer` サブエージェント）、`.agents/skills/` |
| Antigravity / Gemini | `.gemini/settings.json`、`.agents/mcp_config.json`、`.agents/hooks.json`、`.agents/skills/` |

いずれのエージェントも、まず [`AGENTS.md`](https://github.com/lefmarna/harnavel/blob/main/AGENTS.md) を起点に読み込みます。PHP はコンテナで実行する、振る舞いの変更は失敗するテストから始める、変更した `mutates()` 対象クラスは局所的にミューテーションテストを回す、といった中核ルールを十数行に凝縮しています。

## 組み込みの検証・コンテキスト機構

### Laravel Boost（MCP と生成ガイドライン）

エージェントは Laravel Boost の MCP サーバーを通じて、インストール済みバージョンに合った公式ドキュメントの検索（`search-docs`）、DB スキーマ確認（`database-schema`）、読み取り専用クエリ（`database-query`）、ブラウザログ確認を行えます。MCP サーバーは `app` コンテナ内で動くため、**コンテナを起動した状態で**作業してください。

生成ガイドラインは `docs/generated/boost.md` に集約され、`config/boost.php` で Docker / XServer 運用と食い違う既定項目（`deployments`、`inertia-laravel/core`、`pest/core`、`php`、`pint/core`）、Boost `rules`、および `infer-conventions` を除外してコンテキストノイズを抑えています。

### 応答終了時の自動検証フック（`stop-verify.mjs`）

エージェントが応答を終えようとすると、Claude Code・Codex・Antigravity のいずれでも `scripts/hooks/stop-verify.mjs` が自動実行されます。

1. **変更ファイルの自動整形・修正**: PHP は `vendor/bin/pint --format=agent`、JS / TS は Oxlint の安全な自動修正、設定・CSS・Markdown 等は Oxfmt を実行します。
2. **変更種別に応じた並列検証**: Oxlint（`lint:check` / `vp lint`）、Oxfmt 確認、TypeScript（`types:check`）、単体テスト（`test:unit` / `vp test`）、ドキュメントリンク検査（`lint:docs`）、Larastan（`composer analyse`）、および **影響範囲の Pest テスト（`vendor/bin/pest --tia --compact`）** を並列実行します。
   - Pest は `scripts/run-pest-locked.sh` で排他ロックされ、同一 worktree 内で別の Pest が実行中（終了コード 75）ならロック競合を避けて影響テストのみスキップします。
   - PHP に変更があるのに `app` コンテナが停止している場合は、初回のみ起動を促すメッセージを返します。
3. **上限付きの自動差し戻し**: 各検査の失敗出力を先頭 40 行に要約して差し戻します。無限ループを防ぐため、**連続する検証失敗に対する差し戻し上限は 3 回**に設定されており、4 回目でカウンターを削除して停止を許可します（Claude Code・Codex では残課題を `systemMessage` で通知し、表示欄のない Antigravity では空の JSON `{}` を返します。停止許可・検証成功・変更解消のいずれでも回数はリセットされ、同じセッションの次の停止要求では再び 1 回目から数えます）。

### 低ノイズ出力（`laravel/pao` と `--format=agent`）

`mise.toml` がエージェント環境変数（`AI_AGENT`・`CLAUDECODE`・`CODEX_THREAD_ID`・`ANTIGRAVITY_AGENT`・`GEMINI_CLI`）を `app` コンテナへ引き継ぎ、`laravel/pao` によって Pest と Larastan の出力を自動で要約します。Pint も `--format=agent` で実行し、修正箇所だけを簡潔に伝えます。

### スキル評価ハーネス（`scripts/eval-skill.ts`）

スキルやプロンプトを増やし続けるとコンテキストが肥大化し、かえって品質やトークン効率が落ちます。`scripts/eval-skill.ts` は `claude` CLI（Claude Code）を使い、開始時の `HEAD` から作成した使い捨て worktree で「スキルあり／なし」の同じ課題を比較します（対象課題: `static-page`、`slow-mail`、`schedule`、`list-page`。既定は各 3 回、1 試行上限 `--max-budget-usd=10`。評価対象の変更は事前にコミットしておきます）。

- 課題の合否、標準検査の合否、スキル読み込み回数、フック差し戻し回数、ターン数、出力トークン、費用、所要時間を計測して比較します。
- **「なしでも結果が変わらないスキルは外し、どちらも失敗する課題には文章ではなく決定論的な検査を足す」** ための定量ツールです。

## 同梱スキル

テンプレート固有の共通手順は `.agents/skills/` に集約し、Claude Code 向けには `.claude/skills/` 側の薄いラッパーから参照します（両ディレクトリはフロントマターやラッパー構造などが正当に異なるため相互には突き合わせず、派生アプリでは各パスをテンプレートの対応パスとバイト単位で一致させます）。

### テンプレート運用（明示的に依頼したときに使用）

| スキル | 用途 |
| --- | --- |
| `project-docs-init` | 派生アプリの初期設定（[はじめに](https://github.com/lefmarna/harnavel/wiki/はじめに)） |
| `merge-template` | テンプレート更新の取り込みと UI 連動 E2E・削除ファイルの整合（[テンプレート更新の取り込み](https://github.com/lefmarna/harnavel/wiki/テンプレート更新の取り込み)） |
| `absorb-from-apps` | `inventory.mjs` で複数派生アプリの差分を棚卸しし、最良の汎用改善をテンプレートへ還元 |
| `update-laravel-packages` | テンプレート自体の Laravel・ツール・依存関係を最新参照アプリから 2 段階で更新（テンプレート専用） |
| `runtime-investigate` | デプロイ済み XServer 環境の読み取り専用調査（このページの「デプロイ先の XServer を AI エージェントから扱う」） |
| `adr-compact` | ADR を現在有効な判断だけに整理（派生アプリでは App ADR のみ対象） |
| `prune-noise` | `AGENTS.md`・`docs/testing-as-spec.md` に照らし、冗長・陳腐化したコメント・文書・ADR・テストを監査して整理 |

### 実装ガイド（関連する作業で自動的に参照）

`laravel-best-practices`、`testing-best-practices`、`fortify-development`、`socialite-development`、`inertia-react-development`、`wayfinder-development`、`tailwindcss-development`、`frontend-design`

### 仕様駆動開発（`kiro-*`）

大きめの機能について、要件 → 設計 → タスク → 実装の各段階で人が確認しながら進めるスキル群です。重複したステアリング文書は作らず、`AGENTS.md`・`GLOSSARY.md`・`docs/adr/` を直接参照します（[TADR-0008](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0008-kiro-without-steering.md)）。仕様は `.kiro/specs/` に保存され、小さな変更に使う必要はありません。

```text
# 下調べと進め方の判断（複数仕様なら brief.md・roadmap.md を作成）
/kiro-discovery "作りたいもの"

# 経路 A: 段階ごとに人が承認しながら仕様を作る（標準）
/kiro-spec-init "機能の説明"
/kiro-spec-requirements <feature>       # 要件定義
/kiro-spec-design <feature>             # 設計（任意で /kiro-validate-gap・/kiro-validate-design）
/kiro-spec-tasks <feature>              # タスク分解

# 経路 B: 単一仕様を一括生成する（既定は各段階で継続確認、--auto で自動実行）
/kiro-spec-quick <feature> [--auto]

# 経路 C: roadmap.md から複数仕様を一括生成する（-y 自動承認・仕様間レビュー付き）
/kiro-spec-batch

# 実装・進捗確認
/kiro-impl <feature>                    # 実装（既定でタスクごとに独立レビューを実施）
/kiro-spec-status <feature>             # 進捗確認
```

- `/kiro-impl` はタスク番号を省略すると自律モードで 1 サブタスクずつ新しいサブエージェントを起動し、タスク番号を指定した手動モード（または非対応環境）はメインコンテキストで実装します。**既定の `--review required` では対応環境なら手動モードでも独立した `kiro-review` サブエージェントによる厳格なレビューを使用**します（非対応時はメインコンテキストでレビュー）。`--review inline` は親／メインコンテキストでレビューし、`--review off` はタスク単位レビューを省略します。
- 差し戻しが続く場合やブロック時は `kiro-debug` サブエージェントが根本原因を調査し（上限 2 ラウンド）、完了報告の前には `kiro-verify-completion` が最新の検証結果を確認します。全タスク完了後の `/kiro-validate-impl` は自律モードでは最終ゲートとして自動実行され、手動モードでも `--review off` 指定時は完了報告前に実行が必須です（詳細は [docs/generated/specs.md](https://github.com/lefmarna/harnavel/blob/main/docs/generated/specs.md)）。

## ローカルに導入する汎用スキル（`mattpocock/skills`・任意）

プロジェクト非依存のエンジニアリングスキルはリポジトリに同梱せず、[mattpocock/skills](https://github.com/mattpocock/skills) を各開発者のローカル環境へ導入して使う設計です（必須ではありませんが、対話しながら `GLOSSARY.md` と `docs/adr/` を更新する `grill-with-docs`・`domain-modeling` や、`tdd`・`codebase-design`・`diagnosing-bugs` が `AGENTS.md` の開発ルールを補完します）。

- **二重登録を避ける**: プラグイン方式（自動更新）とファイル配置方式（手動更新）のどちらか一方だけを選んでください。
- **リポジトリ内に入れない**: `.agents/skills/`・`.claude/skills/` は `merge-template` の同期対象のため、`skills.sh` を使う場合も `-g`（ユーザーグローバル）で導入します。

```bash
# Claude Code（プラグイン・自動更新）
claude plugin install mattpocock-skills@claude-plugins-official

# Codex（プラグイン・起動時自動更新）
codex plugin marketplace add mattpocock/skills
codex plugin add mattpocock-skills@mattpocock

# Gemini CLI（手動更新）
gemini skills install https://github.com/mattpocock/skills.git --path skills/engineering
gemini skills install https://github.com/mattpocock/skills.git --path skills/productivity

# Antigravity や他エージェント（skills.sh・グローバル導入・Node.js 22.20 以上）
npx skills@latest add mattpocock/skills -g    # 更新は npx skills@latest update -g
```

個別選択時に `grill-with-docs` を選ぶ場合は、内部で呼ぶ `grilling` と `domain-modeling` もあわせて選択してください（他エージェント手順は [公式インストール手順](https://github.com/mattpocock/skills#installation-30-second-setup)）。

- **`/setup-matt-pocock-skills` の扱い**: Harnavel は `GLOSSARY.md`・`docs/adr/`・`AGENTS.md` からの参照を最初から備えているため、`grill-with-docs` や `tdd` 等を使うだけなら実行不要です。Issue トラッカー連携スキル（`triage`・`to-spec`・`to-tickets` 等）を使う場合のみ派生アプリ側で実行し、生成された `docs/agents/*.md` と `AGENTS.md` の `## Agent skills` 節をアプリ固有設定として保持してください。

## デプロイ先の XServer を AI エージェントから扱う

デプロイ先の XServer は、AI エージェントからのサーバー操作を公式に想定しており、[開発者向けドキュメント](https://developer.xserver.ne.jp/)で次の 4 つを提供しています（スタンダード・プレミアム・ビジネスの各プランが対象）。デプロイ先そのものをエージェントから扱えるため、ローカルでの実装から稼働環境の調査までを同じエージェントで進められます。

| 提供物 | 内容 |
| --- | --- |
| [XServer API](https://www.xserver.ne.jp/manual/man_tool_api.php) | サーバー情報・cron・アクセスログ / エラーログ・DB・メール・ドメイン・SSL・DNS などを操作する REST API。API キーごとに権限（「すべての操作」「読み取り専用」「カスタム」）・対象サーバー・接続元 IP・有効期限を限定できます |
| [XServer CLI](https://www.xserver.ne.jp/manual/man_tool_cli.php) | npm パッケージ `xserver-cli`（`xserver` コマンド）。`--format json` で機械可読な出力を返すため、エージェントが結果をそのまま解釈できます |
| [XServer MCP Server](https://www.xserver.ne.jp/manual/man_tool_mcp.php) | Claude Code・Codex・Cursor・VS Code などから使うローカル版（`xserver-mcp`）と、Claude のコネクタとして使う[リモート版](https://www.xserver.ne.jp/manual/man_tool_mcp_remote.php) |
| [XServer スキル](https://developer.xserver.ne.jp/ai/skills/) | Claude Code・Cursor・Gemini CLI などの AI コーディング環境向けのエージェントスキル |

### `runtime-investigate` で稼働環境を調べる

Harnavel は、XServer CLI と**読み取り専用の API キー**を使う `runtime-investigate` スキルを同梱しています。「本番で 500 エラーが出ている」「cron は登録されているか」といった稼働環境の調査をエージェントに依頼すると、次の順に必要最小限の問い合わせで答えを絞り込みます（[TADR-0010](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0010-runtime-investigation.md)）。

1. `delivery` の実行履歴（`gh` CLI）から稼働中のコミットを特定し、`/up` の応答を確認
2. XServer のエラーログ（Laravel に届く前の 500、TLS、リライト、権限の問題）
3. XServer のアクセスログ（リクエストの到達・ステータス・頻度）
4. XServer の cron 一覧

変更が必要と分かった場合も、エージェントがサーバーを直接操作することはなく、人が実行すべきコマンドを報告して止まります。なお、Laravel のアプリログ（`storage/logs`）は API から読めないため、Discord 通知の `request_id` や応答の `X-Request-Id` を渡して突き合わせます。

**準備（開発者のローカル環境で一度だけ）**:

1. [XServer アカウント](https://secure.xserver.ne.jp/xapanel/login/xserver/)の「APIキー管理」でキーを発行します。権限は「**読み取り専用**」、対象サーバーはデプロイ先のサーバーのみとし、有効期限を設定します（固定 IP から使う場合は接続元 IP も限定します）。
2. XServer CLI を導入して認証します（Node.js 18 以上）。`gh` CLI にもログインしておきます。
   ```bash
   npm install -g xserver-cli   # mise で管理する場合は mise use -g npm:xserver-cli
   xserver auth login           # API キーを対話入力（マスク表示）
   xserver --format json server cron list   # 疎通確認
   ```
   API キーは `--api-key` 引数で渡さないでください（シェル履歴に残るため）。

### 安全に使うためのきまり

- **エージェントには読み取り専用のキーだけを渡す**: API・CLI・MCP は cron・DNS・SSL・php.ini・キャッシュ設定なども変更できます。書き込み権限を渡すと、Harnavel が前提とする設定（キャッシュ OFF、`display_errors = Off`、DNS 認証の SSL、cron など）をエージェントが変えてしまうおそれがあります。
- **デプロイは `delivery` に任せる**: Harnavel のデプロイは、Cloudflare とオリジン保護を事前検証したうえで置き換える `delivery` が担います。公式スキルや MCP によるファイル配置・直接デプロイは、この検証を経ないため併用しません。
- **MCP サーバーを同梱しない理由**: 安全の境界は「対象サーバーに限定した読み取り専用キー」であり、MCP やラッパーを挟んでも安全性は上がらず保守が増えるためです。また、明示的に呼び出すスキルにすることで、普段の開発セッションに運用の詳細を持ち込みません（TADR-0010）。個人で MCP サーバーを使う場合も読み取り専用に限定してください（ローカル版は読み取り専用の API キーを設定し、API キーを使わないリモート版はアカウント連携時に「読み取り専用」の権限を選びます）。
- **レート制限**: スタンダードプランは 60 回/分・10,000 回/日（サーバーアカウント単位）です。スキルは必要最小限の問い合わせから始めるため、通常の調査で問題になることはありません。

## 運用上のポイント

- **タスクごとに worktree を分ける**: DB とポートが分離されるため、複数エージェントを並行稼働させても衝突しません（追加 worktree は同時に 9 個まで。[[開発環境とコマンド]]）。
- **振る舞いの変更は失敗するテストから始め、永続仕様だけ残す**: 重複や使い捨てテストを残さず、変更した `mutates()` 対象クラスは `mise run mutate --min=100 --class='App\Foo,App\Bar'` で内ループのうちに検証します（[[テストと品質チェック]]）。
- **`app` コンテナを起動した状態で作業する**: Laravel Boost MCP、`stop-verify.mjs`、Git コミット前フックの PHP 検査はいずれも起動中の `app` コンテナを使います。
- **Playwright は worktree 内で直列に実行する**: 同一 worktree 内の E2E 実行は専用 DB を共有します。
- **ドキュメントとコメントは「書かないと誤るもの」だけに絞る**: コード・テストから自明な説明を省き、不要な記述がたまったら `prune-noise` で整理します。

## コンテキスト資料の役割分担

| 資料 | 役割 | 所有 |
| --- | --- | --- |
| `AGENTS.md` | エージェント向けルールと検証コマンド | 共通ルールはテンプレート、アプリ要約はアプリ |
| `GLOSSARY.md` | ドメイン用語の定義（現在状態のみ・実装詳細なし） | アプリ |
| `docs/adr/template/` | テンプレートの設計判断（TADR） | テンプレート（派生アプリでは編集しない） |
| `docs/adr/NNNN-*.md` | アプリ固有の設計判断（App ADR） | アプリ |
| `docs/generated/` | Laravel Boost・Kiro の生成ガイドライン（`config/boost.php` で不要項目を除外） | 生成物（手編集しない。Kiro 例外は [TADR-0008](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0008-kiro-without-steering.md)） |

---

← [[同梱機能とカスタマイズ]] · [[テストと品質チェック]] →
