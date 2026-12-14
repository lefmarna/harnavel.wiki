**日本語** | [[English|Cloudflare-Setup]]

このページでは、初回デプロイの直前までに完了すべき Cloudflare（Free / Zero Trust Free）と XServer 側の設定手順を説明します。完了後は [[デプロイと運用]] で XServer のサーバー準備と初回デプロイを行い、[[動作確認チェックリスト]] で動作と安全性を検証します。

設計根拠と `delivery` の前提条件は [docs/infrastructure.md](https://github.com/lefmarna/harnavel/blob/main/docs/infrastructure.md) と [TADR-0019](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0019-cloudflare-in-front-of-xserver.md)、コストとセキュリティ全体像は [[設計思想とアーキテクチャ]] を参照してください。

## 構成の前提

![Cloudflare + XServer の通信経路・認証・オリジン保護](images/cloudflare-xserver-ja.png)

| 環境 | Cloudflare Proxy | オリジン保護 | Cloudflare Access |
| --- | --- | --- | --- |
| Local | 使わない | 使わない | 使わない |
| Develop | 必須 | 必須 | 必須 |
| Production（公開前） | 必須 | 必須 | 任意 |
| Production（一般公開後） | 必須 | 必須 | 原則使わない |

- **Cloudflare Proxy**: Web 用の DNS レコードは SSL 発行・更新を含め常に Proxied を維持します。
- **オリジン保護**: Cloudflare が HTTPS リクエストにだけ秘密ヘッダーを付与し、XServer の Apache（`.htaccess`）がその SHA-1 を照合して直接アクセスを 403 で拒否します。
- **Cloudflare Access**: Develop（および公開前の Production）への人間アクセスを Cloudflare アカウントで認証します。オリジン保護と分離しているため、共有ホスティングのまま Basic 認証を使わずに分離運用できます。
- **費用**: Cloudflare Free ＋ Zero Trust Free（最大 50 ユーザー、超過時は自動課金せずブロック）のみで追加費用はかかりません（初回有効化時に支払い情報入力を求められる場合がありますが課金はされません）。XServer の契約料と、XServer の独自ドメイン永久無料特典の対象外となるドメインの費用は別途かかります（XServer 側の料金内で使える機能は [[設計思想とアーキテクチャ]] を参照）。

### このページで使う例

Production は `example.com`（別ホスト `www.example.com` は `example.com` へ転送）、Develop は `dev.example.com`、メールは `mail.example.com`、アプリ名は `my-app`、利用者メールは `alice@example.com`、XServer の IP は `203.0.113.10` として説明します。すべて自身の値に読み替えてください。

## 作業の順序

Develop から構築し、Develop の初回デプロイと [[動作確認チェックリスト]] を終えてから Production について環境ごとの手順を繰り返します。`main` のみで運用する場合は Develop 固有の作業を省きます。

| 手順 | 内容 | 対象 |
| --- | --- | --- |
| 1 | アカウント・Zero Trust・GitHub Environments の前提を整える | 一度だけ |
| 2 | XServer にドメインを設定し、キャッシュを切る | 環境ごと |
| 3 | Cloudflare にドメインを追加し、DNS レコードを整える | ゾーン（レコードは環境ごと） |
| 4 | SSL/TLS を設定する | ゾーン |
| 5 | ネームサーバーを Cloudflare に切り替える | ゾーン |
| 6 | XServer の無料独自SSL を DNS 認証で発行する | 環境ごと |
| 7 | オリジン保護を設定する | 環境ごと |
| 8 | Cloudflare Access を設定する | Develop（公開前の Production は任意） |
| 9 | ACME 認証用の例外を作る | Access で守るホストごと |
| 10 | WAF・ボット・キャッシュ・訪問者 IP を設定する | ゾーン |
| 11 | DNSSEC を有効にする（任意） | ゾーン |
| — | XServer 準備・GitHub Secrets・初回 push とデプロイ | [デプロイと運用](https://github.com/lefmarna/harnavel/wiki/デプロイと運用) |
| — | 動作確認 | [動作確認チェックリスト](https://github.com/lefmarna/harnavel/wiki/動作確認チェックリスト) |

> **設定順序の制約**: SSL/TLS 暗号化モードと Web レコードの Proxied はネームサーバー切り替え**前**に設定します。Access の Self-hosted アプリはゾーンが **Active** になってから作成するため、手順 8・9 は切り替え後に行い、初回デプロイはそのあとで実行します。

> **既存のサイトを移行する場合**:
> - **既存の非公開サイト**: ゾーンが Active になってから手順 8（Access）と初回デプロイ（オリジン保護）がそろうまでの露出を防ぐため、ネームサーバー切り替え**前**に既存のアクセス制限を維持するか、[[デプロイと運用]] の「デプロイ先を閉じる」でオリジンを遮断しておきます。
> - **公開中の Production**: 有効な XServer 無料独自SSL が既にあれば手順 6 は不要です。Universal SSL は Active 後 15 分〜24 時間で発行されるため、低トラフィック時間帯に切り替えます。

## 1. アカウントとリポジトリの前提を整える

1. **XServer と独自ドメイン**: ネームサーバーを変更できる独自ドメインを用意し（レジストラ移管は不要）、既存の DNSSEC が設定されていないか確認します。出力がある場合は手順 5 の DNSSEC 無効化に従います。
   ```bash
   dig +short DS example.com
   ```
2. **Cloudflare アカウントと 2FA**: アカウントを作成し、**2 要素認証（2FA）を有効化**します（DNS・秘密値・Access 管理と Develop ログインの両方に使うため必須）。複数人で運用する場合は **Members** から最小権限で招待します（Develop の閲覧のみの人も Access ポリシーの条件を満たすため `Minimal Account Access` で招待が必要。ゾーンのルールを閲覧できるロールはオリジン保護の秘密値も読めるため権限は最小限にし、「2FA Enforcement」を有効化します）。
3. **Zero Trust Free の有効化**: ダッシュボードの **Zero Trust** から Free プランを有効化します。初期設定のチーム名（`https://<チーム名>.cloudflareaccess.com/`）は、**`delivery` の事前検証が英小文字・数字・ハイフン（`[a-z0-9-]+`）として検証する**ため、その形式で指定し秘匿すべき内部名を含めないでください。
4. **GitHub Environments の作成**: 空の GitHub リポジトリの **Settings > Environments** で `Develop` と `Production` を作成します（Secrets は手順 7・8 および [[デプロイと運用]] で登録。**まだ push しません**）。
   - GitHub Free で Environments を使えるのは公開リポジトリのみです。非公開リポジトリで利用する場合は GitHub の有料プランが必要です。

## 2. XServer にドメインを設定する

### 2-1. ドメインとサブドメインを追加する

サーバーパネルの「ドメイン設定」「サブドメイン設定」で次を追加します。他社ネームサーバー利用時の「NS相違」表示は正常です。

1. `example.com` を追加する際、**「無料独自SSLを利用する」のチェックを外します**（SSL は手順 6 で DNS 認証により発行）。
2. サブドメイン `dev` をドキュメントルート `example.com/public_html/dev.example.com` で追加し、同じく「無料独自SSLを利用する」のチェックを外します。
3. 反映を待ちます（公式目安: ドメインは数時間〜最大 24 時間、サブドメインは半日程度）。

- **第一階層サブドメインの制約**: Cloudflare Free の Universal SSL は apex（`example.com`）と第一階層サブドメイン（`www.example.com`、`dev.example.com`）のみ対象です。`a.dev.example.com` のような深い階層は使えません。

### 2-2. XServer のキャッシュを切る（順序厳守）

`example.com` と `dev.example.com` のそれぞれについて、**必ず次の順序で** OFF にします。

| 順 | サーバーパネルの画面 | 設定 |
| --- | --- | --- |
| 1 | 「サーバーキャッシュ設定」 | OFF |
| 2 | 「Xアクセラレータ」 | OFF |
| 3 | 「ブラウザキャッシュ設定」 | OFF |

- **サーバーキャッシュと Xアクセラレータ**: `.htaccess` によるアクセス制限を経ずに応答を返しうるため、オリジン保護を有効にするには両方とも必須で OFF にします（サーバーキャッシュを ON にすると Xアクセラレータも ON になるため、サーバーキャッシュから先に OFF にします）。Harnavel の `.htaccess` には `SetEnvIf Request_URI ".*" Ngx_Cache_NoCacheMode` が含まれ、デプロイ後も無効状態を維持します。
- **ブラウザキャッシュ設定**: ON のままだとハッシュの付かない静的ファイル（favicon、OGP 画像等）まで最長 7 日キャッシュされるため OFF にし、キャッシュ制御をアプリと Cloudflare に任せます。

### 2-3. Cloudflare に移す値を控える

サーバーパネルで次の値を控えます。

- **XServer の IP アドレス**: 「DNSレコード設定」の `example.com` の A レコード。
- **メール用 DNS レコード**（XServer のメールを使う場合）: 「DNSレコード設定」の MX（優先度含む）と SPF の TXT（`v=spf1…`）、「DKIM設定」で ON にした TXT レコード名と値、「DMARC設定」で生成される `_dmarc` の TXT レコード（初期はポリシー「何もしない」推奨。レポート通知先は DNS で公開されます）。

## 3. Cloudflare にドメインを追加する

切り替え前に現行 DNS のレコード一覧を保存し、主要レコードを `dig` でも控えます。

```bash
dig +noall +answer example.com A example.com AAAA example.com MX example.com TXT \
  www.example.com A dev.example.com A mail.example.com A _dmarc.example.com TXT
```

**Domains > Onboard a domain** から apex（`example.com`）を **Free** プランで追加し、**DNS Records** を次の構成にそろえます。

| Type | Name | Content | Proxy status | TTL | 用途 |
| --- | --- | --- | --- | --- | --- |
| A | `example.com`（`@`） | XServer の IP アドレス | Proxied | Auto | Production |
| A | `www` | XServer の IP アドレス | Proxied | Auto | Production の別ホスト |
| A | `dev` | XServer の IP アドレス | Proxied | Auto | Develop |
| A | `mail` | XServer の IP アドレス | DNS only | Auto | メール（MX の参照先） |
| MX | `example.com`（`@`） | `mail.example.com`（XServer と同じ優先度） | DNS only | Auto | メール受信 |
| TXT | `example.com`（`@`） | XServer の SPF 値（`v=spf1…`） | DNS only | Auto | SPF |
| TXT | 「DKIM設定一覧」の名前 | 表示された値 | DNS only | Auto | DKIM |
| TXT | `_dmarc` | 「DMARC設定」の値 | DNS only | Auto | DMARC |

- **Web 用レコードは常に Proxied**: SSL 発行・更新を含め DNS only に変更しません。
- **AAAA レコードは作らない**: XServer の IPv6 配信に対応していることを確認できていません。
- **メール用レコードは DNS only**: Cloudflare Proxy は Web 通信のみ中継するため、MX が Proxied ホストを指すとメールが届きません（メールを使わない場合は不要）。使わないワイルドカード `*` 等は削除します。
- DNS only レコードからオリジン IP が判明する前提のため、直接アクセス遮断は手順 7 のオリジン保護で担保します。

割り当てられた 2 つのネームサーバーを控え、**切り替えは手順 4 のあと**に行います。

## 4. SSL/TLS を設定する

訪問者〜Cloudflare（Universal SSL）と Cloudflare〜XServer（XServer 無料独自SSL）の 2 区間とも HTTPS で暗号化します。

| 設定 | 画面 | 値 |
| --- | --- | --- |
| SSL/TLS encryption mode | **SSL/TLS > Overview** | **Custom SSL/TLS** → **Full (strict)** |
| Always Use HTTPS | **SSL/TLS > Edge Certificates** | On |
| Universal SSL | **SSL/TLS > Edge Certificates** | 有効のまま（Free で自動有効） |
| 暗号化モードを変えるルール | **Rules > Overview** | 作成しない |

- **Full (strict) 固定の理由**: Flexible は Cloudflare〜XServer 間が平文 HTTP になり、Full は証明書を検証しないため、どちらも秘密ヘッダーを安全に送れません。「Automatic SSL/TLS」ではなく「Custom SSL/TLS」で固定し、Configuration Rules 等で上書きしません。
- **Always Use HTTPS の理由**: 秘密ヘッダーは HTTPS 要求にしか付与しないため、平文 HTTP のままオリジンへ届くとリダイレクト前に 403 で拒否されます。
- 新規環境では手順 6 まで 526 等になりますが正常です。Proxy を DNS only にしたりモードを緩めたりしないでください。

## 5. ネームサーバーを Cloudflare に切り替える

> **既存の非公開サイトを移行する場合**: 切り替え前に既存のアクセス制限を維持するか、[[デプロイと運用]] の「デプロイ先を閉じる」でオリジンを遮断しておいてください。

- **既存の DNSSEC が有効な場合**: 手順 1 の `dig +short DS example.com` が値を返した場合は、先にドメイン登録会社で DNSSEC を無効化（DS レコード削除）し、TTL 経過後（多くは 24〜48 時間）に `dig +short DS example.com` が空になってから切り替えます（DS を残すと名前解決が失敗します）。

1. ドメイン登録会社で、ネームサーバーをゾーンの **Overview** に表示された 2 つの Cloudflare ネームサーバーだけに置き換えます。
2. 反映を待ち（最大 24 時間）、**Domains** が **Active** になり `dig +short NS example.com` がその 2 つだけを返すこと、および **SSL/TLS > Edge Certificates** で Universal SSL が有効になったこと（Active 後 15 分〜24 時間）を確認します。

## 6. XServer の無料独自SSL を DNS 認証で発行する

Proxy を有効にしたまま、XServer の「他社ネームサーバーでのDNS認証」でオリジン証明書を発行します（Develop `dev.example.com` → Production `example.com` の順）。

1. XServer「SSL設定」で対象ドメイン／サブドメインの「ON」を選び、認証方法に**「他社ネームサーバーでのDNS認証」**を選択します。
2. 表示される認証用 DNS レコードを、**複数ある場合はすべて** Cloudflare の **DNS Records** に追加します（Proxy status は CNAME を含め **DNS only**、TTL Auto。ゾーン名 `example.com` の二重付与に注意）。
3. Cloudflare 権威 DNS と公開リゾルバーの両方から引けることを確認します。
   ```bash
   ns=$(dig +short NS example.com | head -1)
   dig +short <種類> <名前> "@$ns"
   dig +short <種類> <名前> @1.1.1.1
   ```
4. XServer 側で「ONにする」を実行し、「SSL設定」で ON になるのを確認します（反映に最大 1 時間程度）。
5. オリジン証明書と Full (strict) 接続を確認します（Production は `www.example.com` も確認）。
   ```bash
   ORIGIN_IP=203.0.113.10
   HOST=dev.example.com
   openssl s_client -connect "$ORIGIN_IP:443" -servername "$HOST" </dev/null 2>/dev/null \
     | openssl x509 -noout -text | grep -E 'Subject:|Issuer:|Not (Before|After)|DNS:'
   curl -sS -o /dev/null -w '%{http_code}\n' --resolve "$HOST:443:$ORIGIN_IP" "https://$HOST/"
   curl -sS -o /dev/null -D - "https://$HOST/" | grep -iE '^(HTTP/|cf-cache-status:)'
   ```
   期待する結果: 証明書 `DNS:` に `$HOST` が含まれ `Not After` が未来日、1 つ目の `curl` が TLS エラーなし、2 つ目が `52x` 以外かつ `cf-cache-status: DYNAMIC` または `BYPASS`。

認証用レコードは認証後も残し、次回 DNS 認証時に新しい値へ置き換えます（失敗時は [[トラブルシューティング]]）。

## 7. オリジン保護を設定する

Develop と Production で**必ず別の秘密値**を生成します（64 文字。Transform Rule と GitHub Secrets の 2 か所以外に残しません）。

```bash
openssl rand -hex 32
```

1. **Request Header Transform Rule を作成**: **Rules > Overview > Create rule > Request Header Transform Rule** で環境ごとに 1 つ作成して Deploy します（Free プラン上限 10 個のうち環境ごとに 1 個使用）。

   | 項目 | Develop | Production |
   | --- | --- | --- |
   | Rule name | `add-origin-secret-develop` | `add-origin-secret-production` |
   | Expression（Expression Editor） | `(http.host eq "dev.example.com" and ssl)` | `(http.host in {"example.com" "www.example.com"} and ssl)` |
   | Modify request header | Set static | Set static |
   | Header name | `X-Cloudflare-Proxy-Secret` | `X-Cloudflare-Proxy-Secret` |
   | Value | Develop の秘密値 | Production の秘密値 |

   - Production には `www.example.com` も含めます（`www` もオリジンで `example.com` へ 301 転送されるため）。`and ssl` は HTTPS のみに付与、`Set static` はクライアント偽装を上書きします。
2. **GitHub Secrets へ登録**: 対象 Environment の `CLOUDFLARE_PROXY_SECRET` に同じ値を登録します。

- `delivery` が秘密値の SHA-1 を `.htaccess*` と `public/index.php` の `{CLOUDFLARE_PROXY_SECRET_SHA1}` へ自動埋め込みます（Laravel `.env` には記載しません）。**オリジン保護は初回デプロイで新しい `.htaccess` が配置された時点で有効になります。**
- ACME 認証パス（`/.well-known/acme-challenge/`）のみ照合対象外です。オリジン側では Access JWT を検証しないため、**Develop の秘密値が漏えいすると Access を迂回されます**（緊急遮断とローテーション手順は [[デプロイと運用]]）。

## 8. Cloudflare Access を設定する

Develop では必須、公開前の Production では任意です（一般公開中の Production では原則使用しません）。

1. **Identity Provider と組織設定を確認**:
   - **Zero Trust > Integrations > Identity providers** で `Cloudflare` があり **Restrict to account members** が **On** であることを確認（未登録なら追加）。
   - **Zero Trust > Access controls > Access settings** で **Return 401 response for non-browser traffic** が **Off** であることを確認（表示される場合）。
2. **デプロイ用 Service Token を作成**:
   - **Zero Trust > Access controls > Service credentials > Service Tokens** で `my-app-develop-delivery` を生成し、直後に表示される **Client ID** と **Client Secret** を GitHub の `Develop` Environment secrets（`CLOUDFLARE_ACCESS_CLIENT_ID` / `CLOUDFLARE_ACCESS_CLIENT_SECRET`）へ登録します（Proxy Secret と混同・流用しないでください）。
   - 期限切れ防止のため、アカウントの **Notifications** で「Expiring Access Service Token」通知を有効化します。
3. **ポリシーを 3 つ作成**（**Zero Trust > Access controls > Policies**、Session duration は既定）:

   | Policy name | Action | Include | Require |
   | --- | --- | --- | --- |
   | `my-app-develop-allow` | Allow | Emails: `alice@example.com`, `bob@example.com` | Cloudflare Account Member（アカウント ID 空欄＝自アカウント） |
   | `my-app-develop-delivery` | Service Auth | Service Token: `my-app-develop-delivery` | なし |
   | `acme-challenge-bypass` | Bypass | Everyone | なし |

   - Include は OR、Require は AND です。メールを Include・アカウントメンバーを Require にすることで「許可アドレス **かつ** 自アカウントメンバー」のみを通します（`acme-challenge-bypass` は Develop と公開前 Production で共有可能）。
4. **ホスト全体のアプリケーションを作成**（**Zero Trust > Access controls > Applications > Create new application > Self-hosted and private**）:

   | 項目 | 値 |
   | --- | --- |
   | Application name | `my-app-develop` |
   | Session Duration | 24 hours（既定。短縮で厳格化） |
   | Public hostname | Subdomain: `dev`、Domain: `example.com`、**Path: 空欄** |
   | Access policies | `my-app-develop-allow`、`my-app-develop-delivery` |
   | Identity providers | `Cloudflare` のみ選択 |
   | Apply instant authentication | On |
   | 401 Response for Service Auth policies（Additional settings） | **Off** |

   作成後に「Edit」を開き、**Advanced settings > Managed OAuth** が **Off** であることを確認します。
   - **Path 空欄の理由**: `/up` や静的ファイルを含むホスト全体を保護するためです（`/up` は Bypass せず Service Token で検証）。
   - **3 つの 401 系設定をすべて Off に保つ理由**（Return 401 response for non-browser traffic / 401 Response for Service Auth policies / Managed OAuth）: `delivery` は未認証要求が Access ログインへリダイレクトされることを検証するため、401 を返すとデプロイが停止します。
5. **公開前の Production を保護する場合**: Production 用の名前（`my-app-production-delivery` / `my-app-production-allow` / `my-app-production`）で同様に作成し、Public hostname に `example.com` と `www.example.com`（両方とも Path 空欄）を指定します（一般公開への切り替え手順は [[デプロイと運用]]）。

## 9. ACME 認証用の例外を作る

XServer 無料独自SSL の通常自動更新（ACME HTTP-01）を通すため、Access 保護下のホストに `/.well-known/acme-challenge/*` だけを Bypass する専用アプリケーションを追加します（一般公開 Production では不要）。

**Zero Trust > Access controls > Applications > Create new application > Self-hosted and private**:

| 項目 | Develop | 公開前の Production |
| --- | --- | --- |
| Application name | `my-app-develop-acme-challenge` | `my-app-production-acme-challenge` |
| Public hostname | `dev.example.com` | `example.com`、`www.example.com` |
| Path | `.well-known/acme-challenge/*` | 同左 |
| Access policies | `acme-challenge-bypass`（Bypass、Include: Everyone） | 同左 |

- **Bypass は認証とログを完全に外すため、`.well-known/acme-challenge/*` のみに厳格限定します。** `/.well-known/*` 全体、`/up`、通常ルートには Bypass や他のパス例外を作りません。オリジン側の ACME 除外は Harnavel に実装済みです。
- **初回デプロイ前の確認**: 手順 9 を終えたら、Access 保護下の全ホスト（公開前 Production は `www.example.com` 含む）で [[動作確認チェックリスト]] の 2-1 と 2-9 を確認します（`delivery` は `HEALTHCHECK_URL` のホストしか検証しないため）。

## 10. WAF・ボット・キャッシュ・訪問者 IP を設定する

ゾーン全体で一度だけ設定・確認します。

| 設定 | 画面 | 値 | 区分 |
| --- | --- | --- | --- |
| DDoS 保護 | なし | 全プランで自動有効 | 自動 |
| Cloudflare Free Managed Ruleset | **Security > Settings**（Web application exploits） | **On**（Free 既定） | 確認 |
| Bot Fight Mode | **Security > Settings**（Bot traffic） | **Off** | 設定 |
| Browser Cache TTL | **Caching > Configuration** | **Respect Existing Headers**（既定は 4 hours） | 設定 |
| Pseudo IPv4 | **Network** | 「Overwrite Headers」以外（既定 Off） | 確認 |
| Remove visitor IP headers | **Rules > Settings > Managed Transforms** | **Off** | 確認 |

- **WAF と Bot Fight Mode**: DDoS 保護と Free Managed Ruleset は常時 On を維持し、WAF 全体を無効化しません。Bot Fight Mode は GitHub Actions の `curl` 検証にチャレンジを返すことがありルールで除外できないため Off にします。アプリ固有の WAF / Rate Limiting ルール（任意）を追加する場合は、`/.well-known/acme-challenge/*`・`/up`・デプロイ検証を遮断しないよう注意します（XServer の「WAF設定」は必須ではなく、併用すると Cloudflare ログに出ない遮断が増えます）。
- **キャッシュ**: Cloudflare 既定の静的拡張子キャッシュ（Vite の `/build/assets/` を含む）のみを使い、ページ全体キャッシュ（Cache Everything）や `/up` のキャッシュは設定しません。
- **訪問者 IP 復元**: `public/index.php` が秘密ヘッダー一致時に `CF-Connecting-IP` のみ採用します。`Pseudo IPv4: Overwrite Headers` や `Remove visitor IP headers: On` はこれを壊すため無効のままにし、`X-Forwarded-For` 無条件信頼や独自 IP ミドルウェアは追加しません。

## 11. DNSSEC を有効にする（任意）

有効化する場合はゾーンが Active になってから **DNS > Settings > Enable DNSSEC** を選び、表示された DS レコードをドメイン登録会社へ登録して確認します。

```bash
dig +short DS example.com
dig +dnssec example.com @1.1.1.1 | grep -E 'flags:'   # flags に ad が含まれること
```

## 公式マニュアル

- XServer: [無料独自SSL設定](https://www.xserver.ne.jp/manual/man_server_ssl.php) · [ドメイン設定](https://www.xserver.ne.jp/manual/man_domain_setting.php) · [サーバーキャッシュ設定](https://www.xserver.ne.jp/manual/man_server_cache.php) · [Xアクセラレータ](https://www.xserver.ne.jp/manual/man_server_xaccelerator.php) · [ブラウザキャッシュ設定](https://www.xserver.ne.jp/manual/man_server_expires.php) · [DKIM / DMARC / SPF](https://www.xserver.ne.jp/manual/man_mail_dkim.php)
- Cloudflare: [Full setup](https://developers.cloudflare.com/dns/zone-setups/full-setup/setup/) · [SSL/TLS modes](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/) · [Universal SSL limitations](https://developers.cloudflare.com/ssl/edge-certificates/universal-ssl/limitations/) · [Request Header Transform Rules](https://developers.cloudflare.com/rules/transform/request-header-modification/) · [Zero Trust Access](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/self-hosted-public-app/) · [Service Tokens](https://developers.cloudflare.com/cloudflare-one/access-controls/service-credentials/service-tokens/) · [Bot Fight Mode](https://developers.cloudflare.com/bots/get-started/bot-fight-mode/) · [Default cache behavior](https://developers.cloudflare.com/cache/concepts/default-cache-behavior/)
- GitHub: [Managing environments for deployment](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments)

---

← [[テストと品質チェック]] · [[デプロイと運用]] →
