**日本語** | [[English|Cloudflare-Setup]]

このページでは、Harnavel が Cloudflare（Free / Zero Trust Free）と XServer を組み合わせる理由と、初回デプロイの直前までに完了すべき Cloudflare・XServer 側の設定手順を説明します。設定が終わったら [[デプロイと運用]] で XServer のサーバー準備と初回デプロイを行い、[[動作確認チェックリスト]] で動作と安全性を検証します。

各設定の設計根拠と `delivery` ワークフローの前提条件は、[docs/infrastructure.md](https://github.com/lefmarna/harnavel/blob/main/docs/infrastructure.md) と [TADR-0019](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0019-cloudflare-in-front-of-xserver.md) を正本としています。

## 構成と採用理由

```text
訪問者 ──HTTPS──▶ Cloudflare ──HTTPS（Full (strict)）──▶ XServer（nginx → Apache の .htaccess → Laravel）
                 ├ DNS、CDN、WAF、DDoS 保護
                 ├ Access（Develop の利用者を認証）
                 └ 秘密ヘッダーの付与（オリジン保護）
```

XServer の共有ホスティングは常駐プロセスやネットワーク層のアクセス制御を使えない一方、Cloudflare を前段に置くことで次の価値を得られます。

- **Cloudflare Free の範囲で得られる保護と配信**: DNS・静的ファイルの CDN キャッシュ・DDoS 保護・Free Managed Ruleset（WAF）・Zero Trust Access を追加費用なしで利用できます。
- **オリジン保護とユーザー認証の分離**: 「自ゾーンを経由した通信だけを受け付ける（オリジン保護）」と「Develop を閲覧できる人を絞る（Cloudflare Access）」を分離することで、共有ホスティングのまま Basic 認証に頼らず Develop と Production を分離運用できます。
- **事前検証付きの自動デプロイ**: GitHub Actions の `delivery` が、Cloudflare 経由の経路・Access リダイレクト・オリジン保護を検証してからリリースを置き換えます。

| 環境 | Cloudflare Proxy | オリジン保護 | Cloudflare Access |
| --- | --- | --- | --- |
| Local | 使わない | 使わない | 使わない |
| Develop | 必須 | 必須 | 必須 |
| Production（公開前） | 必須 | 必須 | 任意 |
| Production（一般公開後） | 必須 | 必須 | 原則使わない |

- **Cloudflare Proxy**: Web 用の DNS レコードは常に Proxied を維持します。
- **オリジン保護**: Cloudflare が HTTPS リクエストにだけ秘密ヘッダーを付与し、XServer の Apache（`.htaccess`）が照合して XServer への直接アクセスを 403 で拒否します。
- **Cloudflare Access**: Develop（および必要なら公開前の Production）への人間アクセスを Cloudflare アカウントで認証します。

### 費用

Cloudflare 側は **Free プラン**と **Zero Trust Free プラン**だけで構成し、Cloudflare への追加費用はかかりません（Zero Trust Free の有効化時に支払い情報の入力を求められますが、課金はされません）。**XServer の利用料と、独自ドメインの取得・更新費用は別途かかります。**

### このページで使う例

| 用途 | ホスト名 |
| --- | --- |
| Production | `example.com` |
| Production の別ホスト（`example.com` へ転送） | `www.example.com` |
| Develop | `dev.example.com` |
| メール | `mail.example.com` |

アプリ名は `my-app`、利用者のメールアドレスは `alice@example.com`、XServer の IP アドレスは `203.0.113.10` とします。すべて自身の値に読み替えてください。

## 作業の順序

Develop から構築し、Develop の初回デプロイと動作確認を終えてから、Production について環境ごとの手順を繰り返します。ゾーン全体の設定は一度だけ行います。

| 手順 | 内容 | 対象 |
| --- | --- | --- |
| 1 | アカウントとリポジトリの前提を整える | 一度だけ |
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

SSL/TLS 暗号化モードと Web 用レコードの Proxied は、ネームサーバーを切り替える**前**に設定します。Cloudflare Access の Self-hosted アプリケーションで Cloudflare DNS 管理下のホスト名を指定するにはゾーンが **Active** である必要があるため、手順 8・9 はネームサーバー切り替え後に行い、初回デプロイはそのあとで実行します。

`main` のみで運用する場合は、Develop 固有の作業（サブドメイン、`dev` レコード・証明書、Develop の Transform Rule と Access、GitHub の `Develop` 環境）を省きます。

### 既存のサイトを移行する場合

- **既存の非公開サイト**: ネームサーバーを切り替えてゾーンが Active になってから、手順 8（Access）と初回デプロイによるオリジン保護がそろうまでの間に未保護にならないよう、**ネームサーバーを切り替える前に既存のアクセス制限（Basic 認証や IP 制限など）を維持するか、必要に応じてオリジンを遮断しておきます**。オリジン遮断のコマンドは [[デプロイと運用]] の「デプロイ先を閉じる」を参照してください。
- **公開中の Production**: 有効な XServer の無料独自SSL がすでにあれば手順 6 は不要です。Cloudflare のエッジ証明書はゾーンが Active になってから発行される（15 分〜24 時間）ため、切り替えは利用の少ない時間帯に行います。

## 1. アカウントとリポジトリの前提を整える

### 1-1. XServer と独自ドメイン

- XServer レンタルサーバーを契約済みで、サーバーパネルを利用できる状態にします。
- ネームサーバーを変更できる独自ドメインを用意します（ドメイン登録会社を Cloudflare へ移管する必要はありません）。
- 移行対象ドメインに既存の DNSSEC が設定されていないか確認します。出力がある場合は手順 5 の「DNSSEC が設定されている場合」に従います。

  ```bash
  dig +short DS example.com
  ```

### 1-2. Cloudflare アカウント

Cloudflare アカウントを作成し、メールアドレスの確認と 2 要素認証（WebAuthn や認証アプリ等）を完了してください（一般手順は Cloudflare 公式の[アカウントの作成](https://developers.cloudflare.com/fundamentals/account/create-account/)・[2 要素認証](https://developers.cloudflare.com/fundamentals/user-profiles/2fa/)を参照）。

- **Harnavel 固有の前提**: Cloudflare Free と Zero Trust Free プランを使用します。
- Cloudflare アカウントは DNS・証明書・オリジン保護の秘密値・Access のすべてを管理します。さらに Develop の Access ログインにも同じ Cloudflare アカウントを使用するため、2 要素認証の設定は必須です。

### 1-3. メンバーと権限

1 人で運用する場合は自分のアカウント（Super Administrator）のみで十分です。複数人で運用する場合は、アカウントの **Members** から対象者を招待します（権限の詳細は[メンバーとロール](https://developers.cloudflare.com/fundamentals/manage-members/roles/)）。

| 役割 | ロールの例 |
| --- | --- |
| 全体管理（メンバー・請求含む） | Super Administrator - All Privileges（最小人数） |
| ゾーン設定の管理 | Administrator |
| Zero Trust（Access）のみの管理 | Cloudflare Zero Trust |
| Develop の閲覧のみ | Minimal Account Access |

- **Develop を閲覧するだけの人も、Access ポリシー（手順 8）の条件を満たすために Cloudflare アカウントのメンバーとして招待が必要です**。設定権限は不要なので `Minimal Account Access` で招待します。
- ゾーンのルールを閲覧できるメンバーはオリジン保護の秘密値（手順 7）も読めるため、設定権限は必要最小限にとどめます。
- 全メンバーに 2 要素認証を強制する「2FA Enforcement」の有効化を推奨します。

### 1-4. Zero Trust（Free プラン）

ダッシュボードの **Zero Trust** から **Zero Trust Free** プランを有効化します（支払い情報の入力が必要ですが請求されません。[Zero Trust の開始](https://developers.cloudflare.com/cloudflare-one/setup/)）。

- 初期設定で決めるチーム名（`team name`）は Access のログイン URL `https://<チーム名>.cloudflareaccess.com/` として外部から参照されます。
- **`delivery` の事前検証はこのチーム名を英小文字・数字・ハイフン（`[a-z0-9-]+`）として検証します。** その形式で指定し、秘匿すべき内部名を含めないでください（チーム名は後から **Zero Trust > Settings** で確認可能）。

### 1-5. GitHub Environments

[[はじめに]] で作成した空の GitHub リポジトリで、**Settings > Environments** を開き、`Develop` と `Production` の 2 つの Environment を作成します（`delivery` ワークフローがこの名前を参照します）。

- Secrets は手順 7・8 で値を生成したタイミングで登録し、残りは [[デプロイと運用]] で登録します。
- **この段階ではまだ `main` / `develop` を push しません。** 初回 push は [[デプロイと運用]] の準備がすべて終わってから行います。
- GitHub Free で Environments を使えるのは公開リポジトリのみです。非公開リポジトリで利用する場合は GitHub の有料プランが必要です。

## 2. XServer にドメインを設定する

### 2-1. ドメインとサブドメインを追加する

サーバーパネルの「ドメイン設定」と「サブドメイン設定」で次を追加します。

1. `example.com` を追加する際、**「無料独自SSLを利用する」のチェックを外します**（SSL は手順 6 で DNS 認証により発行します）。
2. サブドメイン `dev` を追加し、ドキュメントルートに `example.com/public_html/dev.example.com` を選択します。ここでも「無料独自SSLを利用する」のチェックを外します。
3. 反映を待ちます（XServer のマニュアル上、ドメインは数時間〜最大 24 時間、サブドメインは半日程度）。他社ネームサーバー利用時に表示される「NS相違」は正常です。

- **第一階層サブドメインの制約**: Cloudflare Free の Universal SSL は apex（`example.com`）と第一階層サブドメイン（`www.example.com`、`dev.example.com`）のみを対象とします。`a.dev.example.com` のような深い階層は対象外のため使いません。
- Develop のディレクトリは Production の公開ディレクトリ内に配置されます。Harnavel の `delivery.yml` は Production デプロイ時の rsync から `dev.example.com` を除外して保護します。

### 2-2. XServer のキャッシュを切る

`example.com` と `dev.example.com` のそれぞれ（一覧に別表示される対象すべて）について、**必ず次の順序で** OFF にします。

| 順 | サーバーパネルの画面 | 設定 |
| --- | --- | --- |
| 1 | 「サーバーキャッシュ設定」 | OFF |
| 2 | 「Xアクセラレータ」 | OFF |
| 3 | 「ブラウザキャッシュ設定」 | OFF |

- **サーバーキャッシュと Xアクセラレータ**: XServer は、これらが `.htaccess` によるアクセス制限を経ずに応答を返しうる旨を注意しています。Harnavel のオリジン保護は `.htaccess` で行うため両方とも必須で OFF にします（サーバーキャッシュを ON にすると Xアクセラレータも ON になるため、サーバーキャッシュから先に OFF にします）。静的ファイルのキャッシュは Cloudflare が担います。
- Harnavel の `.htaccess` には XServer がキャッシュ無効化時に書く `SetEnvIf Request_URI ".*" Ngx_Cache_NoCacheMode` が含まれており、デプロイ後もキャッシュ無効が維持されます。
- **ブラウザキャッシュ設定**: ON のままだと XServer が静的ファイルに最長 7 日の `Expires` / `Cache-Control` を付与し、ハッシュの付かないファイル（favicon、OGP 画像など）まで長くキャッシュされます。OFF にしてキャッシュ制御をアプリと Cloudflare に任せます。

### 2-3. Cloudflare に移す値を控える

サーバーパネルで自分のサーバー固有の値を確認して控えます。

- **XServer の IP アドレス**: 「DNSレコード設定」にある `example.com` の A レコードの値。
- **メール用 DNS レコード**（XServer のメールを使う場合）:
  - 「DNSレコード設定」の MX レコード（優先度含む）と SPF の TXT レコード（`v=spf1` で始まる値）。
  - 「DKIM設定」で対象ドメインを ON にし、「DKIM設定一覧」で追加すべき TXT レコードの名前と値を確認。
  - 「DMARC設定」でポリシーとレポート通知先を設定し、生成される `_dmarc` の TXT レコードを確認（初期はポリシー「何もしない」で運用し、問題ないことを確認してから強化する手順が推奨されています。レポート通知先は DNS で公開されます）。

## 3. Cloudflare にドメインを追加する

### 3-1. 既存の DNS レコードを控える

ネームサーバー切り替え前に、現行 DNS サービスのレコード一覧を保存し、主要レコードを `dig` でも控えておきます（DKIM のレコード名も同様に確認）。

```bash
dig +noall +answer example.com A example.com AAAA example.com MX example.com TXT \
  www.example.com A dev.example.com A mail.example.com A _dmarc.example.com TXT
```

### 3-2. ドメインを追加して DNS レコードを整える

Cloudflare の **Domains > Onboard a domain** から apex（`example.com`）を **Free** プランで追加し、**DNS Records** を次の構成にそろえます。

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

- **Web 用レコードは常に Proxied**: 最初から Proxied とし、SSL の発行・更新を含め DNS only に変更しません（Proxied の TTL は Auto 固定）。
- **AAAA レコードは作成しない**: XServer の IPv6 配信に対応していることを確認できていないためです。
- **メール用レコードは DNS only**: Cloudflare Proxy は Web 通信のみを中継するため、MX が Proxied ホストを指すとメールが届きません。XServer のメールを使わない場合、メール関連の行は不要です。
- 使わない Web 用レコード（XServer 既定のワイルドカード `*` など）は削除します。
- DNS only レコードからオリジン IP が判明する前提のため、XServer への直接アクセス遮断は手順 7 のオリジン保護で担保します。

割り当てられた 2 つのネームサーバーは控えておき、**ネームサーバーの切り替えは手順 4 のあと**に行います。

## 4. SSL/TLS を設定する

訪問者〜Cloudflare（エッジ証明書：Universal SSL）と、Cloudflare〜XServer（オリジン証明書：XServer 無料独自SSL）の 2 区間とも HTTPS で暗号化します。Full (strict) では Cloudflare が XServer の証明書の有効期限・公的認証局による発行・ホスト名一致を検証します。

| 設定 | 画面 | 値 |
| --- | --- | --- |
| SSL/TLS encryption mode | **SSL/TLS > Overview** | **Custom SSL/TLS** → **Full (strict)** |
| Always Use HTTPS | **SSL/TLS > Edge Certificates** | On |
| Universal SSL | **SSL/TLS > Edge Certificates** | 有効のまま（Free で自動有効） |
| 暗号化モードを変えるルール | **Rules > Overview** | 作成しない |

- **Full (strict) に固定する理由**: Flexible は Cloudflare〜XServer 間が平文 HTTP になり、Full は証明書を検証しないため、どちらもオリジン保護の秘密ヘッダーを安全に送れません。既定の「Automatic SSL/TLS」ではなく「Custom SSL/TLS」で固定します。
- **Always Use HTTPS を On にする理由**: 秘密ヘッダーは HTTPS リクエストにしか付与しないため、平文 HTTP のままオリジンに届くとリダイレクト前に 403 で拒否されます。エッジ側で HTTPS へリダイレクトします。
- Configuration Rules 等で Develop・Production ホストの暗号化モードを上書きするルールは作りません。
- 新規環境では手順 6 でオリジン証明書を発行するまで Full (strict) により 526 等のエラーになりますが、これが正常です。Proxy を DNS only にしたり、暗号化モードを緩めたりしないでください。

## 5. ネームサーバーを Cloudflare に切り替える

> **既存の非公開サイトを移行する場合の注意**
> ネームサーバーを切り替えてゾーンが Active になると、手順 8（Access）や初回デプロイが完了する前から Cloudflare 経由でオリジンへ到達可能になります。**切り替える前に**、既存のアクセス制限（Basic 認証や IP 制限など）を維持するか、[[デプロイと運用]] の「デプロイ先を閉じる」でオリジンを遮断しておいてください。

### 既存の DNSSEC が有効な場合

手順 1-1 の `dig +short DS example.com` が値を返した場合は、切り替え前にドメイン登録会社で DNSSEC を無効化（DS レコード削除）し、TTL 経過（多くは 24〜48 時間）後に `dig +short DS example.com` が空になってから切り替えます。DS レコードを残したまま切り替えると名前解決が失敗します（Cloudflare 側での DNSSEC は手順 11 で再有効化可能）。

### 切り替えと Active 確認

1. ドメイン登録会社の管理画面で、ドメインのネームサーバーをゾーンの **Overview** に表示された 2 つの Cloudflare ネームサーバーだけに置き換えます。
2. 反映を待ち（最大 24 時間）、Cloudflare の **Domains** でステータスが **Active** になったこと、および以下を確認します。

```bash
dig +short NS example.com
```

期待する結果: Overview に表示された 2 つの Cloudflare ネームサーバーのみが返ります。

続いて **SSL/TLS > Edge Certificates** で Universal SSL が有効になったことを確認します（Active 後 15 分〜24 時間で発行）。新規環境では手順 6 の完了まで Cloudflare 経由の HTTPS は 526 等を返します。

## 6. XServer の無料独自SSL を DNS 認証で発行する

Proxy を有効にしたまま、XServer の「他社ネームサーバーでのDNS認証」でオリジン証明書を発行します。Develop（`dev.example.com`）と Production（`example.com`）それぞれで行います（Develop から実施）。

1. XServer サーバーパネルの「SSL設定」で対象ドメインまたはサブドメインの「ON」を選び、認証方法に**「他社ネームサーバーでのDNS認証」**を選択します。
2. 表示される認証用 DNS レコード（種類・名前・値）を、**複数ある場合はすべて** Cloudflare の **DNS Records** に追加します。
   - Proxy status は **DNS only**（CNAME が示された場合も Proxied にしない）、TTL は Auto。
   - ゾーン名 `example.com` が二重に付かないよう入力結果を確認します。
3. 権威 DNS（Cloudflare）と公開リゾルバーの両方から値が引けることを確認します（`<種類>` と `<名前>` は XServer 表示値に置換）。

   ```bash
   ns=$(dig +short NS example.com | head -1)
   dig +short <種類> <名前> "@$ns"
   dig +short <種類> <名前> @1.1.1.1
   ```

   期待する結果: どちらも XServer が表示した値を返します。
4. XServer 側で「ONにする」を実行し、「SSL設定」一覧で ON になるのを確認します（反映に最大 1 時間程度）。
5. オリジン証明書と Cloudflare 経由の Full (strict) 接続を確認します（Production は `www.example.com` も確認）。

   ```bash
   ORIGIN_IP=203.0.113.10
   HOST=dev.example.com
   openssl s_client -connect "$ORIGIN_IP:443" -servername "$HOST" </dev/null 2>/dev/null \
     | openssl x509 -noout -text | grep -E 'Subject:|Issuer:|Not (Before|After)|DNS:'
   curl -sS -o /dev/null -w '%{http_code}\n' --resolve "$HOST:443:$ORIGIN_IP" "https://$HOST/"
   curl -sS -o /dev/null -D - "https://$HOST/" | grep -iE '^(HTTP/|cf-cache-status:)'
   ```

   期待する結果:
   - 証明書 `DNS:` に `$HOST` が含まれ、`Not After` が未来日であること。
   - 1 つ目の `curl` が証明書エラーなしでステータスを返すこと。
   - 2 つ目の `curl` が `52x`（`520`〜`527`）以外で、`cf-cache-status: DYNAMIC` または `BYPASS` を返すこと（オリジンへ到達済み）。

認証用レコードの認証後の扱いは XServer マニュアルに記載がないため残しておき、次回 DNS 認証を行う際に XServer が示す新しい値へ置き換えます。失敗時は [[トラブルシューティング]] の「DNS 認証で SSL を発行できない」を参照してください。

## 7. オリジン保護を設定する

Proxied レコードでもオリジン IP が分かれば XServer へ直接接続できます。Harnavel では Cloudflare の Transform Rule で `X-Cloudflare-Proxy-Secret` ヘッダーを付与し、XServer の Apache（`.htaccess`）がその SHA-1 を照合して自ゾーン経由の通信のみを許可します。

### 7-1. 環境ごとの秘密値を生成する

Develop と Production で**必ず別の値**を生成します。

```bash
openssl rand -hex 32
```

生成した 64 文字は 7-2（Transform Rule）と 7-3（GitHub Secrets）の 2 か所にのみ貼り付け、ファイルやチャット等に残しません。

### 7-2. Request Header Transform Rule を作成する

**Rules > Overview > Create rule > Request Header Transform Rule** で、環境ごとに 1 つ作成して Deploy します（Free プラン上限 10 個のうち環境ごとに 1 個使用）。

| 項目 | Develop | Production |
| --- | --- | --- |
| Rule name | `add-origin-secret-develop` | `add-origin-secret-production` |
| Expression（Expression Editor） | `(http.host eq "dev.example.com" and ssl)` | `(http.host in {"example.com" "www.example.com"} and ssl)` |
| Modify request header | Set static | Set static |
| Header name | `X-Cloudflare-Proxy-Secret` | `X-Cloudflare-Proxy-Secret` |
| Value | Develop の秘密値 | Production の秘密値 |

- Production の式には `www.example.com` も含めます（`www` へのアクセスもオリジンに到達してから `example.com` へ 301 転送されるため）。
- `and ssl` により訪問者〜Cloudflare 間が HTTPS の要求にのみ付与し、Cloudflare〜XServer 間は Full (strict) で暗号化します。
- `Set static` はクライアントが送った同名ヘッダーを上書きするため、外部からの偽装を防ぎます。

### 7-3. GitHub Secrets に登録する

リポジトリの **Settings > Environments** で対象環境を開き、Environment secret `CLOUDFLARE_PROXY_SECRET` に 7-2 と同じ値を登録します。

### 7-4. 仕組みと制約

- デプロイ時に `delivery` が秘密値の SHA-1 を `.htaccess`（Develop は `.htaccess.develop`）と `public/index.php` の `{CLOUDFLARE_PROXY_SECRET_SHA1}` に自動埋め込みます。手書き編集・Laravel `.env` への記載・独自ミドルウェア追加は不要です。
- `public/.htaccess` は `/public/...` への直接アクセスを 308 で正規 URL に転送し、全リクエストがルート `.htaccess` のホスト検証と正規化を通るようにします。
- **オリジン保護は初回デプロイで新しい `.htaccess` が配置された時点で有効になります。**
- ACME 認証パス（`/.well-known/acme-challenge/`）のみ証明書の自動更新のため照合対象外です。
- 共有ホスティングではネットワーク層（IP 制限等）の保護ができず、オリジン側では Access JWT を検証しません。そのため **Develop の秘密値が漏えいすると Access を迂回されます。** 漏えい時の緊急遮断とローテーション手順は [[デプロイと運用]] を参照してください。

## 8. Cloudflare Access を設定する

Develop では必須です。公開前の Production を保護する場合も同様に設定します（一般公開中の Production では原則使用しません）。

### 8-1. Identity Provider と組織設定を確認する

1. **Zero Trust > Integrations > Identity providers** で `Cloudflare` が登録されており、**Restrict to account members** が **On** になっていることを確認します（未登録の場合は追加）。外部 IdP は不要で、アカウントメンバー（1-3）のみがログイン可能になります。
2. **Zero Trust > Access controls > Access settings** で、**Return 401 response for non-browser traffic** が **Off** であることを確認します（Cloudflare One Client authentication が無効なら表示されません）。

### 8-2. デプロイ用 Service Token を作成する

GitHub Actions が Access 保護下の環境を検証するための資格情報です。

1. **Zero Trust > Access controls > Service credentials > Service Tokens** で `my-app-develop-delivery` を作成し、有効期限（Service Token Duration）を設定して生成します。
2. 生成直後にのみ表示される **Client ID** と **Client Secret** を、GitHub の `Develop` Environment secrets に登録します（手元検証でも使う場合はパスワードマネージャーへ保管）。

   | Secret | 値 |
   | --- | --- |
   | `CLOUDFLARE_ACCESS_CLIENT_ID` | Client ID |
   | `CLOUDFLARE_ACCESS_CLIENT_SECRET` | Client Secret |

3. 期限切れ防止のため、アカウントの **Notifications** で「Expiring Access Service Token」通知を有効化します（期限の 1 週間前に通知）。

Service Token（`delivery` が Access へ自分を証明）と Proxy Secret（Cloudflare が XServer へ自ゾーン経由を証明）は用途が異なるため、混同・流用せず別々に管理します。

### 8-3. ポリシーを作成する

**Zero Trust > Access controls > Policies** で次の 3 つのポリシーを作成します（Session duration は既定の「Same as application session timeout」）。

| Policy name | Action | Include | Require |
| --- | --- | --- | --- |
| `my-app-develop-allow` | Allow | Emails: `alice@example.com`, `bob@example.com` | Cloudflare Account Member（アカウント ID は空欄＝自アカウント） |
| `my-app-develop-delivery` | Service Auth | Service Token: `my-app-develop-delivery` | なし |
| `acme-challenge-bypass` | Bypass | Everyone | なし |

- Include 内は OR、Require は AND で評価されます。メールアドレスを Include、アカウントメンバーを Require にすることで「許可リスト内のアドレス **かつ** 自アカウントのメンバー」のみを通します（両方を Include に入れると OR になり緩くなります）。
- `acme-challenge-bypass` は環境非依存のため、手順 9 で Develop と公開前 Production の両方から共有できます。

### 8-4. ホスト全体のアプリケーションを作成する

**Zero Trust > Access controls > Applications > Create new application > Self-hosted and private** で作成します。

| 項目 | 値 |
| --- | --- |
| Application name | `my-app-develop` |
| Session Duration | 24 hours（既定。短縮すると再認証間隔が厳格化） |
| Public hostname | Subdomain: `dev`、Domain: `example.com`、**Path: 空欄** |
| Access policies | `my-app-develop-allow`、`my-app-develop-delivery` |
| Identity providers | `Cloudflare` のみ選択 |
| Apply instant authentication | On（ログイン方式選択画面をスキップ） |
| 401 Response for Service Auth policies（Additional settings） | Off |

作成後にアプリケーションの「Edit」を開き、**Advanced settings > Managed OAuth** が **Off** であることを確認します。

- **Path を空欄にする理由**: `/up` や静的ファイルを含むホスト全体を保護するためです。`/up` は Bypass にせず、デプロイ時は Service Token で検証します。
- **3 つの 401 系設定を Off に保つ理由**（Return 401 response for non-browser traffic / 401 Response for Service Auth policies / Managed OAuth）: `delivery` は未認証アクセスが Access ログイン画面へリダイレクトされることを検証します。これらが On だと一部リクエストが 401 となりデプロイが停止します。

### 8-5. 公開前の Production を保護する場合

同じ手順を Production 用の名前とホストで作成します。

- Service Token: `my-app-production-delivery`（GitHub `Production` Environment secrets に登録）
- ポリシー: `my-app-production-allow`（Allow）、`my-app-production-delivery`（Service Auth）
- アプリケーション: `my-app-production`（Public hostname は `example.com` と `www.example.com` の 2 つ、どちらも Path 空欄）

一般公開へ切り替える手順は [[デプロイと運用]] の「公開前の Production を一般公開する」を参照してください。

## 9. ACME 認証用の例外を作る

XServer の無料独自SSL の通常自動更新は ACME HTTP-01 認証を使い、認証局が未認証で `http://<ホスト>/.well-known/acme-challenge/<トークン>` を取得します。Access で保護するホストには、このパスだけを Bypass する専用アプリケーションを追加します。

**Zero Trust > Access controls > Applications > Create new application > Self-hosted and private** で作成します（一般公開の Production には不要）。

| 項目 | Develop | 公開前の Production |
| --- | --- | --- |
| Application name | `my-app-develop-acme-challenge` | `my-app-production-acme-challenge` |
| Public hostname | `dev.example.com` | `example.com`、`www.example.com` |
| Path | `.well-known/acme-challenge/*` | 同左 |
| Access policies | `acme-challenge-bypass`（Bypass、Include: Everyone） | 同左 |

- より具体的なパスを持つアプリケーションがホスト全体より優先され、ホスト側のポリシーを引き継ぎません。これにより ACME パスのみが例外となり、他のパスは保護されたままになります。
- Bypass は認証とログを完全に外すため、対象を `/.well-known/acme-challenge/*` のみに厳格に限定します。`/.well-known/*` 全体、`/up`、通常ページや API には Bypass や他のパス例外を作りません。
- オリジン側の ACME 除外（秘密ヘッダー照合除外、`public/` 振り分け除外、`www`・HTTPS 正規化除外、rsync 削除除外）は Harnavel 本体に実装済みのため追加設定は不要です。

### 初回デプロイ前の確認

手順 9 を終えたら、初回デプロイ前に Access 保護下の全ホスト（公開前 Production は `www.example.com` 含む）で [[動作確認チェックリスト]] の 2-1 と 2-9 を確認します（`delivery` は `HEALTHCHECK_URL` のホストのみ検証するため）。ACME 経路の実測は初回デプロイ後にチェックリスト 3 で行います。

## 10. WAF・ボット・キャッシュ・訪問者 IP を設定する

ゾーン全体で一度だけ設定・確認します。

| 設定 | 画面 | 値 | 区分 |
| --- | --- | --- | --- |
| DDoS 保護 | なし | 全プランで自動有効 | 自動 |
| Cloudflare Free Managed Ruleset | **Security > Settings**（Web application exploits） | On（Free 既定。Off なら On） | 確認 |
| Bot Fight Mode | **Security > Settings**（Bot traffic） | **Off** | 設定 |
| Browser Cache TTL | **Caching > Configuration** | **Respect Existing Headers**（既定は 4 hours） | 設定 |
| Pseudo IPv4 | **Network** | 「Overwrite Headers」以外（既定 Off） | 確認 |
| Remove visitor IP headers | **Rules > Settings > Managed Transforms** | **Off** | 確認 |

- **WAF と Bot Fight Mode**: DDoS 保護と Free Managed Ruleset は常時有効のまま運用し、ACME や GitHub Actions のために WAF 全体を無効化しません。一方、Bot Fight Mode は GitHub Actions の `curl` 検証にチャレンジを返すことがあり、ルールで例外を作れないため Off にします。
- **アプリ固有の WAF / Rate Limiting Rules（任意）**: 明確な要件がある場合のみ作成し、`/.well-known/acme-challenge/*`・`/up`・デプロイ検証をブロックやチャレンジ対象にしないよう注意します。XServer 側の「WAF設定」は必須構成ではなく、併用すると Cloudflare ログに出ない遮断が増える点に留意します。
- **キャッシュ**: Cloudflare は既定で拡張子ベースにより静的ファイル（JS・CSS・画像・フォント等。Vite の `/build/assets/` を含む）のみをキャッシュし、HTML や拡張子のない `/up` はキャッシュしません（`DYNAMIC`）。セッション依存応答の漏えいやヘルスチェック失敗を防ぐため、ページ全体キャッシュ（Cache Everything）や `/up` のキャッシュは設定しません。Browser Cache TTL を `Respect Existing Headers` にすることで、アプリ側のキャッシュヘッダーを尊重させます。
- **訪問者 IP の復元**: `public/index.php` は秘密ヘッダーが一致した要求でのみ `CF-Connecting-IP` を訪問者 IP として採用します（レート制限とアプリログに使用）。`Pseudo IPv4: Overwrite Headers` や `Remove visitor IP headers: On` は `CF-Connecting-IP` を書き換え・削除するため無効のままにします。`X-Forwarded-For` を無条件信頼する設定や独自 IP 復元ミドルウェアは追加しません。

## 11. DNSSEC を有効にする（任意）

Harnavel の動作には必須ではありません。有効化する場合はゾーンが Active になってから **DNS > Settings > Enable DNSSEC** を選び、表示された DS レコードをドメイン登録会社へ登録して次で確認します。

```bash
dig +short DS example.com
dig +dnssec example.com @1.1.1.1 | grep -E 'flags:'
```

期待する結果: DS レコードが Cloudflare 表示値と一致し、`flags:` に `ad` が含まれます。

## 次にやること

XServer の初回準備・GitHub Secrets 登録・初回 push とデプロイへ進みます → [[デプロイと運用]]

## 公式ドキュメント

- XServer: [無料独自SSL設定](https://www.xserver.ne.jp/manual/man_server_ssl.php)、[ドメイン設定](https://www.xserver.ne.jp/manual/man_domain_setting.php)、[サブドメイン設定](https://www.xserver.ne.jp/manual/man_domain_subdomain_setting.php)、[サーバーキャッシュ設定](https://www.xserver.ne.jp/manual/man_server_cache.php)、[Xアクセラレータ](https://www.xserver.ne.jp/manual/man_server_xaccelerator.php)、[ブラウザキャッシュ設定](https://www.xserver.ne.jp/manual/man_server_expires.php)、[DKIM設定](https://www.xserver.ne.jp/manual/man_mail_dkim.php)、[DMARC設定](https://www.xserver.ne.jp/manual/man_mail_dmarc.php)、[SPF設定](https://www.xserver.ne.jp/manual/man_mail_spf.php)、[WAF設定](https://www.xserver.ne.jp/manual/man_server_waf.php)
- Cloudflare: [アカウントの作成](https://developers.cloudflare.com/fundamentals/account/create-account/)、[2 要素認証](https://developers.cloudflare.com/fundamentals/user-profiles/2fa/)、[メンバーとロール](https://developers.cloudflare.com/fundamentals/manage-members/roles/)、[ドメインの追加](https://developers.cloudflare.com/dns/zone-setups/full-setup/setup/)、[Proxy status](https://developers.cloudflare.com/dns/proxy-status/)、[DNSSEC](https://developers.cloudflare.com/dns/dnssec/)、[Universal SSL の対象](https://developers.cloudflare.com/ssl/edge-certificates/universal-ssl/limitations/)、[暗号化モード](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/)、[Always Use HTTPS](https://developers.cloudflare.com/ssl/edge-certificates/additional-options/always-use-https/)、[Request Header Transform Rules](https://developers.cloudflare.com/rules/transform/request-header-modification/)、[Managed Transforms](https://developers.cloudflare.com/rules/transform/managed-transforms/reference/)、[Pseudo IPv4](https://developers.cloudflare.com/network/pseudo-ipv4/)、[Zero Trust の開始](https://developers.cloudflare.com/cloudflare-one/setup/)、[Cloudflare を Identity Provider にする](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/cloudflare/)、[Self-hosted application](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/self-hosted-public-app/)、[アプリケーションのパス](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/app-paths/)、[Access のポリシー](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/)、[Service Token](https://developers.cloudflare.com/cloudflare-one/access-controls/service-credentials/service-tokens/)、[Managed OAuth](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/managed-oauth/)、[セッションと 401 の設定](https://developers.cloudflare.com/cloudflare-one/access-controls/access-settings/session-management/)、[WAF の開始](https://developers.cloudflare.com/waf/get-started/)、[Bot Fight Mode](https://developers.cloudflare.com/bots/get-started/bot-fight-mode/)、[既定のキャッシュ動作](https://developers.cloudflare.com/cache/concepts/default-cache-behavior/)、[Browser Cache TTL](https://developers.cloudflare.com/cache/how-to/edge-browser-cache-ttl/)
- Let's Encrypt: [Challenge Types](https://letsencrypt.org/docs/challenge-types/)
- GitHub: [Managing environments for deployment](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments)
