**日本語** | [[English|Harnavel-Guide]]

# Harnavel ガイド

Harnavel（ハーナベル）は、AI エージェントと人間が協調して高品質なアプリケーションを継続的に生産するための、Laravel 13 + Inertia React 基盤テンプレートです。認証・設定画面・品質検証・デプロイワークフロー・AI エージェント用の**ハーネス（Harness）**を統合した**ソフトウェアファクトリー（Software Factory）**として整備されており、その状態から自分のアプリ（**派生アプリ**）を作り始められます。

このガイドでは、Harnavel の設計思想とレイヤー構成、ローカルでの起動と派生アプリの作成、AI エージェントとの開発フロー、Cloudflare + XServer での本番運用、テンプレートとの継続的な改善循環までを説明します。

## 設計思想と特徴

Harnavel は初期コードをコピーして終わるひな形ではなく、開発体験・品質担保・本番運用・AI エージェント活用を一体で設計した共通基盤です。AI エージェントの自律性を高めつつ品質のばらつきを抑えるため、口頭やプロンプトの約束に頼らず、**決定論的な検査と環境分離をリポジトリ自体に組み込む**方針を採っています。

- **worktree 分離と統一された内ループ基盤**: Docker と `mise` でローカル環境とコマンド体系を統一し、Orca（または `git worktree`）でタスクごとにコンテナ・DB・ポートを分離します。さらに `laravel/pao` によるエージェント向け要約出力や排他ロック付きテスト実行を備え、複数のタスクや AI エージェントを並行稼働させても低ノイズかつ無干渉に高速なフィードバックを得られます。
- **AI エージェント向けのハーネス（Harness Engineering）**: `AGENTS.md`、`GLOSSARY.md`、Template ADR、Laravel Boost MCP、共有スキル、Kiro 仕様駆動開発、応答終了時の自動検証フック（`stop-verify.mjs`）をリポジトリに組み込んでいます。コードだけでは伝わらない設計判断や制約を最小限のコンテキストに整理し、Claude Code / Codex / Antigravity が一貫した規律で作業できる環境を提供します。
- **文章の規約を機械的な検査へ（多層的な品質担保）**: 振る舞いの変更は失敗するテストから始め、永続的な仕様だけを残します。層の依存関係や共有ホスティング制約はアーキテクチャテストと契約テストで、ログ指針やリポジトリ境界は PHPStan `level: max` の独自ルールで、テストの実効性はミューテーションテストで検証します。
- **Cloudflare + XServer の現実的なインフラ構成**: 常駐プロセスや SSR を必要としない共有ホスティング向けの構成に、Cloudflare（Free / Zero Trust Free）の CDN・WAF・DDoS 保護・Access を前段配置します。オリジン保護とユーザー認証を分離し、GitHub Actions の `delivery` が設定を事前検証したうえで配備します（XServer の利用料とドメイン費用は別途かかります）。
- **ソフトウェアファクトリー自体を育てる循環設計**: 共有・混在・アプリ固有の 3 区分で責務を分離しているため、テンプレートで行った Laravel・CI・ハーネスの改善を派生アプリへ取り込み（`merge-template`）、派生アプリで育った汎用改善をテンプレートへ還元（`absorb-from-apps`）できます。

## レイヤー構成（ソフトウェアファクトリーの全体像）

Harnavel は、変更を生む**内ループ**、リリースと稼働を守る**外ループ**、それらをエージェントとつなぐ**ハーネス**、そして基盤自体を進化させる**テンプレート循環**の 4 層で成り立っています。

