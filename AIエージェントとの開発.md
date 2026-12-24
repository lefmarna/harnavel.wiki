**日本語** | [[English|Working-with-AI-Agents]]

Claude Code、Codex、Antigravity 向けの設定がリポジトリに入っています。このページでは、エージェントに作業を任せるときの準備と、出力の品質を支えるハーネス（応答終了フックや同梱スキルなど）の仕組みを説明します。

## 使い始める

1. 作業用の worktree を作り、`mise run setup` を実行します（[[開発環境とコマンド]]）。
2. コンテナを起動したまま、その worktree でエージェントを起動します。
3. 作業を依頼します。エージェントは [`AGENTS.md`](https://github.com/lefmarna/harnavel/blob/main/AGENTS.md) を読み、開発の規則に従います。

コンテナが止まっていると、Laravel Boost も PHP の検査も動きません。

| エージェント | 設定の場所 |
| --- | --- |
| Claude Code | `.claude/`、`.mcp.json` |
| Codex | `.codex/`、`.agents/skills/` |
| Antigravity | `.agents/` |

[Laravel Boost](https://github.com/laravel/boost) の MCP サーバーも設定済みです。エージェントは、導入済みのバージョンに合った Laravel のドキュメントや DB の構造を調べられます。

## 応答終了フック

エージェントが応答を終えようとすると、`scripts/hooks/stop-verify.mjs` が変更を検査します。失敗があれば内容を返し、エージェントに直させます。

| 状況 | 実行すること |
| --- | --- |
| 未コミットの変更がある | 変更したファイルの自動修正、整形の確認、ドキュメントリンクのチェック |
| `.md` 以外にも変更がある | 上に加えて、Lint、型チェック、未使用のコードや依存関係のチェック、単体テスト、Larastan |
| 未コミットの変更か、マージ前のコミットがある | 規約のテストと、変更の影響を受ける Pest のテスト |

どれにも当てはまらなければ、何も実行せずに終わります。Larastan と Pest は、`app` コンテナが動いているときだけ実行します。

次の場合は、**検査が残ったまま応答が終わります。** 表示された内容を確認してください。Antigravity では何も表示されないので、`mise run verify:backend` と `pnpm check:hooks` で確かめます。

- 失敗を 3 回返しても直らなかった場合
- `app` コンテナが止まっていた場合。途中で 1 回しか知らせないことがあります
- 同じ worktree で別の Pest が動いていた場合

## 同梱のスキル

### 名前を挙げて依頼するもの

| スキル | 用途 |
| --- | --- |
| `project-docs-init` | 派生アプリの初期設定（[はじめに](https://github.com/lefmarna/harnavel/wiki/はじめに)） |
| `merge-template` | テンプレートの更新の取り込み（[テンプレート更新の取り込み](https://github.com/lefmarna/harnavel/wiki/テンプレート更新の取り込み)） |
| `runtime-investigate` | 稼働環境の調査（下の節） |
| `adr-compact` | 設計判断の記録の整理 |
| `prune-noise` | 不要なコメント、ドキュメント、テストの整理 |
| `absorb-from-apps` | 派生アプリの改善をテンプレートへ戻す（テンプレートで使う） |
| `update-laravel-packages` | Laravel と依存関係の更新（テンプレートで使う） |

Laravel、Inertia、Tailwind CSS、テストなどの実装ガイドは、関係する作業でエージェントが自動で読みます。

### 大きな機能を段階的に作る（`kiro-*`）

要件、設計、タスク、実装の順に、人が確認しながら進めるスキルです。小さな変更では使いません。

| 段階 | 依頼のしかた |
| --- | --- |
| 進め方を決める | `/kiro-discovery "作りたいもの"` |
| 仕様を作り始める | `/kiro-spec-init "機能の説明"` |
| 要件 | `/kiro-spec-requirements <feature>` |
| 設計 | `/kiro-spec-design <feature>` |
| タスク | `/kiro-spec-tasks <feature>` |
| 実装 | `/kiro-impl <feature>` |
| 進み具合を見る | `/kiro-spec-status <feature>` |

まとめて作る方法やレビューの設定は [docs/generated/specs.md](https://github.com/lefmarna/harnavel/blob/main/docs/generated/specs.md) にあります。

### 自分の環境に入れる汎用スキル（任意）

設計の相談や TDD のような汎用スキルは同梱していません。[mattpocock/skills](https://github.com/mattpocock/skills#installation-30-second-setup) の手順で、自分の環境に入れて使えます。

- **リポジトリの中には入れません。** `.agents/skills/` と `.claude/skills/` は、テンプレートと同じ内容に保つためです。
- プラグインとファイルの配置は、どちらか一方にします。両方入れると、同じスキルが重複します。

## 稼働環境を調べる

`runtime-investigate` スキルに「本番で 500 エラーが出ている」「cron は登録されているか」のように依頼します。エージェントは次の順に、必要な分だけ調べます。

1. 稼働中のリリースと `/up` のレスポンス
2. Cloudflare の設定
3. XServer のエラーログ
4. XServer のアクセスログ
5. cron の一覧

設定は変更しません。変更が必要なら、人が行う操作を報告して止まります。

Laravel のログは、この方法では読めません。500 エラーを調べるときは、Discord の通知か、レスポンスの `X-Request-Id` を渡してください。

### 準備

最初に一度だけ行います。

1. **GitHub**: `gh auth login` でログインします。
2. **XServer**: [XServer アカウント](https://secure.xserver.ne.jp/xapanel/login/xserver/)の「APIキー管理」でキーを発行します。権限は「**読み取り専用**」、対象はデプロイ先のサーバーだけにし、有効期限を付けます。
3. XServer の CLI を入れて、キーを登録します（Node.js 18 以上）。キーは対話で入力します。`--api-key` で渡すと、シェルの履歴に残ります。
   ```bash
   npm install -g xserver-cli
   xserver auth login
   xserver --format json server cron list
   ```
   最後のコマンドが cron の一覧を返せば成功です。
4. **Cloudflare**: `cf` を読み取り専用で使えるようにします（[動作確認チェックリスト](https://github.com/lefmarna/harnavel/wiki/動作確認チェックリスト#cf-を読み取り専用で使えるようにする)）。

### 権限を広げない

XServer の [API](https://www.xserver.ne.jp/manual/man_tool_api.php)、[CLI](https://www.xserver.ne.jp/manual/man_tool_cli.php)、[MCP サーバー](https://www.xserver.ne.jp/manual/man_tool_mcp.php) は、サーバーの設定も変えられます。

- エージェントには、読み取り専用の権限だけを渡します。安全を守っているのは、この権限の範囲です（[TADR-0010](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0010-runtime-investigation.md)）。
- デプロイは `delivery` に任せます。XServer の公式スキルや MCP サーバーで直接ファイルを置くと、デプロイ前の検証を通りません。

## スキルや指針の効果を測る

`scripts/eval-skill.ts` は、スキルや指針がある場合とない場合で、同じ課題をエージェントに解かせて比べます。Claude Code を何度も実行するので、**費用がかかります。** 既定では「あり」と「なし」を 3 回ずつ試し、1 回の上限は 10 ドルです。

```bash
node scripts/eval-skill.ts <対象> <課題> [回数]
```

比べる内容は、先にコミットしておきます。対象と課題の書き方は、[スクリプトの先頭](https://github.com/lefmarna/harnavel/blob/main/scripts/eval-skill.ts)にあります。

## ドキュメントの役割

| ドキュメント | 内容 | 派生アプリでの扱い |
| --- | --- | --- |
| `AGENTS.md` | エージェント向けの規則 | アプリの要約だけ書き換える |
| `GLOSSARY.md` | 用語の定義 | アプリの用語を書く |
| `docs/adr/NNNN-*.md` | アプリの設計判断 | アプリで書く |
| `docs/adr/template/` | テンプレートの設計判断（TADR） | 編集しない |
| `docs/generated/` | 生成された指針 | 編集しない |

---

← [[同梱機能とカスタマイズ]] · [[テストと品質チェック]] →
