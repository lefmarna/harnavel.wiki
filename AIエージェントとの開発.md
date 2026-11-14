**日本語** | [[English|Working-with-AI-Agents]]

Harnavel は、AI エージェントが迷わず・壊さずに作業できるように、ルール・道具・検査をリポジトリに同梱しています。

## 対応しているエージェント

| エージェント | 設定 |
| --- | --- |
| Claude Code | `.claude/`（スキル、フック）、`.mcp.json` |
| Codex | `.codex/`（フック、MCP、サブエージェント）、`.agents/skills/` |
| Antigravity / Gemini | `.gemini/settings.json`、`.agents/hooks.json`、`.agents/skills/` |

どのエージェントも、まず [`AGENTS.md`](https://github.com/lefmarna/harnavel/blob/main/AGENTS.md) を読みます。ここにはプロジェクトの決まりごと（PHP はコンテナで実行する、振る舞いの変更は失敗するテストから始める、など）と検証コマンドが短くまとまっています。

## 同梱されている仕組み

### Laravel Boost（MCP）

エージェントは Laravel Boost の MCP サーバーを通じて、インストール済みバージョンに合った公式ドキュメントの検索、DB スキーマの参照、ログやエラーの確認ができます。サーバーは `app` コンテナの中で動くため、**コンテナを起動した状態で**エージェントを使ってください。

### 応答終了時の検証フック

エージェントが応答を終えようとすると `scripts/hooks/stop-verify.mjs` が走ります。変更されたファイルの種類に応じて整形と自動修正（Pint、Oxlint、Oxfmt）を行い、lint・型検査・フロントエンドの単体テスト・ドキュメントのリンク・PHPStan を実行して、失敗があればエージェントに差し戻します。人が毎回「検査して」と頼む必要はありません。

### スキル

スキルは、特定の作業の手順書です。`.claude/skills/` と `.agents/skills/` に同じものが入っています。

**テンプレート固有（明示的に頼んだときだけ使われます）**

| スキル | 用途 |
| --- | --- |
| `project-docs-init` | 派生アプリの初期設定（[[はじめに]]） |
| `merge-template` | テンプレートの更新を派生アプリに取り込む（[[テンプレート更新の取り込み]]） |
| `absorb-from-apps` | 派生アプリで育った汎用的な改善をテンプレートに戻す |
| `update-laravel-packages` | テンプレート自体の Laravel・ツール・依存関係の更新（テンプレートのリポジトリ専用） |
| `runtime-investigate` | 配備済み環境の調査（[[デプロイと運用]]） |
| `adr-compact` | ADR を現在有効な判断だけに整理する |

**実装の手引き（関連する作業で自動的に参照されます）**

`laravel-best-practices`、`testing-best-practices`、`fortify-development`、`socialite-development`、`inertia-react-development`、`wayfinder-development`、`tailwindcss-development`、`frontend-design`

このほか、コードベースの書き方の慣習を調べて記録する `infer-conventions` があります（明示的に頼んだときだけ使われます）。

**仕様駆動開発（`kiro-*`）**

要件 → 設計 → タスク → 実装の順に、段階ごとに人が確認しながら進めるためのスキル群です。

```text
/kiro-discovery "作りたいもの"        # 進め方の判断と下調べ
/kiro-spec-init "機能の説明"
/kiro-spec-requirements <feature>     # 要件
/kiro-spec-design <feature>           # 設計
/kiro-spec-tasks <feature>            # タスク分解
/kiro-impl <feature>                  # 実装
/kiro-spec-status <feature>           # 進み具合の確認
```

仕様は `.kiro/specs/` に置かれます。小さな変更にまで使う必要はありません。流れの全体は [docs/generated/specs.md](https://github.com/lefmarna/harnavel/blob/main/docs/generated/specs.md) にあります。

## エージェントに頼むときのこつ

- **作業ごとに worktree を分ける。** DB もポートも分かれるので、複数のエージェントを同時に動かしても互いに干渉しません（[[開発環境とコマンド]]）。同時に動かせる追加 worktree は 9 個までです。
- **振る舞いの変更は「失敗するテストから」と伝える。** `AGENTS.md` に書かれているため通常は自動で守られますが、テストがこのテンプレートの仕様書です（[[テストと品質チェック]]）。
- **Playwright は 1 つの worktree の中で直列に実行する。** 同じ worktree の実行は E2E 用 DB を共有します。
- **用語と判断を残す。** ドメインの用語は `GLOSSARY.md`、あとから覆しにくく理由が必要な判断は `docs/adr/` に記録します。エージェントは計画の前にこれらを読みます。
- **ドキュメントとコメントは最小限に。** コード・テスト・一般知識から分かることは書かない方針です。

## 資料の役割分担

| 資料 | 内容 | 所有 |
| --- | --- | --- |
| `AGENTS.md` | エージェント向けの決まりと検証コマンド | 共有部分はテンプレート、要約はアプリ |
| `GLOSSARY.md` | ドメイン用語 | アプリ |
| `docs/adr/template/` | テンプレートの設計判断（TADR） | テンプレート（派生アプリでは編集しない） |
| `docs/adr/NNNN-*.md` | アプリの設計判断（ADR） | アプリ |
| `docs/generated/` | Laravel Boost などが生成する手引き | 生成物（手で編集しない） |
