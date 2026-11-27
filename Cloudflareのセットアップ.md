**日本語** | [[English|Cloudflare-Setup]]

Develop と Production を、Harnavel の標準構成である **Cloudflare（Free / Zero Trust Free）+ XServer** で動かすための設定手順です。Cloudflare のアカウントがない状態から上の手順へ順に進めると、初回配備の直前までの設定が終わります。続きは [[デプロイと運用]]（GitHub の Secrets、サーバーの準備、初回配備）で行い、最後に [[動作確認チェックリスト]] で確かめます。

設定値の理由と、配備が前提にしている条件は、本体の [docs/infrastructure.md](https://github.com/lefmarna/harnavel/blob/main/docs/infrastructure.md) と [TADR-0019](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0019-cloudflare-in-front-of-xserver.md) に記録されています。このページは操作の手順だけを扱います。

## 構成

```text
訪問者 ──HTTPS──▶ Cloudflare ──HTTPS（Full (strict)）──▶ XServer（nginx → Apache の .htaccess → Laravel）
                 ├ DNS、CDN、WAF、DDoS 保護
                 ├ Access（Develop の利用者を認証）
                 └ 秘密ヘッダーの付与（オリジン保護）
```

| 環境 | Cloudflare Proxy | オリジン保護 | Cloudflare Access |
| --- | --- | --- | --- |
| Local | 使わない | 使わない | 使わない |
| Develop | 必須 | 必須 | 必須 |
| Production（公開前） | 必須 | 必須 | 任意 |
| Production（一般公開後） | 必須 | 必須 | 原則使わない |

- **Cloudflare Proxy**: Web 用の DNS レコードを常に Proxied にし、Web の通信をすべて Cloudflare 経由にします。
- **オリジン保護**: Cloudflare が XServer へ送る要求にだけ秘密のヘッダーを付け、XServer の Apache（`.htaccess`）が照合します。Proxy を有効にするだけでは、XServer の IP アドレスへ直接アクセスする要求を防げないためです。
- **Cloudflare Access**: Develop を開ける人を、Cloudflare のアカウントでログインさせて確かめます。

### 費用

Cloudflare 側は Free プランと Zero Trust Free プランだけで構成し、追加の費用はかかりません。Zero Trust Free の申し込みでは支払い情報の入力を求められますが、請求はされません。XServer の利用料と、ドメインの取得・更新費用は別にかかります。

### このページで使う例

| 用途 | ホスト名 |
| --- | --- |
| Production | `example.com` |
| Production の別ホスト（`example.com` へ転送） | `www.example.com` |
| Develop | `dev.example.com` |
| メール | `mail.example.com` |

アプリ名は `my-app`、利用者のメールアドレスは `alice@example.com`、XServer の IP アドレスは `203.0.113.10` とします。すべて自分の値に読み替えてください。

## 作業の順序

Develop から構築し、Develop の初回配備と動作確認が終わってから、Production について環境ごとの手順を繰り返します。ゾーン全体に効く設定は一度だけ行います。

| 手順 | 内容 | 対象 |
| --- | --- | --- |
| 1 | アカウントを用意する | 一度だけ |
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
| — | GitHub の Secrets、サーバーの準備、初回配備 | [[デプロイと運用]] |
| — | 動作確認 | [[動作確認チェックリスト]] |

SSL/TLS の暗号化モードと Web 用レコードの Proxied は、ネームサーバーを切り替える**前**に済ませます。Access のアプリケーションは Active なゾーンにしか作れないため、手順 8・9 は切り替えのあとに行い、初回配備はそのあとにします。

`main` だけで運用する場合は、Develop の作業（サブドメイン、`dev` のレコードと証明書、Develop の Transform Rule と Access、GitHub の `Develop` 環境）を飛ばします。Access は、公開前の Production を守る場合だけ設定します。

### 既存のサイトを移行する場合

- **非公開のサイト**は、Access とオリジン保護がそろうまで公開しません。オリジン保護は配備で新しい `.htaccess` が置かれた時点で有効になるため、それまでは既存のアクセス制限を残すか、オリジンを閉じておきます（[[デプロイと運用]] の「サーバーを用意する」）。
- **公開中の Production** は、有効な無料独自SSL があれば手順 6 は不要です。エッジ証明書はゾーンが Active になってから発行されるため（15 分〜24 時間）、その間は HTTPS が失敗することがあります。切り替えは利用の少ない時間に行います。

## 1. アカウントを用意する

### 1-1. XServer と独自ドメイン

- XServer レンタルサーバーを契約し、サーバーパネルにログインできるようにします。
- 独自ドメインを用意します。ドメインの登録会社（レジストラ）を Cloudflare に移す必要はありません。ネームサーバーを変更できれば、どの登録会社でも構いません。
- ドメインに DNSSEC が設定されていないか確かめます。次のコマンドが何か返す場合は、手順 5 の「DNSSEC が設定されている場合」に従います。

  ```bash
  dig +short DS example.com
  ```

### 1-2. Cloudflare アカウント

1. [Cloudflare のサインアップページ](https://dash.cloudflare.com/sign-up)でメールアドレスとパスワードを入力し、「Create Account」を選びます。
2. Cloudflare から届くメールのリンクを開き、メールアドレスを確認します。届かない場合は、ダッシュボードの **My Profile** の **Email Address** にある「Send verification email」で送り直します。確認が済むと「(verified)」と表示されます。
3. **My Profile > Authentication** の「Two-Factor Authentication」で「Set up」を選び、2 要素認証を設定します。
   - **Security Key Authentication**: WebAuthn の認証器を登録します。パスキーと同じ仕組みの、端末内蔵の認証器（Touch ID や Windows Hello など）やハードウェアキーを使えます。予備として 2 つ以上の登録が推奨されています。
   - **Mobile App Authentication**: 認証アプリを登録します。
   - 表示される**バックアップコード**（リカバリーコード）を、パスワードマネージャーなど Cloudflare の外に保管します。各コードは一度しか使えません。**Two-Factor Authentication > Manage > Backup codes** で作り直せます。

Cloudflare アカウントは DNS、証明書、秘密値、Access のすべてを握るため、2 要素認証は必ず設定します。ダッシュボードへのログイン（ここで設定）と、Develop を開く人の Access によるログイン（手順 8）は別のものですが、Access のログインにも同じ Cloudflare アカウントを使うため、各自の 2 要素認証が Develop の守りにもなります。

### 1-3. メンバーと権限

1 人で管理するなら、自分のアカウント（Super Administrator）だけで足ります。管理用のアカウントを別に作る必要はありません。

ほかの人を加える場合は、アカウントの **Members** ページで「Invite members」を選び、メールアドレスと権限（ロール）を指定して招待します。招待された人が自分の Cloudflare アカウントで受け入れるまで、状態は「Pending」です。

| 加える人 | ロールの例 |
| --- | --- |
| すべてを管理する人（メンバーと請求の管理を含む） | Super Administrator - All Privileges。最小限の人数にします |
| 設定は変えるが、メンバーと請求は管理しない人 | Administrator |
| Zero Trust（Access）だけを管理する人 | Cloudflare Zero Trust |
| Develop を見るだけの人 | Minimal Account Access（アカウントの閲覧だけ） |

- Develop を見る人も、Access の許可条件（手順 8）を満たすために**アカウントのメンバーとして招待する必要があります**。設定を触る必要はないので、Minimal Account Access で招待します。
- オリジン保護の秘密値（手順 7）は、ゾーンのルールを閲覧できる人には見えます。設定の権限は必要な人だけに渡します。
- Super Administrator は「2FA Enforcement」を有効にして、メンバー全員に 2 要素認証を必須にできます。

### 1-4. Zero Trust（Free プラン）

1. ダッシュボードで **Zero Trust** を開きます。
2. チーム名（team name）を決めます。Access のログイン画面は `https://<チーム名>.cloudflareaccess.com/` になり、外部から見えます。配備の検証はこの URL を英小文字・数字・ハイフンの名前として確かめるため、その形の名前にし、内部の情報を含めないでください。チーム名はあとから **Zero Trust > Settings** で確認できます。
3. プランは **Zero Trust Free** を選び、支払い情報を入力して完了します（Free では請求されません）。

### 1-5. GitHub リポジトリと Environments

1. 派生アプリのリポジトリを用意します（[[はじめに]]）。
2. リポジトリの **Settings > Environments** で「New environment」を選び、`Develop` を入力して「Configure environment」を選びます。`Production` も同じように作ります。配備のワークフローはこの 2 つの名前を使います。
3. Secrets は、このページの手順 7・8 で値ができたときに登録し、残りを [[デプロイと運用]] で登録します。

GitHub Free では、Environments を使えるのは公開リポジトリだけです。非公開リポジトリで使うには、GitHub の有料プランが必要です。

## 2. XServer にドメインを設定する

### 2-1. ドメインとサブドメインを追加する

1. サーバーパネルの「ドメイン設定」で「ドメインを追加」を選び、`example.com` を入力します。「無料独自SSLを利用する」のチェックを外して「追加する」を選びます。SSL は手順 6 で DNS 認証によって発行します。
2. 「サブドメイン設定」で `example.com` を選び、「サブドメインを追加」で `dev` を追加します。ドキュメントルートは `example.com/public_html/dev.example.com` を選び、ここでも「無料独自SSLを利用する」のチェックを外します。
3. 反映には時間がかかります（XServer のマニュアルでは、ドメインは数時間から最大 24 時間、サブドメインは半日程度）。ネームサーバーが XServer 以外のあいだ、ドメインの一覧に「NS相違」と出ますが、他社のネームサーバーを使う場合の表示なので問題ありません。

- Develop は `dev.example.com` のように、ドメイン直下の 1 階層のサブドメインにします。Cloudflare Free の Universal SSL が対象にするのは、ゾーンの apex（`example.com`）と第一階層のサブドメイン（`www.example.com`、`dev.example.com`）だけで、`a.dev.example.com` のような深いホスト名は対象外です。
- Develop のディレクトリは Production の配備先の中に置かれます。テンプレートの配備は、Production の配備でこのディレクトリ（`dev.example.com`）を消さないよう除外しています。

### 2-2. XServer のキャッシュを切る

`example.com` と `dev.example.com` のそれぞれについて、次の順に設定します（一覧に別々に表示される対象はすべて）。

| 順 | サーバーパネルの画面 | 設定 |
| --- | --- | --- |
| 1 | 「サーバーキャッシュ設定」 | OFF |
| 2 | 「Xアクセラレータ」 | 「OFF」 |
| 3 | 「ブラウザキャッシュ設定」 | 「OFF」 |

- **サーバーキャッシュとXアクセラレータ**: XServer は、このキャッシュが `.htaccess` によるアクセス制限を経ずに内容を配信しうると注意しています。Harnavel のオリジン保護は `.htaccess` で行うため、どちらも切ります。サーバーキャッシュを ON にすると Xアクセラレータも ON になるので、サーバーキャッシュを先に切ります。静的ファイルのキャッシュは Cloudflare が担います。
- テンプレートの `.htaccess` には、XServer がキャッシュを切ったときに書き込む行（`SetEnvIf Request_URI ".*" Ngx_Cache_NoCacheMode`）が入っているので、配備で `.htaccess` を置き換えてもキャッシュは切れたままです。
- **ブラウザキャッシュ設定**: Cloudflare の CDN とは別の機能で、XServer が静的ファイルの応答に Expires と Cache-Control（最長 7 日）を付けます。ハッシュの付かないファイル（favicon、OGP 画像など）まで長く残り、Cloudflare もその値に従うため、OFF にして、キャッシュの期間はアプリ側（`.htaccess` や Laravel の応答ヘッダー）に任せます。

### 2-3. Cloudflare に移す値を控える

- **XServer の IP アドレス**: 「DNSレコード設定」で、`example.com` の A レコードの値を確認します。Cloudflare の A レコードと、このガイドの確認コマンドで使います。
- **メールの DNS レコード**（XServer のメールを使う場合）: 同じ「DNSレコード設定」の MX と、SPF の TXT（`v=spf1` で始まる値）を控えます。
  - **DKIM**: 「DKIM設定」で対象ドメインを ON にし、「DKIM設定一覧」の［表示］で DNS に追加するレコードを確認します。
  - **DMARC**: 「DMARC設定」でポリシーとレポートの通知先を設定し、作られる DNS レコード（`_dmarc` の TXT）を確認します。最初はポリシーを「何もしない」にしてレポートを受け取り、問題がないと分かってから厳しくする進め方が XServer のマニュアルで勧められています。レポートの通知先は DNS で公開されます。

値はサーバーごとに異なるので、必ず自分のサーバーパネルの表示を使います。

## 3. Cloudflare にドメインを追加する

### 3-1. いまの DNS レコードを控える

ネームサーバーを切り替えると、いまの DNS サービスのレコードは使われなくなります。切り替える前に、登録会社や DNS サービスの管理画面でレコードの一覧を保存し、主な名前を `dig` でも記録しておきます。

```bash
dig +noall +answer example.com A example.com AAAA example.com MX example.com TXT \
  www.example.com A dev.example.com A mail.example.com A _dmarc.example.com TXT
```

DKIM のレコード名は、XServer の「DKIM設定一覧」で確認したものを使って同じように記録します。

### 3-2. ドメインを追加する

1. アカウントの **Domains** ページで「Onboard a domain」を選び、apex（`example.com`）を入力して「Continue」を選びます。
2. プランは **Free** を選びます。
3. Cloudflare がいまの DNS レコードを読み取り、**DNS Records** に一覧を表示します。

### 3-3. DNS レコードを整える

取り込まれた一覧を、3-1 で控えた内容と XServer の値（2-3）に照らして、次の形にそろえます。

| Type | Name | Content | Proxy status | TTL | 用途 |
| --- | --- | --- | --- | --- | --- |
| A | `example.com`（`@`） | XServer の IP アドレス | Proxied | Auto | Production |
| A | `www` | XServer の IP アドレス | Proxied | Auto | Production の別ホスト |
| A | `dev` | XServer の IP アドレス | Proxied | Auto | Develop |
| A | `mail` | XServer の IP アドレス | DNS only | Auto | メール（MX の参照先） |
| MX | `example.com`（`@`） | `mail.example.com`（優先度は XServer の MX と同じ値） | DNS only | Auto | メールの受信 |
| TXT | `example.com`（`@`） | XServer の SPF の値（`v=spf1` で始まる） | DNS only | Auto | SPF |
| TXT | 「DKIM設定一覧」に表示される名前 | 表示される値 | DNS only | Auto | DKIM |
| TXT | `_dmarc` | 「DMARC設定」で作られた値 | DNS only | Auto | DMARC |

- **Web 用のレコード（A・AAAA・CNAME）は最初から Proxied** にし、あとから DNS only に変えません。SSL の発行や更新のためにも変えません。Proxied のレコードの TTL は Auto（300 秒）に固定されます。
- **AAAA レコードは作りません。** XServer が IPv6 での配信に対応していることを確認できていないためです。
- **メール用のホストは DNS only** にします。Cloudflare の Proxy は Web の通信だけを中継するため、MX が Proxied の名前を指すとメールが届かなくなります。そのため MX は `example.com` ではなく、DNS only の `mail.example.com` を指すようにします。MX と TXT は Proxied にできません。
- MX の優先度、SPF・DKIM・DMARC の値は、XServer で確認した値をそのまま写します。XServer のメールを使わない場合、メールの行は不要です。
- 表にない Web 用のレコード（XServer が既定で作るワイルドカード `*` など）は、使っていなければ削除します。
- DNS only のレコードからは XServer の IP アドレスが分かります。XServer への直接アクセスは手順 7 のオリジン保護で拒否します。

一覧が整ったら先へ進みます。Cloudflare が割り当てたネームサーバー 2 つが表示されますが、切り替えるのは手順 4 のあとです。

## 4. SSL/TLS を設定する

通信は、訪問者から Cloudflare まで（**エッジ証明書**）と、Cloudflare から XServer まで（**オリジン証明書**）の 2 区間とも HTTPS です。

| 区間 | 証明書 | 発行・更新 |
| --- | --- | --- |
| 訪問者 → Cloudflare | Cloudflare の Universal SSL | Cloudflare が自動で行います |
| Cloudflare → XServer | XServer の無料独自SSL | 手順 6 で発行し、XServer が自動で更新します |

Full (strict) では、Cloudflare が XServer の証明書を検証します（期限内であること、公的な認証局が発行したこと、ホスト名が一致すること）。

ゾーンで次を設定します。

| 設定 | 画面 | 値 |
| --- | --- | --- |
| SSL/TLS encryption mode | **SSL/TLS > Overview** | 「Custom SSL/TLS」を選び、**Full (strict)** |
| Always Use HTTPS | **SSL/TLS > Edge Certificates** | On |
| Universal SSL | **SSL/TLS > Edge Certificates** | 無効にしない（Free で自動的に有効） |
| 暗号化モードを変えるルール | **Rules > Overview** | 作らない |

- **Full (strict) に固定する理由**: Flexible は XServer へ平文の HTTP で送り、Full は証明書を検証しないため、どちらもオリジン保護の秘密値を守れません。既定の「Automatic SSL/TLS」ではなく「Custom SSL/TLS」で明示します。
- **Always Use HTTPS の理由**: 秘密値は HTTPS の要求にしか付けないため、HTTP のままオリジンに届いた要求は転送される前に 403 で拒否されます。Cloudflare の時点で HTTPS へ転送させます。
- **暗号化モードを変えるルール**: Configuration Rules の SSL の設定は、ホストごとに暗号化モードを上書きできます。Develop・Production のホストにそうしたルールを作らないでください。
- **有効なオリジン証明書がない間は、Full (strict) で正常に配信できません**（Cloudflare は 526 などのエラーを返します）。新しい環境では手順 6 が終わるまでこの状態が正常です。Proxy を DNS only にしたり、暗号化モードを緩めたりする必要はありません。

## 5. ネームサーバーを Cloudflare に切り替える

### DNSSEC が設定されている場合

1-1 の `dig +short DS example.com` が値を返した場合は、切り替えの前に、登録会社で DNSSEC を無効にします（DS レコードを削除します）。DS レコードの TTL が切れるまで（多くは 24〜48 時間）待ち、`dig +short DS example.com` が何も返さなくなってから切り替えます。DS が残ったまま切り替えると、検証する DNS リゾルバーから名前が引けなくなります。Cloudflare での DNSSEC は、切り替えが終わってから手順 11 で有効にできます。

### 切り替える

1. ゾーンの **Overview** に表示された Cloudflare のネームサーバー 2 つを確認します。
2. 登録会社の管理画面で、ドメインのネームサーバーを、その 2 つと完全に同じ名前に置き換えます。ほかのネームサーバーは残しません。
3. 登録会社の更新を待ちます（最大 24 時間）。ゾーンの **Overview** から早めの確認を依頼できます。
4. **Domains** ページで、ドメインの状態が **Active** になったことを確認します。

```bash
dig +short NS example.com
```

期待する結果: Overview に表示された 2 つの Cloudflare のネームサーバーだけが返ります。

Active になると Web の通信は Cloudflare を経由します。**SSL/TLS > Edge Certificates** で、Universal SSL の証明書が有効になったことを確かめます（Active になってから 15 分〜24 時間で発行されます）。新しい環境では、手順 6 でオリジン証明書を発行するまで、Cloudflare 経由の HTTPS は 526 などのエラーになります。

## 6. XServer の無料独自SSL を DNS 認証で発行する

Proxy を有効にしたまま、XServer の「他社ネームサーバーでのDNS認証」でオリジン証明書を発行します。`example.com` と `dev.example.com` のそれぞれで行います（Develop を先に）。

1. サーバーパネルの「SSL設定」を開きます。
2. 対象のドメインまたはサブドメインの右にある設定ボタンを選び、「ON」を選びます。
3. 認証方法として「他社ネームサーバーでのDNS認証」を選びます。
4. XServer が表示する認証用の DNS レコード（種類・名前・値）を確認します。**複数表示された場合は、すべて設定します。** 名前・種類・値は、必ずこの画面の表示を使います。
5. Cloudflare の **DNS Records** で「Add record」を選び、表示どおりに追加します。
   - Proxy status は **DNS only** にします（TXT は常に DNS only です。CNAME が示された場合も Proxied にしません）。TTL は Auto で構いません。
   - Name にホスト名全体を入力すると、Cloudflare は末尾の `example.com` を省いて表示します。`example.com` が二重に付かないよう注意します。
6. 権威 DNS（Cloudflare）から引けることを確認します。`<種類>` と `<名前>` は XServer の表示に置き換えます。

   ```bash
   ns=$(dig +short NS example.com | head -1)
   dig +short <種類> <名前> "@$ns"
   dig +short <種類> <名前> @1.1.1.1
   ```

   期待する結果: どちらも XServer が表示した値を返します。
7. XServer の画面に戻り、「ONにする」を選んで認証と発行を行います。
8. 「SSL設定」の一覧に対象が表示され、設定が ON になっていることを確認します。反映には最大 1 時間程度かかります。
9. XServer のオリジン証明書を確かめます。IP アドレスは 2-3 で控えた値です。

   ```bash
   ORIGIN_IP=203.0.113.10
   HOST=dev.example.com
   openssl s_client -connect "$ORIGIN_IP:443" -servername "$HOST" </dev/null 2>/dev/null \
     | openssl x509 -noout -text | grep -E 'Subject:|Issuer:|Not (Before|After)|DNS:'
   curl -sS -o /dev/null -w '%{http_code}\n' --resolve "$HOST:443:$ORIGIN_IP" "https://$HOST/"
   ```

   期待する結果: 証明書の対象（`DNS:` の行）に `$HOST` が含まれ、期限（Not After）が先の日付です。`curl` は証明書のエラーを出さずに HTTP ステータスを表示します（この時点のステータスの値は問いません）。Production では `www.example.com` についても確かめます。
10. Cloudflare 経由の HTTPS が Full (strict) で成り立つことを確かめます。

    ```bash
    curl -sS -o /dev/null -D - "https://$HOST/" | grep -iE '^(HTTP/|cf-cache-status:)'
    ```

    期待する結果: `cf-cache-status` が `DYNAMIC` か `BYPASS` で、状態が `52x`（`520`〜`527`）ではありません。オリジンまで届いています（状態は XServer の既定のページや `403` などで構いません）。

認証用のレコードの、認証後の扱いは XServer のマニュアルに記載がありません。残しておき、次に DNS 認証を行うときに、XServer がそのとき示す値へ置き換えます。

発行に失敗した場合は、[[トラブルシューティング]] の「DNS 認証で SSL を発行できない」を参照してください。

## 7. オリジン保護を設定する

Proxied のレコードは XServer の IP アドレスを隠しますが、IP アドレスが分かれば XServer へ直接アクセスできます。Harnavel では、Cloudflare が XServer へ送る要求に秘密のヘッダー `X-Cloudflare-Proxy-Secret` を付け、Apache が照合して、自分のゾーンを経由したアプリケーションの通信だけを受け付けます。

### 7-1. 秘密値を作る

Develop と Production で**別々の値**を作ります。

```bash
openssl rand -hex 32
```

表示された 64 文字を、次の 7-2 と 7-3 の 2 か所にだけ貼り付けます。ファイル、チャット、Issue などには残しません。あとで同じ値が必要になることはありません（変えるときは作り直します）。

### 7-2. Transform Rule を作る

**Rules > Overview** で「Create rule」から「Request Header Transform Rule」を選び、環境ごとに 1 つ作ります。

| 項目 | Develop | Production |
| --- | --- | --- |
| Rule name | `add-origin-secret-develop` | `add-origin-secret-production` |
| When incoming requests match（Expression Editor に入力） | `(http.host eq "dev.example.com" and ssl)` | `(http.host in {"example.com" "www.example.com"} and ssl)` |
| Modify request header | Set static | Set static |
| Header name | `X-Cloudflare-Proxy-Secret` | `X-Cloudflare-Proxy-Secret` |
| Value | Develop の秘密値 | Production の秘密値 |

「Deploy」で有効にします。

- **対象**: その環境のすべての Web 用ホストです。Production は `www.example.com` も含めます（`www` への要求もオリジンに届いてから `example.com` へ転送されるためです）。
- **`ssl`**: 訪問者から Cloudflare までが HTTPS の要求にだけ付けます。Cloudflare から XServer までの区間は手順 4 の Full (strict) が暗号化するので、Full (strict) を緩めないでください。
- **Set static**: 同じ名前のヘッダーがあれば値を上書きします。利用者が同じ名前のヘッダーを送っても、Cloudflare が正しい値に置き換えます。
- Free プランでは Transform Rule を 10 個まで有効にできます。この用途で使うのは環境ごとに 1 つです。

### 7-3. GitHub に登録する

リポジトリの **Settings > Environments** で該当の環境を開き、「Environment secrets」の「Add Secret」で、`CLOUDFLARE_PROXY_SECRET` に 7-2 と同じ値を登録します。

### 7-4. 仕組みと注意

- 配備は秘密値の SHA-1 を、`.htaccess` と `public/index.php` の `{CLOUDFLARE_PROXY_SECRET_SHA1}` に埋め込みます。この文字列を手で書き換えたり、秘密値を Laravel の `.env` に入れたり、独自のミドルウェアを作ったりする必要はありません。
- `.htaccess.develop` は Develop に `.htaccess` として配備され、`.htaccess` は Production 用です。どちらも、許可するホストの照合、ドットファイルの拒否、HTTPS への転送、`public/` への振り分け、秘密値の照合、XServer のキャッシュを切る行を持ちます。Production 用は `www.example.com` から `example.com` への転送も行います。
- `public/.htaccess` は、`/public/...` への直接の要求を `public` を外した URL へ転送（308）し、すべての要求がルートの `.htaccess` のホスト照合と正規化を通るようにします。
- **オリジン保護は、配備で新しい `.htaccess` が置かれた時点で有効になります。** それまでのオリジンは以前の設定のまま応答します。
- ACME 認証のパス（`/.well-known/acme-challenge/`）だけは、証明書の更新のために照合の対象外です（手順 9）。
- 共有ホスティングでは、IP アドレスによる遮断などネットワークの段階での保護ができません。この保護は HTTP の段階のものです。また、オリジンは Access の認証情報を検証しないため、**Develop の秘密値が漏れると Access を迂回されます。** 漏れたときの対処とローテーションは [[デプロイと運用]] にあります。
- 設計判断の詳細は [TADR-0019](https://github.com/lefmarna/harnavel/blob/main/docs/adr/template/0019-cloudflare-in-front-of-xserver.md) にあります。

## 8. Cloudflare Access を設定する

Develop では必須です。公開前の Production を守る場合も同じ手順で設定します（後述）。一般公開している Production では使いません。

### 8-1. ログイン方法（Identity Provider）を確認する

**Zero Trust > Integrations > Identity providers** に「Cloudflare」があることを確認します。新しく作った Zero Trust の組織には、自動で追加されています。

| 設定 | 値 |
| --- | --- |
| Identity Provider | Cloudflare |
| Restrict to account members | On |

一覧にない場合は「Add new identity provider」で「Cloudflare」を選び、「Restrict to account members」を On にして「Save」を選びます。ある場合も、編集画面で On になっていることを確かめます。On にすると、Cloudflare アカウントのメンバー（1-3）だけがこの方法でログインできます。外部の Identity Provider を用意する必要はありません。

### 8-2. 組織の設定を確認する

**Zero Trust > Access controls > Access settings** で、「Return 401 response for non-browser traffic」が Off であることを確かめます（「Cloudflare One Client authentication」の中の設定で、Cloudflare One Client の認証を有効にしていなければ表示されません）。

### 8-3. 配備用の Service Token を作る

GitHub Actions が Access で守られた環境を確かめるための資格情報です。

1. **Zero Trust > Access controls > Service credentials > Service Tokens** で「Create Service Token」を選びます。
2. 名前を `my-app-develop-delivery` とし、「Service Token Duration」で有効期限を選んで「Generate token」を選びます。
3. 表示された **Client ID** と **Client Secret** を、すぐに GitHub の `Develop` 環境の Environment secrets に登録します。**Client Secret が表示されるのはこのときだけです。** 手元での確認（[[動作確認チェックリスト]]）にも使う場合は、パスワードマネージャーに保管します。

   | Secret | 値 |
   | --- | --- |
   | `CLOUDFLARE_ACCESS_CLIENT_ID` | Client ID |
   | `CLOUDFLARE_ACCESS_CLIENT_SECRET` | Client Secret |

4. 期限切れに気づけるよう、アカウントの **Notifications** で「Add」を選び、「Expiring Access Service Token」の通知を作ります（期限の 1 週間前に届きます）。

**Service Token と Proxy Secret は役割が違います。** Service Token は、配備のワークフローが Cloudflare Access に対して自分を証明するためのものです。Proxy Secret（手順 7）は、要求が自分のゾーンを経由したことを XServer に対して証明するためのものです。使い回さず、別々に管理します。

### 8-4. ポリシーを作る

**Zero Trust > Access controls > Policies** で「Add a policy」を選び、次のポリシーを作ります。

| Policy name | Action | Include | Require |
| --- | --- | --- | --- |
| `my-app-develop-allow` | Allow | Emails: `alice@example.com`, `bob@example.com` | Cloudflare Account Member（アカウント ID は空欄。いまのアカウントになります） |
| `my-app-develop-delivery` | Service Auth | Service Token: `my-app-develop-delivery` | なし |
| `acme-challenge-bypass` | Bypass | Everyone | なし |

- Include の中の条件は OR、Require は AND で結ばれます。メールアドレスの一覧を Include に、アカウントのメンバーを Require に置くと、「一覧のどれかのアドレスで、**かつ**このアカウントのメンバー」だけが通ります。両方を Include に置くと OR になり、制限が緩くなります。
- Session duration は既定（「Same as application session timeout」）のままにします。
- `acme-challenge-bypass` は手順 9 で使います。中身が環境によらないので、Develop と Production で共有できます。

### 8-5. アプリケーションを作る

**Zero Trust > Access controls > Applications** で「Create new application」を選び、「Self-hosted and private」を選びます。

| 項目 | 値 |
| --- | --- |
| Application name | `my-app-develop` |
| Session Duration | 24 hours（既定）。再ログインを求める間隔です。短くするほど厳しくなります |
| Public hostname（「Add public hostname」） | Subdomain: `dev`、Domain: `example.com`、Path: 空欄 |
| Access policies | `my-app-develop-allow`、`my-app-develop-delivery` |
| Identity providers | Cloudflare だけを選ぶ |
| Apply instant authentication | On |
| 401 Response for Service Auth policies（Additional settings） | Off |

「Create」で作成したら、アプリケーションの「Edit」を開き、**Advanced settings** の **Managed OAuth** が Off であることを確かめます。

- **Path を空欄にする理由**: ホスト全体（`/up` と静的ファイルを含む、すべてのパス）が対象になります。`/up` は Bypass にしません。配備は Service Token で `/up` を確かめます。
- **Apply instant authentication**: ログイン方法が 1 つだけなので、ログイン方法を選ぶ画面を飛ばし、Cloudflare のログインへ直接進ませます。
- **Off にする 3 つの設定**（Return 401 response for non-browser traffic、401 Response for Service Auth policies、Managed OAuth）: 配備のワークフローは、未認証の要求が Access のログイン画面（`https://<チーム名>.cloudflareaccess.com/…`）へ転送されることを確かめます。これらの設定は、その転送を一部の要求について 401 に置き換えるため、On だと配備が止まります。

### 8-6. 公開前の Production を守る場合

同じ手順を Production の値で行います。

- Service Token: `my-app-production-delivery`。`Production` 環境の Environment secrets に登録します。
- ポリシー: `my-app-production-allow`（Allow）、`my-app-production-delivery`（Service Auth）。
- アプリケーション: `my-app-production`。Public hostname は `example.com` と `www.example.com` の 2 つ（どちらも Path は空欄）にします。

一般公開に切り替える手順は [[デプロイと運用]] の「公開前の Production を一般公開する」にあります。

## 9. ACME 認証用の例外を作る

XServer の無料独自SSL の通常の自動更新は、ACME の HTTP-01 認証を使います。認証局は、ログインせずに `http://<ホスト>/.well-known/acme-challenge/<トークン>` を読みに来るため、Access で守るホストではこのパスだけを例外にします。

**Zero Trust > Access controls > Applications** で「Create new application」から「Self-hosted and private」を選び、Access で守るホストごとに作ります。

| 項目 | Develop | 公開前の Production |
| --- | --- | --- |
| Application name | `my-app-develop-acme-challenge` | `my-app-production-acme-challenge` |
| Public hostname | Subdomain: `dev`、Domain: `example.com` | `example.com` と `www.example.com` |
| Path | `.well-known/acme-challenge/*`（URL では `/.well-known/acme-challenge/*`） | 同じ |
| Access policies | `acme-challenge-bypass`（Bypass、Include: Everyone） | 同じ |

- より具体的なパスのアプリケーションが優先され、ホスト全体のアプリケーションのポリシーは引き継がれません。そのため、このパスだけが Access の対象外になり、ほかのパスは守られたままです。
- Bypass は Access の制御をすべて外し、ログも残しません。ACME 認証のためだけに使い、`/.well-known/*` 全体、`/up`、通常のページや API は Bypass にしません。ほかのパスごとのアプリケーションや公開の例外も作りません。
- Access を使わない一般公開の Production には、このアプリケーションは不要です。

次の対応は Harnavel 本体に実装済みで、利用者が追加で実装するものはありません。

- ACME 認証のパスを、オリジンの秘密ヘッダーの照合から除外する。
- Laravel への内部の振り分け（`public/` への書き換え）から除外する。
- `www` から apex への転送、HTTPS への転送など、認証を妨げるオリジン側の正規化から除外する。
- 配備の rsync で `/.well-known/acme-challenge/` を削除の対象から外す。

### 確かめる

手順 9 が終わったら、最初の配備の前に、Access で守るすべてのホスト（公開前の Production では `www.example.com` も）で [[動作確認チェックリスト]] の 2-1 と 2-9 を確かめます。配備の検証は `HEALTHCHECK_URL` のホストしか確かめないためです。ACME の経路は、初回配備のあとに同じチェックリストの「ACME 認証の経路」で確かめます。

## 10. WAF・ボット・キャッシュ・訪問者 IP を設定する

ゾーン全体で、一度だけ設定します。

| 設定 | 画面 | 値 | 区分 |
| --- | --- | --- | --- |
| DDoS 保護 | なし | 全プランで自動的に有効 | 自動（操作不要） |
| Cloudflare Free Managed Ruleset | **Security > Settings**（「Web application exploits」で絞り込む） | On。Free プランでは既定で有効です。Off なら On にします | 確認 |
| Bot Fight Mode | **Security > Settings**（「Bot traffic」で絞り込む） | Off | 設定 |
| Browser Cache TTL | **Caching > Configuration** | Respect Existing Headers（既定は 4 hours） | 設定 |
| Pseudo IPv4 | **Network** | 「Overwrite Headers」以外（既定の Off のまま） | 確認 |
| Remove visitor IP headers | **Rules > Settings** の「Managed Transforms」タブ | Off | 確認 |

### WAF と DDoS 保護

- DDoS 保護と Free Managed Ruleset は、設定しなくても働きます。ACME や GitHub Actions のために WAF 全体を無効にする必要はありません。
- **Bot Fight Mode を Off にする理由**: 配備の検証（GitHub Actions からの `curl`）のような自動化された要求にチャレンジを返すことがあり、WAF のカスタムルールなどで例外を作れないためです。
- **WAF Custom Rules と Rate Limiting Rules はアプリごとの任意設定**です（Free では WAF Custom Rules が 5 個、Rate Limiting Rules が 1 個まで）。具体的な要件がなければ作りません。作る場合は、`/.well-known/acme-challenge/*`、`/up`、配備の検証の要求をブロックやチャレンジの対象にしないようにします。
- **XServer の「WAF設定」は Harnavel の必須構成ではありません。** Cloudflare の WAF がエッジで要求を検査するのに対し、XServer の WAF は XServer に届いた要求を検査します。併用もできますが、XServer の WAF が止めた要求は Cloudflare のログに出ないため、誤検知を調べる場所が増えます。

### キャッシュ

- Cloudflare は、既定では拡張子で判断して静的ファイル（JS、CSS、画像、フォントなど）だけをキャッシュし、HTML と JSON はキャッシュしません。Vite が出力するハッシュ付きのファイル（`/build/assets/`）はこの既定でキャッシュされ、ビルドのたびに名前が変わるので古いものが残りません。
- Laravel の動的な応答（ページ、`/up`）は拡張子がないためキャッシュされず、`cf-cache-status` は `DYNAMIC` になります。ページ全体をキャッシュするルール（いわゆる Cache Everything）は作りません。セッションや認証に依存する応答が、ほかの人に配信されるおそれがあるためです。
- `/up` をキャッシュの対象にしません。配備のヘルスチェックは、キャッシュから返った `/up` を失敗として扱います。
- **Browser Cache TTL を Respect Existing Headers にする理由**: 既定の 4 hours のままだと、Cloudflare がブラウザ向けのキャッシュ期間を書き換えます。アプリの応答ヘッダーをそのまま使うために変更します。
- 画像などのアプリ固有の Cache Rules は任意設定です。作る場合も、HTML、`/up`、`/.well-known/acme-challenge/*` を対象に含めません。

### 訪問者 IP

Cloudflare を経由すると、XServer から見た接続元は Cloudflare のエッジの IP アドレスになります。Harnavel の `public/index.php` は、秘密ヘッダーが一致した要求でだけ、Cloudflare が付ける `CF-Connecting-IP` を訪問者の IP アドレスとして使います。レート制限やログの IP アドレスはこの値になります。

- **Pseudo IPv4 の「Overwrite Headers」** は、`CF-Connecting-IP` を訪問者のものではない IPv4 アドレスに置き換えるため使いません。
- **「Remove visitor IP headers」** は `CF-Connecting-IP` を消すため、On にするとレート制限が Cloudflare のエッジを単位に数えてしまいます。
- `X-Forwarded-For` などのヘッダーを無条件に信頼する設定や、IP アドレスを復元する独自のミドルウェアは追加しません。

## 11. DNSSEC を有効にする（任意）

DNSSEC は Harnavel の動作には必須ではありません。使う場合は、ゾーンが Active になってから設定します。

1. ゾーンの **DNS > Settings** で「Enable DNSSEC」を選びます。
2. 表示される DS レコードの値を、登録会社の管理画面に登録します。
3. 登録が反映されたことを確かめます。

   ```bash
   dig +short DS example.com
   dig +dnssec example.com @1.1.1.1 | grep -E 'flags:'
   ```

   期待する結果: 1 つ目が Cloudflare に表示された DS の値を返し、2 つ目の `flags:` に `ad` が含まれます。

## 次にやること

GitHub の Secrets、サーバーの `.env` などを用意して初回配備を行います → [[デプロイと運用]]

## 参照した公式ドキュメント

- XServer: [無料独自SSL設定](https://www.xserver.ne.jp/manual/man_server_ssl.php)、[ドメイン設定](https://www.xserver.ne.jp/manual/man_domain_setting.php)、[サブドメイン設定](https://www.xserver.ne.jp/manual/man_domain_subdomain_setting.php)、[サーバーキャッシュ設定](https://www.xserver.ne.jp/manual/man_server_cache.php)、[Xアクセラレータ](https://www.xserver.ne.jp/manual/man_server_xaccelerator.php)、[ブラウザキャッシュ設定](https://www.xserver.ne.jp/manual/man_server_expires.php)、[DKIM設定](https://www.xserver.ne.jp/manual/man_mail_dkim.php)、[DMARC設定](https://www.xserver.ne.jp/manual/man_mail_dmarc.php)、[SPF設定](https://www.xserver.ne.jp/manual/man_mail_spf.php)、[WAF設定](https://www.xserver.ne.jp/manual/man_server_waf.php)
- Cloudflare: [アカウントの作成](https://developers.cloudflare.com/fundamentals/account/create-account/)、[2 要素認証](https://developers.cloudflare.com/fundamentals/user-profiles/2fa/)、[メンバーとロール](https://developers.cloudflare.com/fundamentals/manage-members/roles/)、[ドメインの追加](https://developers.cloudflare.com/dns/zone-setups/full-setup/setup/)、[Proxy status](https://developers.cloudflare.com/dns/proxy-status/)、[DNSSEC](https://developers.cloudflare.com/dns/dnssec/)、[Universal SSL の対象](https://developers.cloudflare.com/ssl/edge-certificates/universal-ssl/limitations/)、[暗号化モード](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/)、[Always Use HTTPS](https://developers.cloudflare.com/ssl/edge-certificates/additional-options/always-use-https/)、[Request Header Transform Rules](https://developers.cloudflare.com/rules/transform/request-header-modification/)、[Managed Transforms](https://developers.cloudflare.com/rules/transform/managed-transforms/reference/)、[Pseudo IPv4](https://developers.cloudflare.com/network/pseudo-ipv4/)、[Zero Trust の開始](https://developers.cloudflare.com/cloudflare-one/setup/)、[Cloudflare を Identity Provider にする](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/cloudflare/)、[Self-hosted application](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/self-hosted-public-app/)、[アプリケーションのパス](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/app-paths/)、[Access のポリシー](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/)、[Service Token](https://developers.cloudflare.com/cloudflare-one/access-controls/service-credentials/service-tokens/)、[Managed OAuth](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/managed-oauth/)、[セッションと 401 の設定](https://developers.cloudflare.com/cloudflare-one/access-controls/access-settings/session-management/)、[WAF の開始](https://developers.cloudflare.com/waf/get-started/)、[Bot Fight Mode](https://developers.cloudflare.com/bots/get-started/bot-fight-mode/)、[既定のキャッシュ動作](https://developers.cloudflare.com/cache/concepts/default-cache-behavior/)、[Browser Cache TTL](https://developers.cloudflare.com/cache/how-to/edge-browser-cache-ttl/)
- Let's Encrypt: [Challenge Types](https://letsencrypt.org/docs/challenge-types/)
- GitHub: [Managing environments for deployment](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments)
