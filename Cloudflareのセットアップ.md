**日本語** | [[English|Cloudflare-Setup]]

初回デプロイの前に行う、Cloudflare と XServer のドメイン設定の手順です。終わったら [[デプロイと運用]] に進みます。

前提として、[[はじめに]] の「2. 派生アプリを作る」を済ませておきます。先に開発を始めて `main` を push していても、このまま進められます。

## しくみ

訪問者は必ず Cloudflare を通ります。Cloudflare の後ろにある XServer を**オリジン**と呼びます。Cloudflare が付ける秘密ヘッダーを XServer が確かめ、ないものは 403 で拒否します。Develop は、さらに Cloudflare Access でログインを求めます。

| 環境 | Cloudflare と秘密ヘッダー | Cloudflare Access |
| --- | --- | --- |
| Develop | 必須 | 必須 |
| Production（公開前） | 必須 | 任意 |
| Production（公開後） | 必須 | 使わない |

構成図は [[設計思想とアーキテクチャ]] に、選んだ理由は [TADR-0019](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0019-cloudflare-in-front-of-xserver.md) にあります。

### 守ること

設定中も運用中も、次の 2 つは変えません。一時的に緩めると、秘密ヘッダーが漏れたり、直接アクセスを許したりします。

- Web 用の DNS レコードは、常に **Proxied** にします
- 暗号化モードは、常に **Full (strict)** にします

### このページの例

自分の値に読み替えてください。

| 項目 | 例 |
| --- | --- |
| Production | `example.com`（`www.example.com` は転送） |
| Develop | `dev.example.com` |
| XServer の IP アドレス | `203.0.113.10` |
| アプリ名 | `my-app` |
| 利用者が Cloudflare にログインするメールアドレス | `alice@example.com` |

## 進め方

**Develop を先に完成させます。** Develop のデプロイと確認が終わってから、「環境ごと」の手順を Production で繰り返します。`main` だけで運用する場合は、Production だけを設定します。

| 手順 | 対象 |
| --- | --- |
| 1. アカウントを用意する | 一度だけ |
| 2. XServer にドメインを追加する | 2-1 と 2-3 は一度だけ。2-2 は環境ごと |
| 3. Cloudflare に DNS レコードを作る | ドメインごと |
| 4. HTTPS を設定する | ドメインごと |
| 5. ネームサーバーを切り替える | ドメインごと |
| 6. XServer の証明書を発行する | 環境ごと |
| 7. 秘密ヘッダーを設定する | 環境ごと |
| 8. Access を設定する | Develop と、公開前の Production |
| 9. 証明書の更新用に例外を作る | Access を使う環境ごと |
| 10. そのほかの設定を確認する | ドメインごと |

すでに動いているサイトを移す場合は、手順 5 の前に次を確認してください。

