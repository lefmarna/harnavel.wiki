**日本語** | [[English|Harnavel-Guide]]

# Harnavel ガイド

Harnavel（ハーナベル）は、Laravel 13 と Inertia React のアプリを AI エージェントと開発し、低コストで運用するためのテンプレートです。手元の開発環境、自動検査、Cloudflare と XServer へのデプロイを一式で備えています。

テンプレートから作ったアプリを、このガイドでは**派生アプリ**と呼びます。派生アプリは、作ったあともテンプレートの改善を取り込めます。

## 目的から探す

| やりたいこと | 読むページ |
| --- | --- |
| 手元で動かす、派生アプリを作る | [はじめに](https://github.com/lefmarna/harnavel/wiki/はじめに) |
| 全体の仕組み、セキュリティ、費用を知る | [設計思想とアーキテクチャ](https://github.com/lefmarna/harnavel/wiki/設計思想とアーキテクチャ) |
| worktree で並行開発する、コマンドを調べる | [開発環境とコマンド](https://github.com/lefmarna/harnavel/wiki/開発環境とコマンド) |
| 最初から入っている機能と、差し替える場所を知る | [同梱機能とカスタマイズ](https://github.com/lefmarna/harnavel/wiki/同梱機能とカスタマイズ) |
| AI エージェントに任せる | [AIエージェントとの開発](https://github.com/lefmarna/harnavel/wiki/AIエージェントとの開発) |
| テストと CI を知る | [テストと品質チェック](https://github.com/lefmarna/harnavel/wiki/テストと品質チェック) |
| 初めてデプロイする | [Cloudflareのセットアップ](https://github.com/lefmarna/harnavel/wiki/Cloudflareのセットアップ) → [デプロイと運用](https://github.com/lefmarna/harnavel/wiki/デプロイと運用) → [動作確認チェックリスト](https://github.com/lefmarna/harnavel/wiki/動作確認チェックリスト) |
| テンプレートの更新を取り込む | [テンプレート更新の取り込み](https://github.com/lefmarna/harnavel/wiki/テンプレート更新の取り込み) |
| エラーを直す | [トラブルシューティング](https://github.com/lefmarna/harnavel/wiki/トラブルシューティング) |

## 特長

- **ハーネスエンジニアリングで AI との開発を支える**: プロンプトだけに頼らず、開発環境や自動検査の仕組み（ハーネス）で AI エージェントの出力品質を保つ設計です。AI の出力は毎回ばらつくため、守らせたいルールを、同じ入力なら必ず同じ結果を返す決定論的な検証に置き換えています。エージェントが作業を終えようとすると、応答終了フックが静的解析や独自ルール、テストを自動で実行し、失敗があればエージェント自身に直させます。重要なロジックは、テストがバグを見逃さないかをミューテーションテストでも確かめます。だから、安心して実装を任せられます。バグがないことは保証しないので、人のレビューと併用します。
- **複数のアプリを 1 契約で動かせる**: 月額 1,000 円前後の XServer 1 契約と Cloudflare の無料プランで運用できます。
- **共有ホスティングでも多層で守る**: Cloudflare、Web サーバー、Laravel のそれぞれに防御があります。
- **SSR なしで SEO に対応する**: ページごとのメタ情報を、サーバーが最初の HTML に出力します。
- **稼働環境もエージェントで調べられる**: 読み取り専用の権限で、XServer のログと Cloudflare の設定を確認できます。

## 向いていない場合

- キューワーカー、SSR、WebSocket など、常駐プロセスが必要なアプリ
- 互換性や長期の安定性の保証が必要な場合（作者個人の開発基盤として、随時変わります）

---

[[はじめに]] →
