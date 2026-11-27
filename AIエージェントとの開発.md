**日本語** | [[English|Working-with-AI-Agents]]

このページでは、Harnavel に組み込まれている AI エージェント向けの**ハーネス**がどのように連携して機能するのか、同梱されているスキル・MCP・フックの役割、および効果的な作業の進め方を説明します。

## ハーネスとしての全体像

AI エージェントに開発を任せるとき、ルールを毎回プロンプトで言い直す運用は崩れやすく、品質のばらつきを生みます。Harnavel では、次の 3 つの要素をリポジトリに組み込むことで、エージェントが一定の規律のもとで開発できる基盤（Harness Engineering）を実現しています。

1. **最小限で正確なコンテキスト設計**: `AGENTS.md`、`GLOSSARY.md`、`docs/`、ADR には、コードやテストから読み取れない設計判断・用語・制約だけを置きます。ノイズを減らすことで、エージェントが計画前に前提を正確に把握できます。
2. **手順のスキル化と実行時情報の参照**: 派生アプリ初期化・テンプレート取り込み・実装ベストプラクティス・仕様駆動開発をスキルとして定義し、インストール済みバージョンに合った公式ドキュメントや DB スキーマ・ログは Laravel Boost MCP 経由で参照させます。
3. **検証の自動化と環境の分離**: 応答終了時のフックが変更ファイルに応じた整形・静的解析・テストを自動実行し、失敗があればエージェントへ差し戻します。さらに worktree ごとの環境分離により、複数エージェントを並行稼働させても互いに干渉しません。

こうしたルール・スキル・フックの改善はテンプレート側へ集約し、[[テンプレート更新の取り込み]] を通じてすべての派生アプリへ継続的に還元できます。

## 対応エージェント

| エージェント | リポジトリ内の設定 |
| --- | --- |
| Claude Code | `.claude/`（スキル、フック）、`.mcp.json` |
| Codex | `.codex/`（フック、MCP、サブエージェント）、`.agents/skills/` |
| Antigravity / Gemini | `.gemini/settings.json`、`.agents/hooks.json`、`.agents/skills/` |

いずれのエージェントも、まず [`AGENTS.md`](https://github.com/lefmarna/harnavel/blob/main/AGENTS.md) を起点に読み込みます。PHP はコンテナで実行する、振る舞いの変更は失敗するテストから始める、といった基本ルールと検証コマンドが簡潔にまとまっています。

## 同梱されている仕組み

### Laravel Boost（MCP）

エージェントは Laravel Boost の MCP サーバーを通じて、インストール済みバージョンに合った公式ドキュメントの検索、DB スキーマの確認、ログやエラーの参照を行えます。MCP サーバーは `app` コンテナ内で動くため、**コンテナを起動した状態で**エージェントを使用してください。

### 応答終了時の自動検証フック

エージェントが応答を終えようとすると `scripts/hooks/stop-verify.mjs` が自動実行されます。変更されたファイル種別に応じて自動整形・修正（Pint、Oxlint、Oxfmt）を行い、Lint・型検査・フロントエンド単体テスト・ドキュメントリンク検査・Larastan（PHPStan）を走らせ、失敗があれば理由を添えてエージェントに差し戻します。人手で毎回「チェックして」と指示する必要はありません。

### スキル

スキルは定型作業の手順書です。テンプレート固有の共通手順は `.agents/skills/` に集約し、Claude Code 向けには `.claude/skills/` のラッパーから参照する構成にすることで、エージェント間で手順が乖離しないようにしています（Laravel Boost 等の生成スキルは各エージェント用ディレクトリに配置されます）。

**テンプレート運用（明示的に依頼したときに使用）**

| スキル | 用途 |
| --- | --- |
| `project-docs-init` | 派生アプリの初期設定（[[はじめに]]） |
| `merge-template` | テンプレート更新の取り込み（[[テンプレート更新の取り込み]]） |
| `absorb-from-apps` | 派生アプリで育った汎用改善をテンプレートへ還元 |
| `update-laravel-packages` | テンプレート自体の Laravel・ツール・依存関係の更新（テンプレート専用） |
| `runtime-investigate` | デプロイ済み環境の読み取り専用調査（[デプロイと運用](https://github.com/lefmarna/harnavel/wiki/デプロイと運用)） |
| `adr-compact` | ADR を現在有効な判断だけに整理 |
| `infer-conventions` | コードベースの慣習を調査して整理 |

**実装ガイド（関連する作業で自動的に参照）**

`laravel-best-practices`、`testing-best-practices`、`fortify-development`、`socialite-development`、`inertia-react-development`、`wayfinder-development`、`tailwindcss-development`、`frontend-design`

**仕様駆動開発（`kiro-*`）**

大きめの機能について、要件 → 設計 → タスク → 実装の各段階で人が確認しながら進めるスキル群です。仕様は `.kiro/specs/` に保存されます。小さな変更にまで使う必要はありません。

```text
/kiro-discovery "作りたいもの"        # 進め方の判断と下調べ
/kiro-spec-init "機能の説明"
/kiro-spec-requirements <feature>     # 要件定義
/kiro-spec-design <feature>           # 設計
/kiro-spec-tasks <feature>            # タスク分解
/kiro-impl <feature>                  # 実装
/kiro-spec-status <feature>           # 進捗確認
```

詳細なフローと補助スキルは [docs/generated/specs.md](https://github.com/lefmarna/harnavel/blob/main/docs/generated/specs.md) を参照してください。

## 運用上のポイント

- **タスクごとに worktree を分ける**: DB とポートが分離されるため、複数のエージェントを並行して動かしても干渉しません（追加 worktree は同時に 9 個まで。[[開発環境とコマンド]]）。
- **振る舞いの変更は失敗するテストから始める**: `AGENTS.md` のルールとして定義されており、テストが仕様書として機能します（[[テストと品質チェック]]）。
- **Playwright は worktree 内で直列に実行する**: 同一 worktree 内の E2E 実行は専用 DB を共有します。
- **用語と設計判断を継続的に記録する**: ドメイン固有の用語は `GLOSSARY.md`、覆しにくい設計判断は `docs/adr/` に残します。エージェントは計画前にこれらを参照します。
- **ドキュメントとコメントは最小限に保つ**: コード・テスト・一般知識から分かることを重複記載せず、コンテキストの鮮度と密度を維持します。

## コンテキスト資料の役割分担

| 資料 | 役割 | 所有 |
| --- | --- | --- |
| `AGENTS.md` | エージェント向けの規律と検証コマンド | 共通ルールはテンプレート、アプリ要約はアプリ |
| `GLOSSARY.md` | ドメイン用語の定義 | アプリ |
| `docs/adr/template/` | テンプレートの設計判断（TADR） | テンプレート（派生アプリでは編集しない） |
| `docs/adr/NNNN-*.md` | アプリ固有の設計判断（ADR） | アプリ |
| `docs/generated/` | Laravel Boost 等が生成する手引き | 生成物（手編集しない） |

---

← [[同梱機能とカスタマイズ]] · [[テストと品質チェック]] →