- **非公開のサイト**: 切り替えの直後は Access も秘密ヘッダーの照合もありません。今の制限を残すか、[デプロイ先を閉じて](https://github.com/lefmarna/harnavel/wiki/デプロイと運用#3-5-デプロイ先を閉じる)から切り替えます。
- **公開中のサイト**: Cloudflare の証明書が発行されるまで、HTTPS でつながらないことがあります。アクセスの少ない時間に切り替えます。有効な XServer の無料独自SSL があれば、手順 6 は不要です。
- **今のファイルが必要なサイト**: 初回デプロイで、デプロイ先にある今のファイルは削除されます。先に別の場所へ退避します。
- **同じドメインで動いているほかのサイト**（`blog.example.com` など）: 手順 3 で、そのサイトの A レコードも Proxied で作ります。ないと、ネームサーバーを切り替えたときに止まります。暗号化モードはドメイン全体に効くので、そのサイトにも有効な証明書が必要です。

## 1. アカウントを用意する

1. ネームサーバーを変更できる独自ドメインを用意します。
2. Cloudflare のアカウントを作り、**2 要素認証を有効にします。** ほかの人が Develop を見る場合は、**Members** から次のように招待します。
   - 権限は `Minimal Account Access` にします。ルールを読める権限を付けると、秘密ヘッダーの値も読まれます
   - **2FA Enforcement** を有効にし、全員に 2 要素認証を求めます
3. ダッシュボードの **Zero Trust** を開き、チーム名を決めて Free プランを選びます。支払い情報の入力が必要ですが、請求はされません。チーム名は、ログイン画面の URL（`https://<チーム名>.cloudflareaccess.com/`）に出ます。
4. GitHub のリポジトリの **Settings > Environments** で、`Develop` と `Production` を作ります。GitHub Free では、公開リポジトリでしか使えません。

## 2. XServer にドメインを追加する

### 2-1. ドメインとサブドメイン

サーバーパネルで追加します。どちらも「無料独自SSLを利用する」のチェックを**外します**。証明書は手順 6 で発行します。

1. 「ドメイン設定」で `example.com` を追加します。
2. 「サブドメイン設定」で `dev` を追加します。ドキュメントルートは `example.com/public_html/dev.example.com` にします。

反映には、ドメインで最大 24 時間、サブドメインで半日ほどかかることがあります。待たずに手順 3 へ進み、手順 6 までに反映されていれば問題ありません。「NS相違」と表示されてもかまいません。

`a.dev.example.com` のような深いサブドメインは使えません。Cloudflare の無料の証明書が[対象にしていない](https://developers.cloudflare.com/ssl/edge-certificates/universal-ssl/limitations/)ためです。

### 2-2. キャッシュを切る

環境のドメインごとに、**この順で** OFF にします。

1. 「サーバーキャッシュ設定」
2. 「Xアクセラレータ」
3. 「ブラウザキャッシュ設定」

1 と 2 が ON だと、アクセス制限を通さずに応答することがあります。サーバーキャッシュを ON にすると Xアクセラレータも ON になるので、先にサーバーキャッシュを切ります。

### 2-3. 値を控える

- 「DNSレコード設定」にある `example.com` の A レコード（XServer の IP アドレス）
- MX、SPF、DKIM、DMARC の値。このガイドでは、アプリからのメールを XServer で送ります。別のメールサービスで送る場合は要りません。DKIM と DMARC は、「DKIM設定」と「DMARC設定」で有効にしてから控えます。

## 3. Cloudflare に DNS レコードを作る

先に、今の DNS レコードを控えます。

```bash
dig +noall +answer example.com A example.com MX example.com TXT www.example.com A mail.example.com A
```

**Domains > Onboard a domain** で `example.com` を Free プランで追加し、DNS レコードを次のようにします。

| Type | Name | Content | Proxy status |
| --- | --- | --- | --- |
| A | `@` | XServer の IP アドレス | **Proxied** |
| A | `www` | XServer の IP アドレス | **Proxied** |
| A | `dev` | XServer の IP アドレス | **Proxied** |

メール用に、次も作ります。ないと、アプリからのメールが迷惑メールとして扱われることがあります。メールは Cloudflare を通せないので、DNS only にします。

| Type | Name | Content | Proxy status |
| --- | --- | --- | --- |
| A | `mail` | XServer の IP アドレス | DNS only |
| MX | `@` | `mail.example.com`（優先度は控えた値） | DNS only |
| TXT | `@`、DKIM の名前、`_dmarc` | 控えた SPF、DKIM、DMARC の値 | DNS only |

- AAAA レコードは作りません。
- 自動で取り込まれた、使わないレコード（`*` など）は削除します。

表示された 2 つのネームサーバーを控えます。**切り替えは、手順 4 のあとに行います。**

## 4. HTTPS を設定する

| 画面 | 設定 | 値 |
| --- | --- | --- |
| **SSL/TLS > Overview** | 暗号化モード | **Custom SSL/TLS** の **Full (strict)** |
| **SSL/TLS > Edge Certificates** | Always Use HTTPS | **On** |

- Full (strict) 以外では、秘密ヘッダーを平文で送ったり、偽のサーバーに送ったりするおそれがあります。
- **Rules** に、暗号化モードを変えるルールを作らないでください。

手順 6 が終わるまで、サイトは 526 などのエラーになります。

## 5. ネームサーバーを切り替える

まず、DNSSEC が無効なことを確かめます。

```bash
dig +short DS example.com
```

何か表示されたら、ドメインの登録会社で DNSSEC を無効にし、表示が空になるまで待ちます。有効なまま切り替えると、サイトもメールも使えなくなります。

1. 登録会社で、ネームサーバーを Cloudflare の 2 つだけにします。
2. 反映を待ちます。最大 24 時間かかります。

次の 3 つがそろえば完了です。

- **Domains** の状態が **Active** になっている
- `dig +short NS example.com` が、その 2 つだけを返す
- **SSL/TLS > Edge Certificates** で Universal SSL が有効になっている（Active になってから 15 分〜24 時間）

## 6. XServer の証明書を発行する

Proxied のまま、DNS 認証で発行します。

1. XServer の「SSL設定」で対象のドメインを選び、「他社ネームサーバーでのDNS認証」を選びます。
2. 表示された認証用レコードを、**すべて** Cloudflare の DNS に追加します。Proxy status は **DNS only** です。
3. レコードを引けることを確かめます。
   ```bash
   dig +short <種類> <名前> @1.1.1.1
   ```
4. XServer で「ONにする」を押し、反映を待ちます。最大 1 時間ほどかかります。
5. 証明書を確かめます。Production では `www.example.com` も確認します。
   ```bash
   ORIGIN_IP=203.0.113.10
   SITE=dev.example.com
   openssl s_client -connect "$ORIGIN_IP:443" -servername "$SITE" </dev/null 2>/dev/null \
     | openssl x509 -noout -text | grep -E 'Not After|DNS:'
   curl -sS -o /dev/null -w '%{http_code}\n' "https://$SITE/"
   ```

`DNS:` に `$SITE` があり、`Not After` が未来の日付で、`curl` が 52x 以外を返せば成功です。失敗したら[トラブルシューティング](https://github.com/lefmarna/harnavel/wiki/トラブルシューティング#dns-認証で証明書を発行できない)を見てください。

認証用レコードは、次の発行まで残しておきます。

## 7. 秘密ヘッダーを設定する

1. 秘密ヘッダーの値を作ります。**Develop と Production では、必ず別の値にします。**
   ```bash
   openssl rand -hex 32
   ```
2. Cloudflare の **Rules > Overview > Create rule > Request Header Transform Rule** で、環境ごとに 1 つ作ります。

   | 項目 | Develop | Production |
   | --- | --- | --- |
   | 名前 | `add-origin-secret-develop` | `add-origin-secret-production` |
   | 式 | `(http.host eq "dev.example.com" and ssl)` | `(http.host in {"example.com" "www.example.com"} and ssl)` |
   | 操作 | Set static | Set static |
   | ヘッダー名 | `X-Cloudflare-Proxy-Secret` | `X-Cloudflare-Proxy-Secret` |
   | 値 | Develop の秘密ヘッダーの値 | Production の秘密ヘッダーの値 |

   式の `and ssl` は消さないでください。平文の HTTP で秘密ヘッダーの値を送らないための条件です。
3. GitHub の同じ環境の secret `CLOUDFLARE_PROXY_SECRET` に、同じ値を登録します。

秘密ヘッダーの値は、この 2 か所だけに置きます。`.env` やリポジトリには書きません。漏れると、Cloudflare と Access を通さずに XServer へ直接アクセスできてしまいます。漏れたときの手順は [[デプロイと運用]] にあります。

XServer が秘密ヘッダーを照合し始めるのは、初回デプロイのあとです。

## 8. Access を設定する

Develop と、公開前に隠しておきたい Production で行います。Production では、手順 8 と 9 の `develop` を `production` に、`Develop` を `Production` に読み替えます。操作はすべて **Zero Trust** の中です。

### 8-1. ログイン方法を確認する

- **Integrations > Identity providers** に `Cloudflare` があり、**Restrict to account members** が On になっていることを確認します。なければ **Add new identity provider** で追加します
- **Access controls > Access settings** の **Return 401 response for non-browser traffic** が Off になっていることを確認します

### 8-2. デプロイ用の Service Token を作る

1. **Access controls > Service credentials > Service Tokens** で `my-app-develop-delivery` を作ります。有効期間を選び、期限を控えます。
2. 表示された値を、GitHub の `Develop` 環境の secret に登録します。**パスワード管理ツールにも保存します。** Client Secret はこの画面でしか表示されず、デプロイ後の確認でも使うためです。
   - Client ID → `CLOUDFLARE_ACCESS_CLIENT_ID`
   - Client Secret → `CLOUDFLARE_ACCESS_CLIENT_SECRET`
3. アカウントの **Notifications** で「Expiring Access Service Token Alert」を有効にします。期限が切れると、デプロイが止まります。

### 8-3. ポリシーを作る

**Access controls > Policies** で 3 つ作ります。`acme-challenge-bypass` は両方の環境で使うので、2 回目は作りません。

| 名前 | Action | Include | Require |
| --- | --- | --- | --- |
| `my-app-develop-allow` | Allow | Emails: `alice@example.com` | Cloudflare Account Member |
| `my-app-develop-delivery` | Service Auth | Service Token: `my-app-develop-delivery` | なし |
| `acme-challenge-bypass` | Bypass | Everyone | なし |

メールアドレスは、その人が Cloudflare にログインするときのものです。見せたい人が複数いるときは、`my-app-develop-allow` の Include に追加します。Require に並べると、誰も通れません。

### 8-4. アプリケーションを作る

**Access controls > Applications > Create new application > Self-hosted and private** で作ります。

| 項目 | 値 |
| --- | --- |
| Application name | `my-app-develop` |
| Public hostname | `dev.example.com`。**Path は空欄** |
| Access policies | `my-app-develop-allow` と `my-app-develop-delivery` |
| Identity providers | `Cloudflare` だけ |
| Apply instant authentication | On |
| 401 Response for Service Auth policies | **Off** |

作ったあとに編集画面の **Advanced settings** を開き、**Managed OAuth** が Off なのを確認します。

- Production では、Public hostname に `example.com` と `www.example.com` の両方を入れます。
- 401 に関する設定が On だと、`delivery` の検証が失敗します。

## 9. 証明書の更新用に例外を作る

XServer は、`/.well-known/acme-challenge/` へのアクセスで証明書を自動更新します。Access を使う環境では、このパスだけを通すアプリケーションをもう 1 つ作ります。

| 項目 | 値 |
| --- | --- |
| Application name | `my-app-develop-acme-challenge` |
| Public hostname | 手順 8-4 と同じホスト |
| Path | `.well-known/acme-challenge/*` |
| Access policies | `acme-challenge-bypass` だけ |

**ほかのパスには Bypass を作らないでください。** `/up` も例外にしません。

作ったら、[[動作確認チェックリスト]] の 2-1 と 2-2 を確認します。初回デプロイの前に、未認証のアクセスが止まることを確かめるためです。

## 10. そのほかの設定を確認する

| 画面 | 設定 | 値 | 理由 |
| --- | --- | --- | --- |
| **Security > Settings** | Bot Fight Mode | **Off** | `delivery` による検証リクエストをブロックすることがあり、例外を作れません |
| **Security > Settings** | Cloudflare Free Managed Ruleset | On | 一般的な攻撃を防ぎます |
| **Network** | Pseudo IPv4 | Overwrite Headers 以外 | 訪問者の IP アドレスが変わってしまいます |
| **Rules > Settings** | Remove visitor IP headers | Off | 訪問者の IP アドレスが届かなくなります |
| **Caching > Configuration** | Browser Cache TTL | Respect Existing Headers | アプリの指定をそのまま使います |

ページ全体や `/up` をキャッシュするルールは作りません。

ネームサーバーの切り替えが済んでいれば、**DNS > Settings** で DNSSEC を有効にすることもできます（任意）。表示された DS レコードを、ドメインの登録会社に登録します。

## 次に進む

[[デプロイと運用]] の「初回デプロイの準備」に進みます。

## 公式の説明

- Cloudflare: [ドメインの追加](https://developers.cloudflare.com/dns/zone-setups/full-setup/setup/)、[暗号化モード](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/)、[Request Header Transform Rules](https://developers.cloudflare.com/rules/transform/request-header-modification/)、[Access のアプリケーション](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/self-hosted-public-app/)、[Service Token](https://developers.cloudflare.com/cloudflare-one/access-controls/service-credentials/service-tokens/)、[Bot Fight Mode](https://developers.cloudflare.com/bots/get-started/bot-fight-mode/)
- XServer: [ドメイン設定](https://www.xserver.ne.jp/manual/man_domain_setting.php)、[無料独自SSL](https://www.xserver.ne.jp/manual/man_server_ssl.php)、[サーバーキャッシュ](https://www.xserver.ne.jp/manual/man_server_cache.php)、[Xアクセラレータ](https://www.xserver.ne.jp/manual/man_server_xaccelerator.php)、[ブラウザキャッシュ](https://www.xserver.ne.jp/manual/man_server_expires.php)、[DKIM](https://www.xserver.ne.jp/manual/man_mail_dkim.php)

---

← [[テストと品質チェック]] · [[デプロイと運用]] →