| レイヤー | 役割 | Harnavel の主な実体 | 詳しく見る |
| --- | --- | --- | --- |
| **内ループ（Inner Loop）** | ローカル実装・エージェント実行時の高速で決定論的なフィードバック | worktree 別 Docker・DB 分離、`mise` タスク、失敗するテスト起点の Pest / Playwright / Node 単体テスト、PHPStan `level: max` ＋独自ルール、Vite+（Oxlint / Oxfmt）、変更クラス限定のミューテーションテスト、`laravel/pao` 低ノイズ出力、応答終了フック（`stop-verify.mjs`）、Git コミット前フック | [開発環境とコマンド](https://github.com/lefmarna/harnavel/wiki/開発環境とコマンド) · [テストと品質チェック](https://github.com/lefmarna/harnavel/wiki/テストと品質チェック) |
| **ハーネス（Harness）** | AI エージェントの判断と検証をプロンプト任せにしない規律基盤 | 最小限のコンテキスト（`AGENTS.md`・`GLOSSARY.md`・`docs/`・TADR・不要項目を除外した `docs/generated/boost.md`）、Laravel Boost MCP、共有スキル、Kiro 仕様駆動開発（既定で独立レビュー付き）、Codex サブエージェント、A/B スキル評価（`scripts/eval-skill.ts`） | [AIエージェントとの開発](https://github.com/lefmarna/harnavel/wiki/AIエージェントとの開発) |
| **外ループ（Outer Loop）** | PR 検証・安全配備・脆弱性修復・稼働観測の継続的品質保証 | GitHub Actions（`quality`・3 並列 `mutation`・`delivery`・`security` / `security-fix`・`branch-cleanup`）、任意の CircleCI + GCS OIDC オフロード、Cloudflare 事前検証付き XServer 配備、Mend Renovate、Discord 通知・`request_id` ログ・`runtime-investigate` | [テストと品質チェック](https://github.com/lefmarna/harnavel/wiki/テストと品質チェック) · [デプロイと運用](https://github.com/lefmarna/harnavel/wiki/デプロイと運用) |
| **テンプレート進化ループ** | テンプレートと複数派生アプリ間で共通基盤とハーネスを双方向に強化 | 3 区分オーナーシップ（TADR-0003）、`project-docs-init`、`merge-template`、`absorb-from-apps`（`inventory.mjs` による差分自動棚卸し）、`update-laravel-packages` | [テンプレート更新の取り込み](https://github.com/lefmarna/harnavel/wiki/テンプレート更新の取り込み) |

## システム全体像

![Harnavel システム全体構成図](images/system-architecture-ja.png)

- **標準構成（実線）**: GitHub Actions が品質検査と事前検証を行ったうえで XServer へ配備し、本番・開発の Web トラフィックはすべて Cloudflare（Free / Zero Trust Free）を経由します。ローカル開発環境（Docker・worktree・Orca・AI ハーネス）の詳細は [[開発環境とコマンド]] の構成図を参照してください。
- **CI オフロード（任意・破線）**: CircleCI の PR トリガーと GCS（Google Cloud Storage）の権限を先に構成したうえで、最後に Actions 変数（`E2E_RECORD_BUCKET` / `GCP_WORKLOAD_IDENTITY_PROVIDER`）を設定すると、PR の E2E とミューテーションテストが CircleCI へ切り替わります（先に `E2E_RECORD_BUCKET` を設定すると、代替先がないまま GitHub Actions 側の PR E2E と `main` PR のミューテーションテストが無効になります）。CircleCI が E2E 合格済みの Git ツリーを OIDC 経由で GCS に記録し、`delivery` がその記録を照合して再テストを省きます。未記録時は `delivery` がマージ後に GitHub Actions 上で E2E をフォールバック実行します（ミューテーションテストは実行しません。詳細は [[テストと品質チェック]]）。
- **外部連携（任意・破線）**: 必要に応じて Google Cloud（Google ログイン OAuth）、Discord（エラー通知）、Google Analytics / AdSense を環境変数で有効化できます（[[同梱機能とカスタマイズ]]）。

## 向いていない場合

- キューワーカー、SSR、WebSocket など**常駐プロセスが必要**なアプリ
- **互換性や安定性の保証**が必要な場合（作者個人の開発基盤として随時更新されます）

## 最初から入っているもの

| 分野 | 内容 |
| --- | --- |
| 認証 | 登録、ログイン、パスワード再設定、メール認証、パスキー（Fortify + `@laravel/passkeys`）、Google ログイン・連携 |
| 設定画面 | プロフィール・メールアドレス変更、パスワード、パスキー管理、他端末のログアウト、外観（ライト / ダーク） |
| セキュリティ | CSP などのセキュリティヘッダー、専用リミッターを含むレート制限、セッション失効による乗っ取り対策、Cloudflare 経由のみを受け付けるオリジン保護 |
| 公開サイト向け | サーバー生成の SEO メタ・OGP・構造化データ、Google Analytics / AdSense の組み込み口、エラー画面、Discord エラー通知 |
| 開発環境（内ループ基盤） | Docker（Nginx / PHP / MariaDB / Mailpit）、`mise` タスク、worktree ごとに分離された DB・ポート、排他ロック付きテスト実行 |
| 品質検査（内ループ / 外ループ） | Pest（機能・アーキテクチャ・契約・ミューテーション）、Playwright（アクセシビリティ含む）、Larastan `level: max` ＋独自ルール、Pint、Vite+（Oxlint / Oxfmt）、TypeScript、`actionlint` / `shellcheck`、配備契約テスト、コミット前フック |
| CI / デプロイ（外ループ） | GitHub Actions（`quality`・3 並列 `mutation`・Cloudflare 事前検証付き `delivery`・`security` / `security-fix`・`branch-cleanup`）、任意の CircleCI + GCS オフロード、Mend Renovate |
| AI エージェント（ハーネス） | `AGENTS.md`、共有スキル群、Laravel Boost MCP、`laravel/pao` 要約出力、応答終了時の自動検証フック（影響範囲 Pest・差し戻し上限付き）、Kiro 仕様駆動開発、スキル評価ハーネス（`eval-skill.ts`）、ADR |

## ガイドの読み方

初めて使う場合は上から順に進めると、内ループの構築から本番運用・テンプレート循環まで迷わず到達できます。

1. [[はじめに]] — ローカルで動かし、派生アプリの初期設定を済ませる
2. [[開発環境とコマンド]] — 内ループの実行基盤（Orca / worktree 並行開発、ポート設計、日々のコマンド、コミット前フック）
3. [[同梱機能とカスタマイズ]] — 同梱機能の一覧、機械的に守られる設計前提、派生アプリで差し替える範囲
4. [[AIエージェントとの開発]] — ハーネスと内ループ自動検証の仕組み、スキル、MCP、仕様駆動開発、スキル評価
5. [[テストと品質チェック]] — 内ループから外ループまでの品質ゲート、独自 PHPStan ルール、ミューテーションテスト、CI ワークフロー
6. [[Cloudflareのセットアップ]] — Cloudflare + XServer の構成理由と事前設定手順
7. [[デプロイと運用]] — 外ループの配備ゲート、XServer 初回準備、初回 push・デプロイ、日々の運用観測
8. [[動作確認チェックリスト]] — 自動検証では届かない設定を含め、デプロイ後や変更後に動作と安全性を検証する手順
9. [[テンプレート更新の取り込み]] — 3 区分の責務分離、テンプレート更新の取り込み、汎用改善の還元
10. [[トラブルシューティング]] — 開発環境・ハーネス・テスト・デプロイ・Cloudflare・SSL のエラーと対処

## リポジトリ内ドキュメントとの関係

- **このガイド**: 利用者向けに、設計の全体像・導入手順・運用方法をまとめています。
- **リポジトリの [`docs/`](https://github.com/lefmarna/harnavel/tree/main/docs) と [`AGENTS.md`](https://github.com/lefmarna/harnavel/blob/main/AGENTS.md)**: 設計判断の根拠（Template ADR）や運用上の前提を記録した英語の正本資料で、AI エージェントも参照し、派生アプリに引き継がれます。

細かなトレードオフや実装前提は該当資料へリンクし、重複記述を避けています。このガイドは `main` ブランチに基づいており、食い違いがある場合はリポジトリのコードと資料が正本です。

---

[[はじめに]] →
