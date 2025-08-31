# 【推奨されるCronジョブとCronmanager】

Wavelog のタスクの中には、円滑な運用を維持するために定期的に実行するのが最も効果的なものがあります。管理者がこれらのタスクを繰り返し実行する必要がないように、cron ジョブを設定して自動的に実行させることができます。これらの定期ジョブを設定するには、2 つの方法があります。

### Cron マネージャーの使用

バージョン 1.6 以降、Wavelog には便利な WebUI Cron マネージャーが付属しています。管理者は、「管理」メニューのサブメニュー「Cron マネージャー」で定期ジョブの情報を確認できます。Cron マネージャーを動作させるには、PHP バージョン 8.1 以上が必要です。

Cron マネージャーを動作させるには、1 分ごとに実行される cron ジョブを 1 つ設定する必要があります。

```bash
# Wavelog マスター Cron
* * * * * curl --silent https://<Wavelog への URL>/index.php/cron/run &>/dev/null

```

このマスター cron ジョブを設定した後、Cron マネージャーで詳細が表示されるまで、少なくとも 1 分待つ必要があります。 60秒待ってからページを再読み込みしてください。これで、一般的なcron形式（[詳細はこちら](https://en.wikipedia.org/wiki/Cron)）を使用してジョブの間隔を編集したり、ワンクリックでジョブを無効化/有効化したりできるようになりました。

> [!重要]
> 現在、WebUI経由のジョブの追加/削除はサポートされていません。

> [!ヒント]
> 現在、cronmanagerは、有効なSSL証明書を使用したプレーンHTTP **または** HTTPS通信を必要とします。自己署名証明書を使用したHTTPSを使用する場合は、`config.php`で`$config['cron_allow_insecure'] = true;`を設定する必要があります。これにより、curlロジックに`-k`（`--insecure`）が追加されます。また、このフラグをmastercronにも追加する必要があります。

#### Docker インストールに関する重要なヒント
> [!TIP]
> デフォルトでは、cronmanager は内部呼び出しを行う際に、config.php 内で `$config['base_url']` として設定された URL を使用します。wavelog がインストールされているホストからこの URL にアクセスできない場合（特に [docker セットアップ](https://github.com/wavelog/wavelog/wiki/Installation-via-Docker) を使用している場合に発生する可能性があります）、cronmanager は失敗します。このような場合は、config.php 内で `$config['local_url']` を使用することで、ローカルの内部呼び出しに使用する URL を設定できます。Docker コンテナ内でセットアップする場合は、次のコードで十分です。
```php
$config['local_url'] = 'http://localhost/';
```

### 手動 cron ジョブ

cron マネージャーを使用しない場合は、通常のサーバー cron ジョブを使用できます。推奨される cron ジョブのリストを以下に示します。

```bash
# QSO を Club Log にアップロードします (この統合が不要な場合は cron ジョブを無視してください)
3 */6 * * * curl --silent https://<URL-To-Wavelog>/index.php/clublog/upload &>/dev/null

# 証明書が 1 時間ごとに提供されている場合、QSO を LoTW にアップロードします。 (アップロードとダウンロードの両方を実行)
0 */1 * * * curl --silent https://<URL-To-Wavelog>/index.php/lotw/lotw_upload &>/dev/null

# QSO を QRZ ログブックにアップロードします (この統合が不要な場合は cron ジョブを無視します)
6 */6 * * * curl --silent https://<URL-To-Wavelog>/index.php/qrz/upload &>/dev/null

# QSO を QRZ ログブックからダウンロードします (この統合が不要な場合は cron ジョブを無視します)
18 */6 * * * curl --silent https://<URL-To-Wavelog>/index.php/qrz/download &>/dev/null

# QSO を HRD ログブックにアップロードします (この統合が不要な場合は cron ジョブを無視します)
12 */6 * * * curl --silent https://<URL-To-Wavelog>/index.php/hrdlog/upload &>/dev/null

# Eqsl との間で QSO をアップロード/ダウンロードします (この統合が不要な場合は cron ジョブを無視してください)
9 */6 * * * curl --silent https://<URL-To-Wavelog>/index.php/eqsl/sync &>/dev/null

# LOTW ユーザーのアクティビティを更新します
# データは毎週日曜日の 10:00z 頃にのみ提供されるため、週に 1 回のみ更新します
10 1 * * 1 curl --silent https://<URL-To-Wavelog>/index.php/update/lotw_users &>/dev/null

# Clublog SCP データベースファイルを更新します
@weekly curl --silent https://<URL-To-Wavelog>/index.php/update/update_clublog_scp &>/dev/null

# オートコンプリート用の DOK ファイルを更新します
@monthly curl --silent https://<URL-To-Wavelog>/index.php/update/update_dok &>/dev/null

# オートコンプリート用にSOTAファイルを更新
@monthly curl --silent https://<URL-To-Wavelog>/index.php/update/update_sota &>/dev/null

# オートコンプリート用にWWFFファイルを更新
@monthly curl --silent https://<URL-To-Wavelog>/index.php/update/update_wwff &>/dev/null

# オートコンプリート用にPOTAファイルを更新
@monthly curl --silent https://<URL-To-Wavelog>/index.php/update/update_pota &>/dev/null

# DXCCエンティティを2ヶ月ごとに更新
20 0 1 */2 * curl --silent https://<URL-To-Wavelog>/index.php/update/dxcc &>/dev/null

# Wavelog の新しいリリースを 1 日に 1 回チェックし、見つかった場合はダッシュボードにバナーを表示します。
# 更新が見つかった場合に cron によって通知/メールを受け取るには、/dev/null へのパイプを削除します。
45 4 * * * curl --silent https://<URL-To-Wavelog>/index.php/update/version_check &>/dev/null
```